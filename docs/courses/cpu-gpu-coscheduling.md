# CPU and GPU co-scheduling: streams, pinned memory and overlap

How pinned memory, streams, events and CUDA Graphs let host work, copies and kernels overlap: a 4-chunk pipeline, concurrent kernels, offloaded weights, and an LLM engine loop that hides its CPU scheduling.

Inference and serving · Advanced · 9 lessons · about 135 minutes · https://devdump.katkode.com/courses/cpu-gpu-coscheduling

Prerequisites: [CUDA and Metal programming model: threads, blocks, warps](https://devdump.katkode.com/courses/gpu-programming-model.md), [GPU and inference basics](https://devdump.katkode.com/courses/study-gpu-and-inference-basics.md)

## What you will learn

- Explain why cudaMemcpyAsync only overlaps when the host buffer is page-locked, and what the driver does otherwise
- Predict which operations run concurrently given a set of streams, and spot the legacy default stream serializing them
- Predict when two kernels on different streams really run together, and what a stream priority can and cannot change
- Compute the makespan and speedup of an n-chunk copy and compute pipeline, and find the point where it turns copy-bound
- Decide whether CUDA Graphs are worth it, name three things capture forbids, and size the padding cost of batch-size buckets
- Read a profile timeline and attribute each GPU gap to host work, a missing pinned buffer, or an implicit synchronization
- Choose between managed memory, zero-copy and explicit prefetch, and tell whether layer-by-layer weight offload is copy-bound
- Compute an LLM engine's step period for serial, async-output and overlapped loops, and the cost of seeing tokens one step late

## Lesson 1: The naive loop: four stages, one at a time

You have finished the CUDA programming model, so you know how a kernel launch becomes a grid of blocks on the SMs. This course is about everything *around* the kernel: the host work that prepares the data, the copy that moves it onto the device, and the copy that moves results back.

A GPU inference step is really four pieces of work on three different hardware units:

1. The **host** decodes and normalizes the input (CPU cores).
2. A **host to device copy** moves the input over PCIe or NVLink (a DMA copy engine).
3. The **kernel** runs (the SMs).
4. A **device to host copy** brings results back (a copy engine).

PCIe (PCI Express, where PCI stands for Peripheral Component Interconnect) is the standard expansion bus a GPU card plugs into; NVLink is NVIDIA's own faster link, used between GPUs and on some CPU and GPU pairs. A DMA (direct memory access) copy engine is a hardware unit on the GPU that moves a block of bytes between host and device memory by itself: the driver hands it a source address, a destination and a length, and no CPU core executes the copy.

These are three independent units. Nothing in physics says they must take turns. But the simplest code makes them take turns anyway.

```
// Naive loop: every CUDA call here is on the legacy default stream.
for (int i = 0; i < nBatches; ++i) {
    decode_and_normalize(h_in, i);  // CPU work: 20 ms

    // cudaMemcpy blocks the host until the copy is done
    cudaMemcpy(d_in, h_in, inBytes, cudaMemcpyHostToDevice);    // 16 ms

    infer<<<grid, block>>>(d_in, d_out);                        // 24 ms

    // same stream, so this copy waits for the kernel to finish
    cudaMemcpy(h_out, d_out, outBytes, cudaMemcpyDeviceToHost); //  1 ms
}
```
*A stream is CUDA's in-order queue of GPU work (lesson 3 covers it in full); a call with no stream argument goes into one shared queue, the legacy default stream. The kernel launch is asynchronous, but cudaMemcpy is not, and both are in the same stream. The result is a strict sequence.*

Let us put concrete numbers on it, from an assumed workload (the 20 ms of host work and the 24 ms kernel below are illustrative, not measured). Take a batch with 192 MB of fp16 input and 12 MB of output logits. fp16 is 16-bit floating point, 2 bytes per value (fp32 is 4 bytes, and 8-bit formats such as fp8 and int8 are 1 byte), so the input holds 96 million values. Logits are the raw scores a model outputs, one per class or vocabulary token, before softmax turns them into probabilities.

The CUDA C++ Best Practices Guide quotes roughly 12 GB/s for page-locked transfers (copies from page-locked, also called pinned, host memory, the subject of lesson 2) on a PCIe x16 Gen3 card, against a 16 GB/s theoretical link. That 16 comes from the link itself: Gen3 is the third PCIe generation, and each of its lanes signals 8 billion bits per second, of which 128 of every 130 are data, so a lane carries about 0.985 GB/s each way. x16 means 16 lanes, about 15.75 GB/s. So 12 GB/s is about 75 percent of peak. Use that as our copy bandwidth; Gen4 and Gen5 links carry about 2 and 4 times as much, so on newer machines the copies shrink, but the method in this course stays the same.

- Host decode and normalize: 20.00 ms
- H2D, 192 MB at 12 GB/s: 16.00 ms
- Kernel: 24.00 ms
- D2H, 12 MB at 12 GB/s: 1.00 ms

Serial total per batch: 61.00 ms, or 16.39 batches per second.

$$
T_{\text{serial}} = t_{\text{host}} + t_{\text{H2D}} + t_{\text{kernel}} + t_{\text{D2H}} = 20 + 16 + 24 + 1 = 61\ \text{ms}
$$
*Four stages in series. Every stage waits for the one before it, even though three different units are involved.*

**Animation: One batch through the naive loop**
1. The CPU decodes and normalizes the batch for 20 ms. The GPU has nothing to do: no copy is in flight and no kernel is resident.
2. Now the 192 MB copy starts. cudaMemcpy blocks the calling thread, so the CPU is idle for the whole 16 ms rather than decoding the next batch.
3. The kernel runs for 24 ms. The copy engine is now idle, and so is the CPU: the next batch could have been decoded here but was not.
4. The 12 MB result comes back in 1 ms and the batch is done at 61 ms. Three hardware units each did useful work, but never at the same time.
5. The same picture with the idle time drawn in. The SMs are busy 24 of 61 ms, so 39.3 percent of wall time. Everything else is a hole you can fill with work from a neighboring batch.

**Animation: Where the 61 ms goes**
1. The four stages of one batch. The kernel is the largest single piece at 24 ms, but it is only 39.3 percent of the 61 ms total.
2. Split by what the GPU sees. 20 ms of host decode is pure GPU idle time (red); 41 ms involves the GPU. Making the kernel twice as fast would only cut the batch from 61 ms to 49 ms.

> **key:** The naive loop is slow for a scheduling reason, not a kernel reason. Three units that could run at once are being used one at a time. The rest of this course is the machinery for filling those holes: **pinned memory** (so copies can be asynchronous), **streams** (so work can be queued independently), **events** (so order is expressed without stalling), and **graphs** (so launching the work is cheap).

**Quiz:** In the naive loop, the kernel launch itself returns immediately. Why does the batch still take 61 ms?
A. Kernel launches are only asynchronous when a stream is given explicitly
B. cudaMemcpy always runs on a separate thread, which serializes with the launch
C. The SMs cannot accept a kernel while a copy engine is active
D. The D2H cudaMemcpy is in the same stream as the kernel and blocks the host until the kernel and the copy both finish

*Answer:* D. The D2H cudaMemcpy is in the same stream as the kernel and blocks the host until the kernel and the copy both finish. A launch with no stream argument goes into the legacy default stream and returns at once. The very next statement is a blocking cudaMemcpy in that same stream, so it cannot start until the kernel finishes, and it does not return to the host until the copy finishes. The host is pinned to the GPU's pace.

**Quiz:** Someone optimizes the kernel from 24 ms to 12 ms. What is the new batch time and the new SM utilization?
A. 49 ms, utilization 24.5 percent
B. 30.5 ms, utilization unchanged at 39.3 percent
C. 49 ms, utilization 39.3 percent
D. 37 ms, utilization 32.4 percent

*Answer:* A. 49 ms, utilization 24.5 percent. 20 + 16 + 12 + 1 = 49 ms, and the SMs are now busy 12 of those 49 ms, which is 24.5 percent. Halving the kernel bought 19.7 percent of wall time and made the imbalance worse. The 37 ms of host and copy time is where the remaining win lives.

## Lesson 2: Pinned host memory: the precondition for overlap

A normal host allocation from `malloc`, `new` or `mmap` is **pageable**. The operating system may swap those pages to disk or move them to different physical addresses at any time. The CUDA Programming Guide states it plainly: host allocations made through traditional mechanisms "are not page-locked, which means they may be swapped to disk or physically relocated by the operating system".

A DMA copy engine programs physical addresses and runs without the CPU. It cannot tolerate pages moving underneath it. So pageable memory cannot be the source or destination of a real asynchronous transfer.

**Page-locked** (also called **pinned**) memory is host memory the driver has asked the kernel to keep resident at a fixed physical address. The guide's rule: "Page-locked host memory is required for asynchronous copies between the CPU and GPU. Page-locked host memory also improves performance of synchronous copies."

What happens if you call `cudaMemcpyAsync` on a pageable buffer anyway? It does not fail. The guide's note is specific:

"`cudaMemcpyAsync()` will function correctly if host memory which is not pinned and page-locked is used, but it will revert to a synchronous behavior which will not overlap with other work."

Underneath, the driver stages the data. NVIDIA's transfer-optimization article describes the mechanism: when a transfer from pageable memory is invoked, "the CUDA driver must first allocate a temporary page-locked, or pinned, host array", copy your data into it with the CPU, and then DMA that array to the device. You pay an extra CPU-side memcpy, and the call behaves synchronously. This is the single most common reason an overlap attempt silently does nothing.

The CUDA Runtime API's [synchronization notes](https://docs.nvidia.com/cuda/cuda-runtime-api/api-sync-behavior.html) spell out what staging means for each call. A plain `cudaMemcpy` from pageable memory returns once your data has been copied into staging memory, while the DMA to the device may not have completed. For `cudaMemcpyAsync`, "if pageable memory must first be staged to pinned memory, the driver may synchronize with the stream and stage the copy into pinned memory".

How large the driver's staging buffer is, and whether a large transfer passes through it in several pieces, is not documented. This course simplifies staging to one extra CPU memcpy. Either way that CPU copy sits on the critical path of every pageable transfer, which is why pageable bandwidth depends on how fast the host runs memcpy, as the next measurements show.

**Animation: Pageable copy versus pinned copy**
1. The pageable path. Your data starts in a buffer the OS is free to move, so the driver cannot hand its addresses to a copy engine.
2. Step one: the driver copies your bytes into a temporary page-locked staging buffer using the CPU. This copy is extra work that did not exist in your code.
3. Step two: the copy engine moves the staging buffer to the device by DMA. Because the host had to participate, cudaMemcpyAsync behaves synchronously and overlaps with nothing.
4. Allocate with cudaMallocHost instead and the staging step disappears. One DMA, started by the host and finished by the engine while the host moves on.
5. The measured gap on the laptop system in NVIDIA's transfer article: 2.31 GB/s pageable against 5.77 GB/s pinned for a 16 MB host to device transfer.

How large is the bandwidth difference? It depends entirely on how fast the host can run that staging memcpy. NVIDIA's article reports results from its own small benchmark program, which times copies between host and device with CUDA events, for 16 MB transfers on two systems:

- Laptop (Core i7-2620M, NVS 4200M): host to device 2.308 GB/s pageable, 5.774 GB/s pinned. A factor of 2.50.
- Desktop (Core i7-3930K, GTX 680): host to device 5.369 GB/s pageable, 6.187 GB/s pinned. A factor of 1.15.

Same software change, very different payoff. On the weak-CPU laptop, 192 MB takes 83.17 ms pageable and 33.25 ms pinned. On the desktop, 35.76 ms against 31.03 ms. These numbers were measured in 2012 on devices of that era, so the absolute values do not transfer, but the shape of the result does: pinning raises bandwidth by an amount set by your host, and it is the only way to get asynchrony at all.

**Animation: Measured host to device bandwidth**
1. Pageable transfers first. The laptop manages 2.31 GB/s, the desktop 5.37 GB/s. The difference is the CPU doing the staging memcpy, not the link.
2. Now the pinned numbers. The laptop gains 2.50x, the desktop only 1.15x: its CPU was already fast enough that staging was not the bottleneck.
3. For scale, the best practices guide quotes roughly 12 GB/s for pinned transfers on a PCIe x16 Gen3 card, against a 16 GB/s theoretical link. Simplified: newer links and NVLink are much faster, but the pinned requirement is unchanged.

```
// Allocate page-locked host memory for anything you will stream.
float *h_in, *h_out;
cudaMallocHost(&h_in,  inBytes);   // page-locked, DMA-able
cudaMallocHost(&h_out, outBytes);

// Or page-lock a buffer you did not allocate (e.g. from a decoder library):
// cudaHostRegister(thirdPartyPtr, inBytes, cudaHostRegisterDefault);

cudaMemcpyAsync(d_in, h_in, inBytes, cudaMemcpyHostToDevice, stream);
// ... host is free here ...

cudaFreeHost(h_in);
cudaFreeHost(h_out);
// cudaHostUnregister(thirdPartyPtr);
```
*cudaMallocHost allocates page-locked memory; cudaHostAlloc does the same with extra flags; cudaHostRegister page-locks an existing range.*

**Predict:** A tensor is in pageable memory and you want it on the GPU fast. Is `t.pin_memory().to('cuda', non_blocking=True)` faster or slower than plain `t.to('cuda')`?

*Answer:* **Slower.** PyTorch's `non_blocking` and `pin_memory` guide times a one-million-element tensor (current build; the tutorial reruns on each docs build, so the digits change): `pageable_tensor.to('cuda:0')` 0.3749 ms, `pinned_tensor.to('cuda:0')` 0.3134 ms, `pageable_tensor.pin_memory()` 0.1058 ms alone, and `pageable_tensor.pin_memory().to('cuda:0')` 0.4281 ms, roughly 1.15x the direct copy (the exact ratio changes from build to build).

Pinning on the fly costs about what the staging copy cost, because it *is* a copy into page-locked memory, plus the page-locking itself. The guide warns the pattern "can be up to twice as slow". Pinning only pays when the buffer is **reused**: allocate it once, fill it many times.

> **warn:** Pinned memory is a scarce global resource, not a free optimization. The best practices guide calls it scarce and says overuse can hurt overall system performance; pinning is also more expensive than a plain allocation. PyTorch's CUDA notes add: "If you overuse pinned memory, it can cause serious problems when running low on RAM", and "pinning is often an expensive operation". Pin a small number of long-lived staging buffers sized to one chunk, not every tensor in your pipeline, and on a two-socket server allocate them from a thread bound to the socket the GPU is attached to (non-uniform memory access, NUMA; `nvidia-smi topo -m` shows which).

```
# PyTorch: pin once in the loader's worker, copy asynchronously in the train loop.
loader = DataLoader(ds, batch_size=32, num_workers=4, pin_memory=True)

for batch in loader:
    # non_blocking=True is only truly async because the batch is pinned
    x = batch.to("cuda", non_blocking=True)
    y = model(x)

# Unsafe in the other direction:
#   out = y.to("cpu", non_blocking=True)
#   out.mean()            # may read a half-filled buffer
# torch.cuda.synchronize() (or an event) is required before reading out.
```
*DataLoader(pin_memory=True) returns batches in pinned memory. PyTorch's guide warns that cuda_tensor.to("cpu", non_blocking=True).mean() "will result in erroneous outputs". That call returns before the bytes arrive, so mean may read a half-filled buffer; synchronize first.*

**Quiz:** Your profile shows a 16 ms H2D copy that never overlaps with the kernel, even though you call cudaMemcpyAsync on a non-default stream. What is the most likely cause?
A. The stream was created without cudaStreamNonBlocking
B. The GPU has only one copy engine
C. The host buffer came from malloc, so the copy reverted to synchronous behavior
D. The kernel and the copy touch the same device allocation

*Answer:* C. The host buffer came from malloc, so the copy reverted to synchronous behavior. A pageable source makes cudaMemcpyAsync revert to synchronous behavior that "will not overlap with other work". The stream flag matters only for interaction with the legacy default stream, a single copy engine still overlaps one transfer with kernels, and sharing a device allocation across streams is a correctness problem, not an overlap blocker.

**Quiz:** On which system does switching from pageable to pinned host memory help least, and why?
A. The laptop, because its link is slower so the copy dominates either way
B. Neither; the ratio is a property of the PCIe generation, not the host
C. The desktop, because a faster GPU hides the staging copy behind the kernel
D. The desktop, because its CPU runs the driver's staging memcpy fast enough that staging was not the bottleneck

*Answer:* D. The desktop, because its CPU runs the driver's staging memcpy fast enough that staging was not the bottleneck. Pageable transfers were 5.369 GB/s on the desktop against 2.308 GB/s on the laptop, so the desktop's staging memcpy was already near link speed and pinning only added 1.15x there, against 2.50x on the laptop. The bottleneck being removed is host-side, which is why the benefit is a property of the host.

**Quiz:** Which of these is a sound pinning policy for a server that handles 64 concurrent requests?
A. Call cudaHostRegister on every request buffer as it arrives and unregister on completion
B. Pin two staging buffers per worker stream, sized to one chunk, and reuse them for every request
C. Pin the whole request arena at startup so no request ever needs staging
D. Skip pinning and rely on the driver's staging buffer, which is pinned anyway

*Answer:* B. Pin two staging buffers per worker stream, sized to one chunk, and reuse them for every request. A small set of long-lived, reused staging buffers gets the asynchrony with bounded pinned footprint. Per-request registration pays the pinning cost on the critical path for every request; pinning a whole arena takes RAM away from the OS, which both NVIDIA and PyTorch warn against; and relying on the driver's staging buffer keeps the copy synchronous, which is exactly what we are trying to avoid.

## Lesson 3: Streams, the default stream trap, and events

A **stream** is an ordered work queue. The CUDA Programming Guide describes it as "an abstraction which allows the programmer to express a sequence of operations" that "operates like a work-queue", and the ordering rule is strict: "The order of execution of operations in a stream is sequential and the operations are executed in the order they are enqueued into the stream." Streams are **in-order** streams; an operation "cannot leap-frog other operations".

So within one stream, nothing is concurrent. Concurrency comes from using several streams: "the runtime will select a task to execute from the streams that have work available depending on the state of the GPU resources".

What may actually overlap is a hardware question. The guide lists host compute, device compute, host to device transfers, device to host transfers, within-device transfers and inter-device transfers, then warns that the real concurrency "will depend on the version of CUDA and the compute capability of the hardware". Compute capability is NVIDIA's version number for a GPU generation's feature set, such as 7.0 for Volta and 9.0 for Hopper.

The best practices guide gives the concrete device property: `asyncEngineCount`, the number of copy engines that can run alongside kernels. One copy engine means one transfer concurrent with kernels; two copy engines allow a host to device transfer, a device to host transfer and kernels all at once.

Device compute can also overlap device compute: kernels from two streams run at the same time only when the device supports concurrent kernels and the first kernel leaves SM resources free. Lesson 4 works through when that happens.

> **key:** Three independent facts, often confused. A stream gives you **ordering** (and is always sequential inside itself). Separate streams give you **permission** to overlap. The hardware (`asyncEngineCount`, concurrent kernel support, free SMs) decides whether overlap actually **happens**. Two streams on a one-copy-engine GPU will still serialize their two transfers against each other.

Now the trap that defeats most first attempts. When you omit the stream argument, your work goes to the **legacy default stream**, also called the NULL stream or stream 0. The guide: it "was shared amongst all host threads, is a blocking stream. When an operation is launched into this default stream, it will synchronize with all other blocking streams, in other words it will wait for all other blocking streams to complete before it can execute."

Streams from `cudaStreamCreate` are blocking streams by default. The implicit synchronization rule is: "Two operations from different streams cannot run concurrently if any CUDA operation on the NULL stream is submitted in-between them, unless the streams are non-blocking streams (created with the `cudaStreamNonBlocking` flag)."

One stray default-stream call in the middle of your pipeline therefore acts as a barrier across every other stream.

```
cudaStream_t s1, s2;
cudaStreamCreate(&s1);          // blocking stream
cudaStreamCreate(&s2);          // blocking stream

kernel1<<<grid, block, 0, s1>>>(...);
kernel2<<<grid, block>>>(...);          // legacy default stream
kernel3<<<grid, block, 0, s2>>>(...);
cudaDeviceSynchronize();

// kernel2 waits for kernel1, and kernel3 waits for kernel2.
// Two fixes:
//   cudaStreamCreateWithFlags(&s1, cudaStreamNonBlocking);
//   or compile with nvcc --default-stream per-thread
//   (or define CUDA_API_PER_THREAD_DEFAULT_STREAM)
```
*This is the guide's own example. All three kernels could in principle run at once; the default stream serializes them.*

**Animation: One default-stream launch serializes everything**
1. What the code looks like it asks for: three independent 10 ms kernels, all issued back to back, all running together.
2. What you get with blocking streams. kernel2 is on the NULL stream, so it waits for s1 to drain; kernel3 is then held behind the NULL stream. 30 ms instead of 10.
3. Create s1 and s2 with cudaStreamNonBlocking and the default stream stops synchronizing with them. All three are free to run together again, so you must synchronize explicitly before reading results.
4. The per-thread default stream, available since CUDA 7, gives every host thread its own default stream. The guide notes the legacy example then behaves exactly like the non-blocking one.

Streams give you order within a queue. **Events** give you order *across* queues, and timing, without stalling the host.

The guide calls events "a mechanism for inserting markers into a CUDA stream", "essentially like tracer particles". You record one with `cudaEventRecord(event, stream)`. Then:

- `cudaStreamWaitEvent(stream, event)` makes every command added to `stream` after the call "delay their execution until the given event has completed". This is a GPU-side dependency: the host never blocks.
- `cudaEventSynchronize(event)` blocks the host until the event completes, which is useful when the *host* has a dependency.
- `cudaEventQuery(event)` checks without blocking, so a host thread can do other work and poll.
- `cudaEventElapsedTime(&ms, start, stop)` returns the milliseconds between two recorded events.

The last one is the right way to time GPU work. An event records its timestamp when it reaches the front of its stream, so you measure device time rather than the time your host thread happened to be blocked.

```
// Order across streams with no host stall.
cudaEvent_t ready;
cudaEventCreate(&ready);

infer<<<grid, block, 0, compute>>>(d_in, d_out);
cudaEventRecord(ready, compute);              // marker after the kernel

cudaStreamWaitEvent(copyBack, ready, 0);      // GPU-side dependency
cudaMemcpyAsync(h_out, d_out, outBytes,
                cudaMemcpyDeviceToHost, copyBack);

// Timing, measured on the device:
cudaEvent_t t0, t1; float ms;
cudaEventCreate(&t0); cudaEventCreate(&t1);
cudaEventRecord(t0, compute);
infer<<<grid, block, 0, compute>>>(d_in, d_out);
cudaEventRecord(t1, compute);
cudaStreamSynchronize(compute);               // only now does the host wait
cudaEventElapsedTime(&ms, t0, t1);
```
*cudaStreamWaitEvent expresses the dependency on the GPU. Only the final cudaStreamSynchronize involves the host at all.*

**Animation: An event hands off from the compute stream to the copy stream**
1. The host launches the kernel into the compute stream. The launch returns immediately; nothing has run on the GPU yet.
2. The host records an event in the compute stream, right behind the kernel. The event will fire when the kernel has finished, not before.
3. The host tells the copy stream to wait for that event. This is enqueued as a GPU-side dependency; the host is not blocked by it.
4. The D2H copy is enqueued behind the wait. The host has now issued the whole pipeline and is free to decode the next batch.
5. On the device, the kernel finishes, the event fires, and the copy stream starts. No host round trip was needed to make this happen.
6. Only when the host actually needs the bytes does it synchronize. If you had used cudaDeviceSynchronize after every stage instead, you would have paid a host round trip each time.

PyTorch adds one more layer. Its **caching allocator** keeps the GPU memory that freed tensors leave behind and hands it to the next allocation, instead of returning it to CUDA, so that freeing does not have to synchronize the device the way `cudaFree` does. It ties each block to the stream the tensor was allocated on and reuses the block for later work on that stream, which is safe because one stream runs in order. A tensor used on a second stream breaks that assumption. `s0.wait_stream(s1)` makes all future work on stream s0 wait for the work already queued on stream s1. `t.record_stream(s)` tells the allocator that tensor t is in use on stream s, so its memory is not reused until the work queued on s when t was freed has finished.

> **warn:** In PyTorch the hazards are about the caching allocator, not just ordering. The CUDA notes say that with the default stream "PyTorch automatically performs necessary synchronization", but "when using non-default streams, it is the user's responsibility to ensure proper synchronization". They add that you must synchronize even with no read dependency on their tensor A, "because A may correspond to memory reallocated by the CUDA caching allocator". Use `wait_stream` and `record_stream`.

**Quiz:** You create four streams with cudaStreamCreate and issue, per chunk: H2D, kernel, D2H. Between chunk 1 and chunk 2 you add a cudaMemcpy (no stream) for a small constant buffer. What happens?
A. That copy is on the NULL stream, so it waits for all four blocking streams to drain and everything after it waits for the copy
B. Nothing changes; a small copy cannot affect scheduling
C. Only chunk 2's H2D is delayed, by the length of the small copy
D. The four streams keep overlapping but the results of chunk 1 become undefined

*Answer:* A. That copy is on the NULL stream, so it waits for all four blocking streams to drain and everything after it waits for the copy. The legacy default stream is a blocking stream: it waits for all other blocking streams, and they wait for it. Two operations from different streams cannot run concurrently if any NULL stream operation is submitted in between. The small copy becomes a full barrier. Creating the streams with cudaStreamNonBlocking, or compiling with --default-stream per-thread, removes it.

**Quiz:** You want the host to keep decoding while the GPU runs, but a later host step needs the first kernel's output. Which primitive fits?
A. cudaDeviceSynchronize after the kernel launch
B. cudaEventRecord after the kernel, then cudaEventQuery in the host's work loop, then the D2H copy once it reports cudaSuccess
C. cudaStreamWaitEvent on the host thread
D. cudaEventElapsedTime between two events recorded around the kernel

*Answer:* B. cudaEventRecord after the kernel, then cudaEventQuery in the host's work loop, then the D2H copy once it reports cudaSuccess. cudaEventQuery is the non-blocking check, so the host can keep doing chunks of its own work and start the dependent copy as soon as the event reports completion. This is exactly the guide's own cudaEventQuery example. cudaDeviceSynchronize waits for all streams of all host threads, cudaStreamWaitEvent orders a stream and not the host, and elapsed time only measures.

**Quiz:** A GPU reports asyncEngineCount = 1. You run two streams, each doing an H2D copy and a kernel. What overlap can you expect?
A. The two H2D copies run concurrently with each other and with the kernels
B. No overlap at all; one copy engine means strictly serial execution
C. Copies overlap only if both source buffers are in the same pinned allocation
D. One H2D copy at a time, but a copy can overlap with a kernel

*Answer:* D. One H2D copy at a time, but a copy can overlap with a kernel. The best practices guide ties this to asyncEngineCount: a GPU with one copy engine can perform one transfer and execute kernels concurrently, while two copy engines additionally allow a host to device and a device to host transfer at the same time. Streams give permission to overlap; the engine count caps how much overlap the hardware can deliver.

## Lesson 4: Two kernels at once: concurrency, stream priorities, comm overlap

So far every overlap was a copy beside a kernel. Streams also let two *kernels* share the GPU, but only sometimes. A tiny example: kernel A has 100 blocks, kernel B has 20, and the GPU has 108 SMs. Put them on two streams and B can slip into the 8 SMs that A leaves empty. Put B beside a kernel that already fills all 108 SMs and B waits, even on its own stream.

The reason is the occupancy rule from the CUDA programming model course: a thread block runs on one SM, and an SM holds only as many blocks as its registers, shared memory and block slots allow. The Programming Guide adds that a block, once placed, in most cases runs to completion on that SM. So a second kernel's blocks can start only where the first kernel left room, or as the first kernel's blocks finish.

The best practices guide lists the preconditions. The device must support **concurrent kernel execution**, reported by the `concurrentKernels` field of `cudaDeviceProp`. The kernels must be in non-default streams, because a kernel on the default stream begins only after all preceding work on the device has completed, and nothing else starts until it finishes (the trap from lesson 3). And they must belong to the same CUDA context, the per-device state a process holds (its allocations, streams and loaded kernels): the guide says only one context runs work on a GPU at any moment and contexts sharing a GPU are time-sliced, so two processes, each with its own context, take turns rather than run kernels side by side, unless NVIDIA's Multi-Process Service (MPS) merges them; Multi-Instance GPU (MIG) instead splits an A100- or H100-class card into isolated partitions with their own SMs and memory, and green contexts (CUDA 12.4 and later) set aside groups of SMs inside one process.

To see the consequences, a toy model computed by a small simulator: 108 SMs, one resident block per SM (say each block uses so much shared memory that only one fits), kernel A with blocks of 1.00 ms, kernel B with 20 blocks of 0.25 ms. When an SM frees up, the toy dispatcher hands it the next waiting block of the earliest-launched runnable kernel.

Simplified: NVIDIA does not document the hardware block scheduler's policy, real blocks vary in length, and several blocks usually share an SM. The shape of the result does not depend on those details: a kernel can only use SMs that are free.

**Predict:** Kernel A (100 blocks of 1.00 ms) and kernel B (20 blocks of 0.25 ms) on a 108-SM toy GPU, one block per SM. On one stream the pair takes 1.25 ms. On two streams, how long?

*Answer:* **1.00 ms**, a 1.25x speedup. A leaves 8 SMs empty, and B's blocks fill them in waves of 8, 8 and 4, finishing at 0.75 ms, inside A's 1.00 ms. B did not need a whole GPU, only the leftovers.

It is not 0.25 ms faster for free in general: the gain exists only because A's grid was smaller than the GPU. Give A 108 blocks or more and the same two streams gain nothing, as the next scenes show.

**Animation: Where the second kernel's blocks can go (toy 108-SM GPU)**
1. One stream, A has 100 blocks. A holds 100 SMs for 1.00 ms while 8 SMs sit idle. B is queued behind A in the same stream, so it starts at 1.00 ms and the pair takes 1.25 ms.
2. Two streams. B's blocks take the 8 idle SMs at once, in waves of 8, 8 and 4, and B finishes at 0.75 ms. Total 1.00 ms: the whole gain came from SMs that A left empty.
3. Now A has 216 blocks, two full waves, and B arrives at 0.10 ms on its own stream. Every SM is busy. At 1.00 ms A's second wave was waiting first and takes all 108 SMs. B starts at 2.00 ms: no overlap at all.
4. Same launch, but B's stream has the higher priority. Running blocks are not preempted, so B still waits for wave 1. At 1.00 ms B's 20 blocks go first and finish at 1.25 ms instead of 2.25 ms; A's last 20 blocks slip to 2.25 ms. Total unchanged.

**Stream priorities** say which *waiting* work matters more. Create the stream with `cudaStreamCreateWithPriority`. Lower numbers mean higher priority, the default is 0, and `cudaDeviceGetStreamPriorityRange` returns the meaningful range; values outside it are clamped. The Runtime API reference describes priorities as "a hint to preferentially run work with higher priority when possible" that "do not preempt already-running work or provide any other functional guarantee on execution order". The Programming Guide adds that they apply mainly to kernel launches and may not be respected for memory transfers.

That is exactly the last scene: priority moved B to the front of the queue for the next free SM, cutting B's latency from 2.15 ms to 1.15 ms after its arrival, and it cost A 0.25 ms. It did not create a single extra SM.

```
// Needs an NVIDIA GPU.
int leastPri, greatestPri;      // lower number = higher priority
cudaDeviceGetStreamPriorityRange(&leastPri, &greatestPri);

cudaStream_t bulk, urgent;
cudaStreamCreateWithPriority(&bulk,   cudaStreamNonBlocking, leastPri);
cudaStreamCreateWithPriority(&urgent, cudaStreamNonBlocking, greatestPri);

bigKernel<<<216, 256, smem, bulk>>>(...);     // fills every SM
smallKernel<<<20, 256, smem, urgent>>>(...);  // its waiting blocks go first

// PyTorch: s = torch.cuda.Stream(priority=-1)   (lower = higher priority)
```
*Names and argument order from the CUDA Runtime API reference. cudaDeviceGetStreamPriorityRange returns 0 for both values on a device without stream priorities. PyTorch's torch.cuda.Stream takes a priority argument with the same convention.*

The biggest practical use of kernel concurrency in serving is **communication overlap**. With tensor parallelism (from the GPU and inference basics course), each layer's partial results are summed across GPUs with an all-reduce. NCCL, NVIDIA's collective communication library, takes a stream as the last argument of every collective; per its [stream semantics](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/streams.html), the call returns once the operation is enqueued, and the collective then runs asynchronously on the device, so events order it like any kernel.

Two catches. First, NCCL's work runs as CUDA blocks: its [environment variable notes](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html) say that fewer channels means fewer "CUDA blocks used for communication, hence the impact on GPU computing resources". Communication competes for SMs exactly as kernel B did above. Second, the next layer needs the all-reduce's result, so there is nothing independent to run beside it, unless you create something.

NanoFlow (Zhu et al., 2024) creates it by splitting a batch into smaller **nano-batches** and running the operations on each one, so that one nano-batch's communication overlaps another's compute. (SGLang's v0.4 post cites NanoFlow for the related idea of overlapping CPU scheduling with GPU work, lesson 9.)

Toy numbers, computed by script: per layer, 1.00 ms of compute and a 0.40 ms all-reduce for the full batch, both assumed to scale linearly with batch size. Without a split, each layer costs 1.40 ms and 32 layers take 44.80 ms. Split in two: half 1's all-reduce runs while half 2 computes, and the next layer's half 1 starts as soon as its own all-reduce is done. 32 layers take 32.20 ms: the compute stream never waits, and only the last 0.20 ms all-reduce is exposed. Simplified: small GEMMs are less efficient than big ones, and communication blocks take SMs from compute, so real gains are smaller.

**Animation: Two layers of tensor-parallel compute and all-reduce (toy)**
1. Whole batch: layer 0 computes for 1.00 ms, then its all-reduce runs 0.40 ms while the compute stream has nothing it is allowed to do. Two layers take 2.80 ms.
2. Two halves. Half 1's all-reduce (0.50 to 0.70 ms) runs while half 2 computes. Layer 1's half 1 needs only half 1's result, so the compute stream runs back to back. Two layers take 2.20 ms.

> **key:** A second stream gives a kernel *permission* to run beside another; free SM resources decide whether it *does*. Priority decides who gets the next free SM, never who gets evicted. Communication overlaps compute only when there is independent compute to overlap it with, which usually means splitting the batch.

**Quiz:** A 216-block decode kernel (two full waves on 108 SMs, one block per SM) is running. 0.10 ms later you launch a 20-block kernel on a second stream of equal priority. In the toy model, when does the small kernel start?
A. At 0.10 ms, because separate streams always run concurrently
B. At 1.00 ms, as soon as the first wave frees SMs
C. At 2.00 ms: every SM is busy, and when wave 1 ends the big kernel's waiting blocks were queued first
D. Never, because two kernels cannot share a GPU

*Answer:* C. At 2.00 ms: every SM is busy, and when wave 1 ends the big kernel's waiting blocks were queued first. Streams only permit overlap. With every SM occupied there is no room, and the dispatcher serves the earlier-launched kernel's remaining 108 blocks first when wave 1 finishes. The small kernel gets SMs only at 2.00 ms and ends at 2.25 ms, exactly as if it were on the same stream.

**Quiz:** Same situation, but you create the small kernel's stream with the greatest priority from cudaDeviceGetStreamPriorityRange. What changes?
A. It preempts running blocks and starts at 0.10 ms
B. It starts at 1.00 ms and ends at 1.25 ms; the big kernel ends 0.25 ms later, at 2.25 ms; the total is unchanged
C. Both kernels finish sooner, because a high-priority stream raises the SM clock
D. Nothing, because priorities apply only to memory copies

*Answer:* B. It starts at 1.00 ms and ends at 1.25 ms; the big kernel ends 0.25 ms later, at 2.25 ms; the total is unchanged. Priorities "do not preempt already-running work", so the small kernel still waits for wave 1. When SMs free up at 1.00 ms its waiting blocks are preferred, so it finishes at 1.25 ms. The big kernel's last 20 blocks start 0.25 ms later. Priority reorders the queue; it does not add capacity.

**Quiz:** In tensor-parallel decode you move each layer's all-reduce to a separate stream, but the profile shows no overlap at all. What is the most likely reason?
A. NCCL ignores the stream argument and always uses the default stream
B. The all-reduce must run on a lower-priority stream to overlap
C. All-reduces run on the copy engines, which are busy with H2D copies
D. The next layer's compute needs the all-reduce's result, so no independent work exists to run beside it; split the batch so one part's all-reduce overlaps another part's compute

*Answer:* D. The next layer's compute needs the all-reduce's result, so no independent work exists to run beside it; split the batch so one part's all-reduce overlaps another part's compute. A separate stream only allows overlap of independent work. Every layer's compute depends on the previous all-reduce, so the dependency chain is serial. Splitting into nano-batches creates independent work: in the toy model, 32 layers drop from 44.80 ms to 32.20 ms. NCCL does honor its stream argument, and its collectives run as CUDA blocks on the SMs.

## Lesson 5: A worked pipeline: four chunks, and the copy-bound crossover

Now we build the real thing. Split the batch into $n$ chunks and give each chunk its own stream. Inside a stream the three operations stay correctly ordered (H2D, then kernel, then D2H). Across streams they are free to overlap, so chunk 1's copy runs while chunk 0's kernel runs.

This is the best practices guide's "staged concurrent copy and execute" pattern. Take our batch from lesson 1, GPU side only for the moment: 192 MB in, 12 MB out, 24 ms of kernel. With $n = 4$ chunks:

- H2D per chunk: 48 MB at 12 GB/s = **4.00 ms**
- Kernel per chunk: 24 / 4 = **6.00 ms**
- D2H per chunk: 3 MB at 12 GB/s = **0.25 ms**

One stream, four chunks: 4 x (4.00 + 6.00 + 0.25) = **41.00 ms**, exactly the serial GPU time from lesson 1.

The timelines below give H2D and D2H a lane each, which assumes the GPU reports `asyncEngineCount` of 2. With one copy engine the two directions share it.

```
const int n = 4;
cudaStream_t stream[n];
for (int i = 0; i < n; ++i)
    cudaStreamCreateWithFlags(&stream[i], cudaStreamNonBlocking);

for (int i = 0; i < n; ++i) {
    size_t off     = i * chunkElems;
    size_t outOff  = i * outChunkElems;
    cudaMemcpyAsync(d_in + off, h_in + off, chunkBytes,
                    cudaMemcpyHostToDevice, stream[i]);
    infer<<<blocks, threads, 0, stream[i]>>>(d_in + off, d_out + outOff);
    cudaMemcpyAsync(h_out + outOff, d_out + outOff, outChunkBytes,
                    cudaMemcpyDeviceToHost, stream[i]);
}

// Issue all independent work first, synchronize as late as possible.
for (int i = 0; i < n; ++i) cudaStreamSynchronize(stream[i]);
```
*h_in and h_out must be page-locked. The guide's own concurrency advice: issue all independent operations before dependent ones, and delay synchronization as long as possible.*

**Predict:** Four streams, each stage one quarter as long. Serial was 41.00 ms. What does the overlapped version take: about 10 ms, about 20 ms, or about 28 ms?

*Answer:* **28.25 ms**, a 1.4513x speedup. Not 10 ms.

Overlap does not divide the work; it hides the *smaller* stages behind the largest one. There is only one set of SMs, so all four kernels still have to take their turn: 4 x 6.00 = 24.00 ms of kernel time is unavoidable. What you remove is the copy time that used to sit in front of and behind each kernel. Only the first chunk's H2D (4.00 ms) and the last chunk's D2H (0.25 ms) are left exposed.

24.00 + 4.00 + 0.25 = 28.25 ms.

This is a three-stage pipeline with one server per stage (each stage, a copy engine or the SMs, works on one chunk at a time), so the schedule has a closed form. With identical per-chunk times, the makespan (the time from the first chunk starting to the last chunk finishing) is the time for one chunk to walk through every stage, plus the remaining chunks paced by the slowest stage. Why: the first chunk needs the sum of all the stage times to get through. After that, the slowest stage finishes one chunk per its own stage time, and the faster stages around it can neither speed it up nor hold it back, so each of the other $n-1$ chunks adds exactly the slowest stage time:

$$
T_{\text{overlap}} = \underbrace{\sum_s t_s}_{\text{fill the pipe}} + (n-1)\,\underbrace{\max_s t_s}_{\text{bottleneck}} = 10.25 + 3 \times 6.00 = 28.25\ \text{ms}
$$
*In words: one chunk walks all three stages, 4.00 plus 6.00 plus 0.25 equals 10.25 ms, then each of the other three chunks adds the slowest stage, the 6.00 ms kernel, which sets the steady-state rate.*

The best practices guide states the same result as a rule of thumb in terms of totals. With $t_E$ the total execution time and $t_T$ the total transfer time, when execution dominates the staged version is about $t_E + t_T/n$, and when transfer dominates it is about $t_T + t_E/n$. Here $t_E = 24.00$ and $t_T = 16.00 + 1.00 = 17.00$:

$24.00 + 17.00/4 = 28.25$ ms. The same answer.

And if you also chunk the host decode, so the CPU prepares chunk $i+1$ while the GPU works on chunk $i$, the per-chunk host stage is 20/4 = 5.00 ms, still under the 6.00 ms kernel stage. Four stages now: 15.25 + 3 x 6.00 = **33.25 ms** for the whole batch, against 61.00 ms serial. That is **1.8346x**, and throughput goes from 16.39 to 30.08 batches per second.

**Animation: Four chunks: serial, then overlapped**
1. One stream, four chunks. Chunking alone changes nothing: 41.00 ms, with each engine idle while the other works.
2. Four streams now. Chunk 0 walks the pipeline exactly as before: copy 0 to 4 ms, kernel 4 to 10 ms, result back by 10.25 ms. Filling the pipe costs 10.25 ms once.
3. Chunk 1's copy runs from 4 to 8 ms, inside chunk 0's kernel. Its data is on the device long before the SMs are free at 10 ms, so its kernel starts with no copy wait at all.
4. All four chunks. The H2D engine finishes at 16 ms and then idles; the SMs run back to back from 4 to 28 ms with no gaps. The kernel stage is now the pacemaker.
5. Switch the input from fp16 to fp32 and nothing else. H2D per chunk doubles to 8.00 ms, which now exceeds the 6.00 ms kernel. The copy engine becomes the pacemaker and the SMs start showing gaps.

The crossover is easy to compute. The pipeline is compute-bound while the per-chunk H2D time is below the per-chunk kernel time, and copy-bound above it. Setting them equal gives the chunk size at which the two stages balance, for a fixed 6 ms of kernel work per chunk:

$B^{*} = \text{bandwidth} \times t_{\text{kernel per chunk}} = 12\ \text{GB/s} \times 6.00\ \text{ms} = 72\ \text{MB}$ per chunk, which is 12 MB of input per millisecond of kernel.

We are at 48 MB per chunk, 8 MB per millisecond of kernel, so the bytes per unit of work can grow by half before copies start setting the pace; a bigger batch or a different chunk count does not move this line. The fp32 switch pushes us to 96 MB per chunk for the same 6 ms of work, past the balance point: serial 57.00 ms, overlapped 38.25 ms (1.4902x), and the ceiling is now the 32.00 ms of total host to device time, not the 24.00 ms of kernel. More streams cannot help below that.

**Animation: Speedup against number of chunks, and its ceiling**
1. Our fp16 case: tT = 17 ms of copy against tE = 24 ms of kernel. At n = 4 the speedup is 1.4513x; the ceiling is 41/24 = 1.7083x however many streams you add.
2. The curve is steep then flat: n = 2 gives 1.2615x, n = 4 gives 1.4513x, n = 8 gives 1.5694x, n = 16 gives 1.6359x. Past a handful of chunks you are buying very little and paying more launch overhead.
3. fp32 input: tT = 33 ms now exceeds tE = 24 ms. The formula flips to tT + tE/n, so the ceiling plotted here is 57/33 = 1.7273x, with transfers as one stage; given a separate D2H engine it is 57/32 = 1.7812x. Attack the link now, not the kernel.
4. A badly copy-bound case, tT = 60 ms. Overlap still helps (up to 1.40x) but the pipeline is now a copy pipeline with a kernel hidden inside it. Fix it by sending fewer bytes: copy fp8 or int8, or keep the tensor resident on the device.

> **key:** Overlap hides the smaller stages behind the largest one; it never removes the largest one. Your speedup ceiling is $(\sum_s t_s) / (\max_s t_s)$, reached as $n$ grows, and in the steady state the pipeline runs at the rate of its slowest stage. Before adding streams, work out which stage that is. If it is already the kernel, overlap buys you the copies and nothing more.

**Quiz:** Per chunk: H2D 4.00 ms, kernel 6.00 ms, D2H 0.25 ms. You go from 4 chunks to 16. What happens to the batch time?
A. It falls from 28.25 ms to about 7 ms, since there are four times as many streams
B. It falls from 28.25 ms to 25.06 ms and can never go below 24.00 ms
C. It stays at 28.25 ms; the number of streams does not change the schedule
D. It rises, because 16 streams exceed the number of copy engines

*Answer:* B. It falls from 28.25 ms to 25.06 ms and can never go below 24.00 ms. With n chunks the makespan is 24 + 17/n ms, so n = 16 gives 25.06 ms (1.6359x) against 28.25 ms (1.4513x) at n = 4. The 24.00 ms of total kernel time is irreducible because there is one set of SMs, so 24.00 ms is the floor and 1.7083x the ceiling, as long as each smaller chunk still has enough blocks to fill every SM.

**Quiz:** Same pipeline, but you move to a link that is twice as fast, so H2D per chunk drops from 4.00 to 2.00 ms and D2H to 0.125 ms. What is the new 4-chunk time?
A. 14.13 ms, half of before
B. 24.00 ms, the kernel total exactly
C. 26.13 ms, and the speedup over the new serial time drops to 1.24x
D. 28.25 ms, unchanged, because the kernel was already the bottleneck

*Answer:* C. 26.13 ms, and the speedup over the new serial time drops to 1.24x. Makespan is sum + (n-1) x max = (2.00 + 6.00 + 0.125) + 3 x 6.00 = 26.13 ms. New serial time is 4 x 8.125 = 32.50 ms, so the speedup from overlap falls to 1.24x. Faster links make the absolute time better and the overlap win smaller, because there is less copy time left to hide.

**Quiz:** You chunk the host decode too, and measure the host stage at 8.00 ms per chunk (kernel stays 6.00 ms). What paces the pipeline and what is the 4-chunk time?
A. The host, at 8.00 ms per chunk: 18.25 + 3 x 8.00 = 42.25 ms
B. The kernel, at 6.00 ms per chunk: 18.25 + 3 x 6.00 = 36.25 ms
C. Neither; the host runs on a different device so it does not enter the makespan
D. The H2D copy, since it is the stage directly after the host

*Answer:* A. The host, at 8.00 ms per chunk: 18.25 + 3 x 8.00 = 42.25 ms. The host is just another single-server stage in the pipeline, and the makespan is set by whichever stage is largest. At 8.00 ms it overtakes the 6.00 ms kernel, giving (8.00 + 4.00 + 6.00 + 0.25) + 3 x 8.00 = 42.25 ms, with 2.00 ms of SM idle per chunk. The fix is more host parallelism (more decode threads or loader workers), not more CUDA streams.

**Quiz:** You build this four-stream pipeline, but the profile shows every chunk's copies and kernel running strictly one after another, with no overlap at all. Each call takes its own non-blocking stream. What do you check first?
A. Whether the host buffers are pinned, since pageable copies are staged and can be synchronous
B. Whether the GPU has two copy engines, since one engine cannot overlap any copy with a kernel
C. Whether the chunks are too small, since kernels shorter than 1 ms never overlap with copies
D. Whether the streams have priorities, since equal-priority streams run in creation order

*Answer:* A. Whether the host buffers are pinned, since pageable copies are staged and can be synchronous. This is lesson 2's precondition. From pageable memory the driver stages each copy through a pinned buffer of its own, and the call may be synchronous with respect to the host, so the host cannot queue the next chunk's work while the copy runs. One copy engine is enough to overlap a copy with a kernel, and neither chunk size nor priority creates or prevents overlap.

## Lesson 6: CUDA Graphs: paying the launch cost once

Overlap fixes the copies. There is a second kind of waste that overlap cannot touch: the CPU cost of *issuing* the work.

The CUDA Programming Guide spells out what a launch costs. "When you place a kernel into a stream, the host driver performs a sequence of operations in preparation for the execution of the kernel on the GPU. These operations, necessary for setting up and launching the kernel, are an overhead cost which must be paid for each kernel that is issued. For a GPU kernel with a short execution time, this overhead cost can be a significant fraction of the overall end-to-end execution time."

That is exactly the shape of an inference decode step (one pass of a language model that produces one new token): dozens or hundreds of small kernels per token, each only microseconds long. A **CUDA graph** records that whole sequence once and replays it. "A graph is defined separately from its execution. This allows a graph to be defined once and then launched repeatedly", so "CPU launch costs are reduced compared to streams, because much of the setup is done in advance".

NVIDIA's CUDA Graphs article measures the effect with a deliberately tiny kernel. On a Tesla V100 with CUDA 10.1, a kernel the article calls `shortKernel` takes **2.9 us** (us is microseconds, millionths of a second). It is launched `NKERNEL = 20` times per step for `NSTEP = 1000` steps, so 20000 launches in all. Measured time per kernel:

- Synchronize after every launch: **9.6 us** (6.7 us of overhead, 69.8 percent of wall time)
- Launches overlapped, one synchronize per step: **3.8 us** (0.9 us, 23.7 percent)
- Replayed from a CUDA graph: **3.4 us** (0.5 us, 14.7 percent)

Over 20000 kernels that is 192.0 ms, 76.0 ms and 68.0 ms. The floor, if overhead vanished entirely, would be 58.0 ms.

**Animation: Time per kernel for 2.9 us of real work**
1. The kernel is 2.9 us. Synchronizing after each launch costs 9.6 us per kernel: the host round trip is more than twice the work.
2. Stop synchronizing inside the step and let the launches pipeline: 3.8 us per kernel. Most of the damage was the host waiting, not the launch itself.
3. Capturing the 20 launches into a graph and replaying it gives 3.4 us: 1.1176x over overlapped launches, 2.8235x over per-launch synchronize. The remaining 0.5 us is the per-kernel cost a graph cannot remove.

Two things to read off those numbers before reaching for graphs.

First, the big win was free: dropping the per-launch synchronize took 9.6 us to 3.8 us, a 2.53x improvement with no new API. Graphs then added 1.1176x on top. If your profile shows the host blocking after every launch, fix that first.

Second, graphs are not free to build. The article reports roughly **400 us** to create and instantiate the graph (instantiating, with `cudaGraphInstantiate`, checks the recorded graph and turns it into an executable one, doing the launch setup once), and that the first launch is about 33 percent slower than later ones. Replay saves 3.8 minus 3.4 = 0.4 us per kernel over overlapped launches, so you break even after 400 / 0.4 = **1000 kernel launches**, which is 50 steps of 20. Amortized over all 20000 kernels, setup is 0.020 us per kernel, negligible. So graphs pay off only for a shape you replay many times, which is the normal case for a decode loop and never the case for a one-shot computation.

One more cost hides in that 400 us: it is paid **per shape**. A graph replays the exact launches it recorded, with the same grid sizes, arguments and addresses. If the next step has a different batch size, the recorded graph no longer describes it, and you must capture and instantiate again. A server whose batch size changes every step cannot pay 400 us each time; the fix is to capture a fixed set of shapes ahead of time, shown later in this lesson.

**Animation: When launch overhead is worth attacking**
1. With 0.9 us of launch overhead, a 2.9 us kernel loses 23.68 percent of its wall time to launching. At 10 us that is 8.26 percent, at 50 us 1.77 percent, at 500 us 0.18 percent.
2. Set the overhead to 6.7 us, the per-launch-synchronize case. Even a 50 us kernel now loses 11.8 percent. Removing host synchronization inside the step matters far more than the launch path itself.
3. Back to 0.9 us and look to the right. Beyond roughly 100 us per kernel both curves are under 1 percent and a graph can save you almost nothing. Graphs are a cure for many small kernels, not for big ones.

```
bool graphCreated = false;
cudaGraph_t graph;
cudaGraphExec_t instance;

for (int istep = 0; istep < NSTEP; ++istep) {
    if (!graphCreated) {
        cudaStreamBeginCapture(stream, cudaStreamCaptureModeGlobal);
        for (int k = 0; k < NKERNEL; ++k)
            shortKernel<<<blocks, threads, 0, stream>>>(out_d, in_d);
        cudaStreamEndCapture(stream, &graph);
        cudaGraphInstantiate(&instance, graph, NULL, NULL, 0);
        graphCreated = true;        // ~400 us, paid once
    }
    cudaGraphLaunch(instance, stream);
    cudaStreamSynchronize(stream);
}
```
*Stream capture, from the Programming Guide's own listing. Work issued to a capturing stream is not executed; it is appended to a graph.*

Capture is not always possible, and the rules are specific.

The CUDA guide: capture works "on any CUDA stream except `cudaStreamLegacy` (the NULL stream)". Recall from lesson 4 that a context is a process's per-device state. While any stream in the context is being captured and was not created with `cudaStreamNonBlocking`, "any attempted use of the legacy stream is invalid", and "it is therefore also invalid to call synchronous APIs in this case", with `cudaMemcpy` named as an example. It is also invalid "to synchronize or query the execution status of a stream which is being captured". Break any of these and "any associated capture graphs are invalidated": `cudaStreamEndCapture` then returns an error and a NULL graph.

PyTorch's CUDA notes list the same constraints in framework terms: "Capture must occur on a non-default stream", "Ops that synchronize the CPU with the GPU (e.g., `.item()` calls) are prohibited", "Dynamic control flow (based on CPU or GPU data) is prohibited", "Dynamic shapes are prohibited", "CPU work is not captured" and will "be elided during replay", and "Every replay reads from and writes to the same (virtual) memory addresses". (`.item()` turns a one-element GPU tensor into a Python number, so the CPU must wait for the GPU to compute it and copy it back.)

They also require warmup: "Before capture, warm up the workload to be captured by running a few eager iterations" (eager means running the operations normally, one call at a time, with no capture), and "Warmup must occur on a side stream".

> **warn:** "CPU work is not captured" is the one that bites in inference. If your decode step contains host-side sampling, a tokenizer call, a Python branch on a logit, or a `.item()` to test a stop condition, that code is either rejected at capture time or silently dropped at replay. A graph replays a fixed sequence of GPU operations at fixed addresses with fixed shapes. Everything variable must move out of the captured region, or run on the device (PyTorch allows `torch.cond` for GPU-data control flow).

Inference code in Python reaches graphs through PyTorch: by hand with `torch.cuda.CUDAGraph` and the `torch.cuda.graph` context manager, or through `torch.compile(mode="reduce-overhead")`, which does the warmup, capture and static buffers for you and records one graph per input shape. The CUDA semantics notes give the recipe. Allocate **static** input and output tensors that live as long as the graph. Warm up a few eager iterations on a side stream. Capture once. Then, for every new batch, copy the data into the static input, call `replay()`, and read the static output.

What a replay saves, in the notes' words: it "skips all layers of argument setup and kernel dispatch, including Python, C++, and CUDA driver overheads", and submits the entire graph's work "with a single call to cudaGraphLaunch".

```
# Needs an NVIDIA GPU. Pattern from PyTorch's CUDA semantics notes.
static_in = torch.zeros(B, D, device="cuda")       # fixed address, fixed shape

s = torch.cuda.Stream()                           # warm up on a side stream
s.wait_stream(torch.cuda.current_stream())
with torch.cuda.stream(s):
    for _ in range(3):
        static_out = model(static_in)
torch.cuda.current_stream().wait_stream(s)

g = torch.cuda.CUDAGraph()
with torch.cuda.graph(g):                         # capture: nothing executes
    static_out = model(static_in)

for batch in batches:                             # every batch has shape (B, D)
    static_in.copy_(batch)                        # new data, same address
    g.replay()                                    # one launch for the whole step
    use(static_out)                               # read before the next replay
```
*torch.cuda.graph sets a side stream for capture by itself. The output tensor is overwritten by every replay, so read or clone it first.*

```
# Per-op CPU cost of eager PyTorch, measured on CPU (no GPU needed).
import time, torch
torch.set_num_threads(2)

def per_op_us(numel, ops=20000):
    x = torch.zeros(numel)
    for _ in range(200):                  # warm up
        x = x + 1
    t0 = time.perf_counter()
    for _ in range(ops):
        x = x + 1                         # one dispatched op per iteration
    return (time.perf_counter() - t0) / ops * 1e6

for numel in (8, 1_000, 100_000, 1_000_000):
    us = per_op_us(numel, ops=20000 if numel <= 1000 else 500)
    print(f"{numel:>9} elements: {us:8.2f} us per add")
```
*How large is the Python and dispatcher part of a launch? You can measure it on any machine: time one tiny op many times.*

Output with PyTorch 2.15 on two CPU threads (a rerun gave 0.72 and 0.76 us for the small sizes, so expect about 10 percent variation with system load):

```
        8 elements:     0.67 us per add
     1000 elements:     0.69 us per add
   100000 elements:    11.29 us per add
  1000000 elements:    40.28 us per add
```

The first two lines are the same. About 0.7 us per op is pure CPU cost, Python plus PyTorch's dispatcher, paid whatever the tensor size; the real work only shows up at 100,000 elements. On a GPU the eager path pays this plus the CUDA driver's launch for every kernel, and a decode step issues hundreds of them. Graph replay pays it once per step.

Graphs have fixed shapes, but a server's batch changes every step. The standard answer is **bucketing**: capture one graph per size in a list, and pad each batch up to the smallest captured size that holds it. Padded rows compute values nobody reads; a batch above the largest size runs eagerly. Every captured graph costs capture time and GPU memory (how captures share a memory pool is covered in the *GPU memory allocators* course, which is not a prerequisite), so the list trades padding waste against graph count. The *vLLM attention backends* and *SGLang* courses, also outside this course's prerequisites, give the lists those engines use.

Why not patch one graph instead? `cudaGraphExecUpdate` can update an instantiated graph in place from a **topologically identical** graph, which the guide calls much more efficient than re-instantiating. It fits a step whose kernel arguments or pointers changed. A new batch size that changes which kernels run, or how many, changes the topology, and that needs a fresh instantiation.

```
# Pad each batch up to the smallest captured size that holds it.
import bisect

def pad(b, sizes):
    i = bisect.bisect_left(sizes, b)
    return sizes[i] if i < len(sizes) else None   # None: run eagerly

pow2 = [1, 2, 4, 8, 16, 32, 64, 128]
step8 = [1, 2, 4] + list(range(8, 129, 8))        # 1, 2, 4, 8, 16, ..., 128

for name, sizes in (("powers of 2", pow2), ("1, 2, 4, then every 8", step8)):
    real = padded = 0
    worst = (0, 0)
    for b in range(1, 129):                       # every batch size equally likely
        p = pad(b, sizes)
        real += b; padded += p
        worst = max(worst, ((p - b) / p, b))
    print(f"{name}: {len(sizes)} graphs, wasted rows {100*(padded-real)/padded:.1f}%, "
          f"worst {100*worst[0]:.1f}% at batch {worst[1]}")

# powers of 2: 8 graphs, wasted rows 24.4%, worst 49.2% at batch 65
# 1, 2, 4, then every 8: 19 graphs, wasted rows 4.9%, worst 43.8% at batch 9
```
*Run with plain Python; the last two lines are its real output. Batch sizes 1 to 128 are weighted equally, a stated assumption: real traffic is rarely uniform.*

**Animation: Rows computed for six batches under two bucket lists**
1. The real batch sizes. Each one must run on a captured graph at least this large, or eagerly.
2. Powers of two (8 graphs): 4, 16, 64, 128, 128. Batch 65 computes 128 rows, 49.2 percent of them padding. 129 is above the largest graph and runs eagerly (drawn as 129).
3. 1, 2, 4, then every 8 (19 graphs): 4, 16, 40, 72, 104. Waste over all sizes falls from 24.4 to 4.9 percent, for 11 more captures. Small batches still waste the most: 9 pads to 16, 43.8 percent.

**Quiz:** Your decode step issues 180 kernels averaging 40 us each and you replay the step 2000 times. Launch overhead is about 0.9 us per kernel. Is a CUDA graph worth capturing?
A. Yes: 180 kernels is many small kernels, exactly the graph case
B. No: graphs only help when kernels are under 3 us
C. Yes: 360000 launches easily amortize the 400 us instantiation
D. Probably not much: overhead is at most about 2.2 percent of the step, so a graph can recover at most a fraction of that

*Answer:* D. Probably not much: overhead is at most about 2.2 percent of the step, so a graph can recover at most a fraction of that. At 40 us per kernel, 0.9 us of overhead is at most 0.9/40.9 = 2.2 percent of wall time, and a graph removes only part of that (0.9 us to 0.5 us in the measured case), so the ceiling is roughly 1 percent. Amortization is fine and 180 kernels is a lot, but neither matters if the overhead being removed is tiny. Measure the fraction first.

**Quiz:** You are capturing on a stream from cudaStreamCreate. During capture you call cudaMemcpy (no stream) to upload a small constant. What happens?
A. The copy is recorded as a memcpy node in the graph
B. The copy executes immediately and is simply left out of the graph
C. The capture graph is invalidated, and cudaStreamEndCapture returns an error and a NULL graph
D. Capture succeeds but the graph can only be launched on the legacy stream

*Answer:* C. The capture graph is invalidated, and cudaStreamEndCapture returns an error and a NULL graph. cudaMemcpy enqueues to the legacy stream and synchronizes on it. While a non-blocking-flagless stream is being captured, any use of the legacy stream is invalid, and synchronous APIs are therefore invalid too. An invalid operation during capture invalidates the capture graph, and cudaStreamEndCapture returns an error and a NULL graph.

**Quiz:** Measured per-kernel times are 9.6 us with a synchronize after every launch, 3.8 us with overlapped launches and 3.4 us from a graph. What should you do first?
A. Capture a graph, since it gives the lowest number
B. Remove the per-launch synchronization, which is worth 2.53x, before considering the extra 1.12x from a graph
C. Fuse the kernels, since 2.9 us kernels are too small to launch individually
D. Increase the block count so each kernel runs longer and overhead matters less

*Answer:* B. Remove the per-launch synchronization, which is worth 2.53x, before considering the extra 1.12x from a graph. 9.6 to 3.8 us is 2.53x for free, by simply not blocking the host inside the step; the graph then adds 3.8/3.4 = 1.1176x. Fusion and bigger kernels are real options but they change the computation, while removing a needless synchronize changes nothing but the schedule. Cheapest structural fix first.

**Quiz:** A server captured decode graphs for batch sizes 1, 2, 4, 8, 16, 32, 64 and 128. A step has 65 running requests. What happens?
A. It replays the 128 graph with 63 padded rows, so 49.2 percent of the rows computed are waste
B. It replays the 64 graph and one request waits for the next step
C. It runs eagerly, because 65 is not a captured size
D. It updates the 64 graph in place with cudaGraphExecUpdate to hold 65 rows

*Answer:* A. It replays the 128 graph with 63 padded rows, so 49.2 percent of the rows computed are waste. A batch is padded to the smallest captured size that holds it, so 65 uses 128 and 63 of 128 rows are padding. Only batches above the largest size run eagerly. cudaGraphExecUpdate needs a topologically identical graph and does not resize anything by itself. A denser list (every 8) would pad 65 to 72.

## Lesson 7: In an inference server: double buffering and reading the gaps

Everything so far applies directly to serving. The host work in an inference server is real and often large:

- **Text:** tokenization, template rendering, building the batch's position and attention metadata.
- **Vision:** JPEG or video decode, resize, normalize, letterboxing (scaling the image to fit the model's input size and padding the leftover border).
- **Audio:** resampling and feature extraction.
- **Always:** copying the request's tensors into the pinned staging buffer, and detokenizing or post-processing the response.

In a naive server all of that sits between GPU steps, exactly like lesson 1. The fix is the same pipeline, now with the host as stage one. Split the requests into **micro-batches**, small groups the GPU runs as one step: while the GPU runs micro-batch $i$, the host prepares micro-batch $i+1$.

Take tokenize 5.00 ms and a GPU step 6.00 ms, four micro-batches. Serial: 4 x 11.00 = **44.00 ms**. Overlapped: 11.00 + 3 x 6.00 = **29.00 ms**, a **1.5172x** speedup. In the steady state the period drops from 11.00 ms to 6.00 ms, so sustained throughput goes from 90.91 to 166.67 micro-batches per second, **1.8333x**.

Making that work needs **double buffering**. The host cannot write into the same pinned staging buffer that a copy engine is currently reading, so you keep two (or a small ring) and alternate. The copy engine moves buffer A to the device while the host fills buffer B.

This is also where events earn their place. The host needs to know that buffer A is free again, which means the work that read it has finished. Record an event after that work and have the host wait on *that event*, not on the whole stream, and not with `cudaDeviceSynchronize`, which "waits until all preceding commands in all streams of all host threads have completed".

**Animation: Double buffering: who owns which pinned buffer**
1. Time slot 0. The host tokenizes micro-batch 0 into pinned buffer A. The GPU has nothing yet, so this slot is unavoidable pipeline fill.
2. Slot 1. Buffer A is handed to the copy engine and its kernel, and in the same slot the host fills buffer B. Two different buffers, so no one waits.
3. Slot 2. The GPU moves to B. A is released by an event, so the host may reuse it for micro-batch 2. Ownership alternates and neither side ever stalls.
4. Slot 3. Steady state. Read down any column: the host and the GPU are always on different letters. That invariant is what two buffers buy you.
5. Slot 4 drains the pipe: the host is done and the GPU consumes the last buffer. With one buffer instead of two, every column would have had to be blank on one row, which is the serial schedule.

```
// Two pinned staging buffers, one compute stream, one copy stream.
for (int i = 0; i < nChunks; ++i) {
    int b = i & 1;

    // chunk i-2 was the last user of buffer b; wait only for that event
    if (i >= 2) cudaEventSynchronize(done[b]);

    tokenize(h_stage[b], i);                 // host work, overlaps the GPU

    cudaMemcpyAsync(d_in[b], h_stage[b], bytes,
                    cudaMemcpyHostToDevice, copy);
    cudaEventRecord(ready[b], copy);

    cudaStreamWaitEvent(compute, ready[b], 0);
    step<<<grid, block, 0, compute>>>(d_in[b], d_out[b]);
    cudaEventRecord(done[b], compute);       // buffer b free after this
}
cudaStreamSynchronize(compute);
```
*h_stage[0] and h_stage[1] come from cudaMallocHost. The only host wait is cudaEventSynchronize on the event that releases the buffer being reused.*

**Animation: Host tokenization overlapped with GPU steps**
1. Serial: tokenize 5 ms, step 6 ms, repeat. Four micro-batches take 44.00 ms and the GPU is idle 20 of them.
2. Double buffered: the host runs 0 to 20 ms without pause, the GPU from 5 to 29 ms without a gap. 29.00 ms, a 1.5172x speedup; the steady-state period is 6.00 ms instead of 11.00 ms.
3. Bigger images push host work to 9 ms, above the 6 ms step. Overlap still helps (42.00 ms against 60.00 ms) but the GPU now shows a 3 ms gap every period, 33.3 percent idle, and more streams cannot close it.
4. The fix for a host-bound pipeline is host parallelism: two decode workers halve the host stage to an effective 4.5 ms, back under 6 ms. The GPU runs gap-free from 9 to 33 ms and the period is 6 ms again.

**Reading the profile.** Capture a timeline with Nsight Systems, NVIDIA's profiler that draws CPU threads, CUDA calls, copies and kernels on one time axis, or the PyTorch profiler with CUDA activities. Then look at the gaps in the kernel row. Each gap has a signature:

- **Gap matches a busy CPU span, repeating every step.** Host-bound: your tokenizer or decoder is the slowest stage. Add workers or loader processes, or move the work onto the device.
- **Gap matches a memcpy row that never overlaps anything.** Either the buffer is pageable, so the copy reverted to synchronous, or everything is in one stream.
- **Gap right after each launch, with the CPU blocked in a CUDA call.** A synchronize inside the step: a `cudaMemcpy`, a `.item()`, a `.cpu()`, a print, an assertion, or a stray default-stream operation acting as a barrier.
- **Kernel row dense with tiny kernels and the CPU pegged issuing them.** Launch-bound: the CUDA Graphs case from the last lesson.
- **Gap at the start of every step only.** Pipeline fill. Expected, and it shrinks relative to the step as you add chunks.

Time GPU work with CUDA events rather than host clocks. PyTorch's CUDA notes are blunt about why: "A consequence of the asynchronous computation is that time measurements without synchronizations are not accurate", and you should "either call `torch.cuda.synchronize()` before measuring" or use `torch.cuda.Event`. A host stopwatch around an asynchronous launch measures how long the issue took, which is usually a few microseconds and tells you nothing.

Gaps are much easier to attribute when the timeline also says what your code was doing. **NVTX**, the NVIDIA Tools Extension, is a small annotation API: you mark ranges such as "preprocess" or "forward" in your own code. Its documentation says that by default NVTX calls do nothing; when the program runs under a tool such as Nsight Systems, the calls are redirected to the tool, which draws each range on the thread's timeline. In C++ use `nvtx3::scoped_range`, which pushes a range and pops it when the scope ends; in PyTorch, `torch.cuda.nvtx.range` is the same thing as a context manager.

Without a GPU you can still label phases with `torch.profiler.record_function` and read them in the PyTorch profiler, which records CPU activity and, on a GPU, CUDA activity too. The *GPU profiling* course (not a prerequisite) covers the full Nsight workflow, from the timeline down to per-kernel counters.

```
// C++: one NVTX range per phase (header-only NVTX v3)
#include <nvtx3/nvtx3.hpp>
void serve_step(int i) {
    { nvtx3::scoped_range r{"preprocess"}; tokenize(h_stage[i & 1], i); }
    { nvtx3::scoped_range r{"launch"};     enqueue_copy_and_step(i); }
}

# Python: the same ranges from PyTorch
with torch.cuda.nvtx.range("preprocess"):
    batch = tokenize(requests)
with torch.cuda.nvtx.range("forward"):
    logits = model(batch.to("cuda", non_blocking=True))

# Needs an NVIDIA GPU: record CUDA, NVTX and OS runtime calls
nsys profile --trace=cuda,nvtx,osrt -o step python serve.py
```
*Three snippets in three languages: C++, Python and a shell command. Each NVTX range appears as a labeled bar on its CPU thread in Nsight Systems, above the CUDA API calls made inside it.*

```
# Label the phases of a step and let the profiler time them (CPU only here).
import time, torch
from torch.profiler import profile, record_function, ProfilerActivity
torch.set_num_threads(2)
w = torch.randn(1024, 1024); x0 = torch.randn(256, 1024)

def step(i):
    with record_function("tokenize"):
        time.sleep(0.003)                 # stand-in for host preprocessing
    with record_function("forward"):
        x = x0
        for _ in range(4):
            x = torch.relu(x @ w)
    with record_function("detokenize"):
        time.sleep(0.001)
    return x

for i in range(3): step(i)                # warm up outside the trace
with profile(activities=[ProfilerActivity.CPU]) as prof:   # add CUDA on a GPU
    for i in range(10): step(i)
print(prof.key_averages().table(sort_by="cpu_time_total", row_limit=6))
# prof.export_chrome_trace("step.json")   # open in Perfetto to see the timeline
```
*Runs on CPU in a few seconds. On a GPU machine, add ProfilerActivity.CUDA and the same labels appear above the kernels they launched.*

Real output (PyTorch 2.15, two CPU threads), trimmed to four columns and the four rows discussed:

```
Name          Self CPU %   CPU total   CPU time avg   # of Calls
tokenize        59.65%     43.297ms       4.330ms          10
detokenize      20.98%     15.229ms       1.523ms          10
forward          0.33%     14.057ms       1.406ms          10
aten::mm        17.65%     12.817ms     320.416us          40
```

Read it the way you would read a GPU gap. The labeled host phases, tokenize and detokenize, take 80.6 percent of the step, and the model only 19.4 percent: a host-bound loop. Also note that a requested 3 ms sleep averaged 4.33 ms. Host timings are noisy, which is one more reason to time device work with events.

**Animation: An annotated trace with three gaps (synthetic)**
1. Synthetic trace of one 28 ms step, drawn the way Nsight Systems shows it. The GPU computes for only 10 ms, 35.7 percent of the step. Three gaps, three different causes.
2. Gap 1, 0 to 6 ms (and again 23 to 28): the GPU is idle while the CPU is inside the preprocess range doing real work. Host-bound. Fix: overlap preprocessing with the previous step, or add workers.
3. Gap 2, 6 to 10 ms: the copy overlaps nothing, and the CPU stays inside cudaMemcpyAsync for the whole 4 ms. An async call that blocks for the full copy means a pageable buffer (lesson 2). Fix: pinned staging buffers.
4. Gap 3, 15 to 18 ms: an .item() made the CPU wait until the queue drained, so nothing was queued behind the first kernels. The GPU idles while the CPU launches the rest. Fix: keep the value on the GPU or read it after the step.
5. After the three fixes, in steady state: the next step's 6 ms preprocess and this step's 5 ms detokenize share the CPU, the pinned copy hides under the kernels, and no sync breaks the queue. The period falls to 11 ms, still set by the host.

> **key:** The course so far as a checklist. Find the slowest stage (host, H2D, SM, D2H): that is your ceiling. Page-lock the host buffers once and reuse them, so copies are genuinely asynchronous. Give independent work separate streams and keep the legacy default stream out of the pipeline. Express cross-stream order with events, not device-wide synchronization. Double buffer so host and engines never contend. Then, if still launch-bound on many small kernels, capture a graph.

**Quiz:** A profile shows the GPU idle for 3 ms before every step, with the CPU busy in the image decoder during exactly those 3 ms, and copies already overlapping fine. What helps?
A. Pin the host buffers; the copies must still be reverting to synchronous
B. Capture a CUDA graph to cut launch overhead
C. Add decode workers or move the decode onto the GPU, since the host is now the slowest stage
D. Add more CUDA streams so more copies can be in flight

*Answer:* C. Add decode workers or move the decode onto the GPU, since the host is now the slowest stage. The gap lines up with CPU work and the copies are already overlapping, so the pipeline is host-bound and its period is set by the host stage. More streams, graphs and pinning all act on stages that are not the bottleneck. Halving the host stage with a second worker restored a gap-free GPU in the timeline above.

**Quiz:** Why does double buffering need two pinned buffers rather than one, if the copy is asynchronous anyway?
A. Because the host would otherwise overwrite bytes the copy engine is still reading, so it must wait for the copy to finish before preparing the next chunk
B. A single pinned buffer cannot be larger than one page-locked allocation
C. Because each CUDA stream requires its own pinned allocation
D. Because cudaMemcpyAsync needs a separate destination buffer per call

*Answer:* A. Because the host would otherwise overwrite bytes the copy engine is still reading, so it must wait for the copy to finish before preparing the next chunk. Asynchrony means the host returns early, not that the buffer is free. With one buffer the host must wait until the engine has finished reading it, which rebuilds the serial schedule. A second buffer lets the host fill B while the engine drains A; an event records when A is released.

**Quiz:** You add `print(logits.argmax().item())` inside the step loop of an otherwise well overlapped pipeline. What does the profile look like?
A. Unchanged; printing is host-only work and overlaps with the GPU
B. Slightly slower, by the cost of one small device to host copy per step
C. The CPU blocks every step waiting for the GPU, the pipeline drains, and per-step gaps appear; it would also make the region uncapturable as a graph
D. The kernels get slower because the host competes for PCIe bandwidth

*Answer:* C. The CPU blocks every step waiting for the GPU, the pipeline drains, and per-step gaps appear; it would also make the region uncapturable as a graph. `.item()` synchronizes the CPU with the GPU, so the host stops issuing ahead and the pipeline empties every step. PyTorch's notes list CPU-GPU synchronizing ops such as `.item()` as prohibited during graph capture for the same reason. This is the classic accidental barrier, alongside a stray default-stream copy.

**Quiz:** In Nsight Systems, the CPU thread sits inside cudaMemcpyAsync for the full 4 ms that the H2D row shows a copy, and the kernel row is empty during those 4 ms. What does this signature point to?
A. Launch overhead: too many small kernels
B. A CUDA graph that was invalidated during capture
C. Two streams competing for one copy engine
D. A pageable host buffer: the copy fell back to synchronous behavior, so the CPU could not move on

*Answer:* D. A pageable host buffer: the copy fell back to synchronous behavior, so the CPU could not move on. A truly asynchronous copy returns at once, and the CPU thread moves on while the copy engine works. Blocking for the whole transfer is the pageable fallback from lesson 2. Launch-bound traces show many tiny kernels with the CPU busy issuing them, and a contended copy engine still leaves the CPU free.

## Lesson 8: Host memory as a tier: unified memory, zero-copy and offloading

Suppose a model's weights need 12.8 GB and the GPU has room for only a few GB beside its KV cache. The bytes have to live in host memory, and every forward pass has to get them from there. So far the course moved data one way: an explicit `cudaMemcpyAsync` from a pinned staging buffer. There are three other ways to let the GPU use host memory, and each is a different answer to one question: who moves the bytes, and when?

**Unified memory.** `cudaMallocManaged` returns one pointer that is valid on both the CPU and the GPU; the Programming Guide calls this managed memory. On software-coherent systems, which keep separate CPU and GPU page tables (the usual PCIe machine), a page lives with one processor at a time. When the other processor touches it, a **page fault** unmaps it from its owner, maps it for the requester and migrates it, which the guide warns "can be an expensive operation, and the amount of work is proportional to the page size". Streaming a large tensor this way repeats fault, stall and small migration over and over, instead of one large DMA.

The fix is `cudaMemPrefetchAsync`, which is stream-ordered: the migration "does not begin until all prior operations in the stream have completed, and completes before any subsequent operation in the stream". A prefetch on a copy stream is just another stage in the pipelines of lesson 5.

**Mapped pinned memory**, which older documents call zero-copy. Page-locked memory allocated with `cudaHostAlloc(..., cudaHostAllocMapped)` (the guide says `cudaMallocHost` memory is mapped automatically) can be read directly by a kernel, and every access crosses the PCIe or NVLink link. The best practices guide's rule: because the data is not cached on the GPU, mapped pinned memory "should be read or written only once", with coalesced accesses. Used that way it is convenient, since the kernel's own loads overlap its execution with no streams to manage, and on integrated GPUs, where CPU and GPU share physical memory, it is always a gain. For data a kernel reads repeatedly it is a trap: each reuse pays the link's latency and bandwidth again.

**Explicit offload with prefetch.** Keep the data in pinned host memory and copy each piece to the GPU on a copy stream just before it is needed, while the previous piece computes. This is the setting of FlexGen (Sheng et al., 2023), which serves large models on a single GPU by spreading weights and the KV cache over GPU, CPU and disk, choosing placement by solving a linear program. Serving engines offload KV cache the same way; the *KV cache offloading* course (not a prerequisite) covers those tiers, layer-wise loading included. Whether offload is fast is lesson 5's question: does the copy hide behind the compute?

**Animation: Three ways a kernel can reach host memory**
1. Managed memory: the kernel touches a page that lives on the host, faults, and waits while the page migrates. Simple to program, slow for streaming access.
2. Managed memory with cudaMemPrefetchAsync on a stream: the same pages move in bulk ahead of use, ordered with the kernels like any copy.
3. Explicit offload: a DMA engine copies the next piece from pinned memory while the SMs work on the current one. This is the pipeline of lesson 5.
4. Zero-copy: the kernel loads straight from host memory over the link, nothing cached on the GPU. Good for data read once, bad for data reused.
5. All three side by side. Explicit copies, and managed memory with a prefetch (scene 2), move bytes ahead of use on a stream you control; faults and zero-copy pay the link inside the kernel. Serving engines build on explicit copies.

Now the offload decision with numbers. A stated toy model, not a measurement: 32 layers with 0.40 GB of fp16 weights each (12.8 GB in all), kept in pinned host memory, and a link that moves 25 GB/s. Copying one layer takes 0.40 / 25 s = **16.0 ms**. Each layer has 0.2 billion weights, so one token costs 2 FLOPs per weight, 0.4 GFLOP; at an assumed effective 100 TFLOP/s that is 0.004 ms per token, plus a fixed 0.05 ms per layer: $t_c(b) = 0.05 + 0.004\,b$ ms for a batch of $b$ tokens.

Keep two layer buffers on the GPU and prefetch layer $i+1$ while layer $i$ computes. That is lesson 5's pipeline with two stages, copy and compute, so its makespan formula applies directly.

$$
T_{\text{pass}} = t_{\text{copy}} + (L-1)\max\big(t_{\text{copy}},\,t_c(b)\big) + t_c(b), \qquad b^{*} = \frac{16.0 - 0.05}{0.004} = 3987.5\ \text{tokens}
$$
*Below b* the copy is the slowest stage and every layer waits for its weights; above it, compute is slowest and the copies hide. A script that also models the two-buffer limit gives the same totals.*

**Animation: First four layers: prefetch stream and compute stream (toy)**
1. Batch of 256 tokens: each layer computes for 1.074 ms, then waits almost 15 ms for the next layer's weights. The whole pass takes 513.07 ms against 34.37 ms with weights resident; the SMs are busy 6.7 percent of the time.
2. Batch of 4096 tokens: compute takes 16.434 ms per layer, longer than the 16.0 ms copy, so each copy finishes just before it is needed (the second buffer frees in time). The pass takes 541.89 ms against 525.89 ms resident, only 3.0 percent slower.

**Animation: Time per layer with weights offloaded or resident**
1. At 25 GB/s every layer costs at least 16 ms however small the batch, so the curves meet only at about 3,988 tokens. Below that the GPU waits on the link.
2. Double the link to 50 GB/s: the floor halves to 8 ms and the crossover falls to 1,987.5 tokens. A batch of 256 now takes 257.07 ms per pass, 1.996x faster, but it is still copy-bound.
3. At the 12 GB/s Gen3 figure from lesson 1, the crossover moves out to about 8,321 tokens. Offloading weights is a throughput technique for very large batches, not a latency technique.

Per token, the batch of 256 costs 2.004 ms of pass time and the batch of 4096 only 0.132 ms. That is why weight offloading lives in throughput-oriented systems: FlexGen's headline result is OPT-175B (Meta's open 175-billion-parameter model) on a single 16 GB GPU at 1 token/s, using an effective batch size of 144, and it also compresses weights and the KV cache to 4 bits to cut the bytes on the link.

Tightly coupled systems change the numbers, not the rule. On hardware-coherent systems such as Grace Hopper (NVIDIA's module pairing a Grace CPU with a Hopper GPU over the NVLink-C2C link), the guide describes one logical page table for CPU and GPU and coherence at cache-line rather than page granularity, so far fewer faults. The link is faster too. But a stream of bytes the kernel needs must still arrive no slower than the kernel consumes it.

> **key:** Pick by access pattern. Read once and small: mapped pinned memory. Reused: get it into GPU memory first, by explicit copy or managed memory plus `cudaMemPrefetchAsync`. Too big to keep resident: prefetch layer by layer on a copy stream, and check with the pipeline formula whether the link or the SMs set the pace.

**Quiz:** A kernel reads a 4 KB block of parameters exactly once per launch, with coalesced loads, and the CPU rewrites the block between launches. Which home fits best?
A. Mapped pinned host memory: each byte crosses the link once, inside the kernel, with no separate copy to schedule
B. Managed memory with no hints, so pages migrate on demand every launch
C. Pageable malloc memory passed to cudaMemcpyAsync on a side stream
D. Copy it once at startup and never again

*Answer:* A. Mapped pinned host memory: each byte crosses the link once, inside the kernel, with no separate copy to schedule. The best practices guide's condition for zero-copy is data read or written only once with coalesced accesses, which this is. Managed memory would fault and migrate pages back and forth every launch. A pageable source makes cudaMemcpyAsync synchronous. Copying once is wrong because the CPU changes the data every launch.

**Quiz:** A 2 GB embedding table fits in GPU memory and every step reads thousands of rows from it. Someone proposes mapped pinned memory to save the startup copy. What happens?
A. It gets faster, because no copy engine is involved
B. Nothing changes; mapped memory is cached on the GPU after the first access
C. It runs at the same speed as long as the host buffer is pinned
D. Every step pays link latency and bandwidth for every row read, again and again; copy it to GPU memory once instead

*Answer:* D. Every step pays link latency and bandwidth for every row read, again and again; copy it to GPU memory once instead. Mapped pinned memory is not cached on the GPU, so reused data crosses the link on every access, at higher latency and lower bandwidth than GPU memory. The guide says mapped memory should not be considered a performant alternative for the majority of a kernel's memory needs. One copy at startup is paid once and every later read is local.

**Quiz:** Prototype code uses cudaMallocManaged for a 10 GB input that each kernel streams through once. The profile shows many small GPU page faults and slow kernels. What is the first fix?
A. Switch the input to pageable malloc memory
B. Issue cudaMemPrefetchAsync for the next chunk on a stream before the kernel that needs it, so pages move in bulk ahead of use
C. Raise the kernel's block count so faults overlap better
D. Use a higher stream priority for the kernel

*Answer:* B. Issue cudaMemPrefetchAsync for the next chunk on a stream before the kernel that needs it, so pages move in bulk ahead of use. On-demand faulting migrates pages one fault at a time while warps stall. A stream-ordered prefetch moves the data ahead of use and fits into the copy and compute pipeline of lesson 5, with the guide noting it completes before any later operation in that stream. Priorities and block counts do not remove the faults.

## Lesson 9: The LLM engine loop: hiding CPU scheduling behind the GPU

Everything in this course meets in one loop. An LLM server (the *LLM inference systems and KV-cache* course, not a prerequisite, goes deeper) runs **steps**. In each one the CPU **schedules**, choosing which requests run and how many tokens each gets; it **prepares inputs**, the token ids, positions and block tables (which KV cache blocks each request owns) the kernels read; the GPU runs one forward pass and samples a token per request; and the CPU **processes outputs**: it appends each token, checks stop conditions, detokenizes and streams.

Tiny example: if the GPU part of a step takes 8 ms and the CPU parts 7 ms, and they run in order, the GPU is idle 7 of every 15 ms, 47 percent of the time.

vLLM's v0.6.0 post measured this for Llama 3 8B on one H100. The HTTP API server took 33 percent of the total execution time. Scheduling, which there includes gathering the last step's results, choosing the next step's requests and preparing their inputs, took 29 percent. Only 38 percent was GPU execution. The team named two causes: high CPU overhead, from keeping most of vLLM in Python with native lists and dicts, and a lack of asynchrony, with the scheduler and output processor blocking the GPU. The V1 announcement explains why it got worse as hardware improved: for a small model like Llama 8B on an H100, the GPU time per step can be as low as about 5 ms.

**Animation: Where the time went: Llama 3 8B on one H100 (before vLLM v0.6.0)**
1. vLLM's profile before v0.6.0. The two CPU components together took 62 percent of the time.
2. In this course's terms the host is the slowest stage of the pipeline: everything but the 38 percent is time the GPU could have spent computing.

The fixes map onto this course one by one:

- **Separate processes.** v0.6.0 moved the API server, which handles request validation, tokenization and JSON formatting, into its own process, connected to the engine by ZMQ, a lightweight messaging library. In one process they competed for the Python GIL, the global interpreter lock that lets only one thread run Python at a time. This is host parallelism from lesson 7.
- **Multi-step scheduling.** Schedule and prepare inputs once, then run $n$ steps: 28 percent more throughput for Llama 70B on 4 H100s, at the price of tokens arriving in bursts and a higher time to first token at low load, since a new request waits for the current $n$ steps.
- **Asynchronous output processing.** Process step $k$'s outputs while step $k+1$ runs: 8.7 percent lower time per output token for 70B on 4 H100s.

Both were features of vLLM's original (V0) engine. Multi-step scheduling has since been removed from vLLM, and the V1 engine gets the same overlap from async scheduling, below.

Then the step that removes the gap entirely: **overlapped scheduling**, building step $k+1$ while step $k$ is still on the GPU. SGLang v0.4 calls it a zero-overhead batch scheduler and reported a profile with no GPU idle time across five consecutive decode batches; vLLM calls it async scheduling.

To compare the designs, a stated per-step model: scheduling $S$ = 3 ms, input preparation $P$ = 2 ms, output processing $O$ = 2 ms, GPU forward pass $G$ = 8 ms. The simulator below plays 1,000 steps of each loop. It is a toy: real costs vary with batch size, and the loops are simplified from the engines' code.

```
# Toy engine loop. Per step the CPU schedules (S), prepares inputs (P)
# and processes outputs (O); the GPU runs the forward pass (G). In ms.
def serial(S, P, O, G, n):
    t = 0.0
    for _ in range(n):
        t += S + P + G + O            # each stage waits for the last
    return t, n * G

def async_output(S, P, O, G, n):
    cpu = gpu = 0.0
    for _ in range(n):
        cpu = max(cpu, gpu) + S + P   # scheduling waits for the tokens
        gpu = cpu + G                 # launch step k
        cpu += O                      # outputs of step k-1 meanwhile
    return max(cpu, gpu + O), n * G

def overlapped(S, P, O, G, n):
    cpu = gpu = prev = 0.0
    for _ in range(n):
        cpu += S + P                  # plan step k without its tokens
        start = max(gpu, cpu)         # queued behind step k-1
        prev, gpu = gpu, start + G
        cpu = max(cpu, prev) + O      # outputs of step k-1, one late
    return max(cpu, gpu + O), n * G

n = 1000
for S, P, O, G in [(3, 2, 2, 8), (4, 3, 2, 8)]:
    print(f"S={S} P={P} O={O} G={G}")
    for f in (serial, async_output, overlapped):
        t, busy = f(S, P, O, G, n)
        print(f"  {f.__name__:12s} {t/n:6.2f} ms/step "
              f"{1000*n/t:6.1f} steps/s  GPU busy {100*busy/t:5.1f}%")
L = 179   # mean output tokens per request (ShareGPT, vLLM v0.6 post)
print(f"one-step-late waste: 1 slot in {L+1} = {100/(L+1):.2f}%")
```
*Runs with plain Python in well under a second. The second parameter set makes the CPU work (9 ms) larger than the GPU step (8 ms).*

Real output:

```
S=3 P=2 O=2 G=8
  serial        15.00 ms/step   66.7 steps/s  GPU busy  53.3%
  async_output  13.00 ms/step   76.9 steps/s  GPU busy  61.5%
  overlapped     8.01 ms/step  124.9 steps/s  GPU busy  99.9%
S=4 P=3 O=2 G=8
  serial        17.00 ms/step   58.8 steps/s  GPU busy  47.1%
  async_output  15.00 ms/step   66.7 steps/s  GPU busy  53.3%
  overlapped     9.01 ms/step  111.0 steps/s  GPU busy  88.8%
one-step-late waste: 1 slot in 180 = 0.56%
```

The pattern is lesson 5's formula in disguise. Serial pays $S+P+G+O$. Async output hides only $O$, giving $S+P+G$. Overlapped pays $\max(G,\,S+P+O)$: 8 ms when the CPU's 7 ms fits under the GPU, 9 ms once the CPU needs 9, when the GPU idles 11 percent again and only less CPU work helps.

**Animation: Three decode steps under three loop designs (toy model)**
1. Serial: schedule and prepare (5 ms), forward (8 ms), process outputs (2 ms), repeat. 15 ms per step; three steps take 45 ms and the GPU is idle 7 ms of every 15.
2. Async output: step k's outputs are processed while step k+1 runs. Planning still waits for the previous step to finish, so the period is 5 + 8 = 13 ms.
3. Overlapped: plan k+1 runs while step k is on the GPU, and step k's outputs are processed one step late. The GPU runs steps back to back at 8 ms; the CPU's 7 ms fits underneath.

Why is overlapping a step harder than overlapping a copy? Chunk $i+1$'s copy never needed chunk $i$'s result. A decode step does: step $k+1$'s input tokens are step $k$'s sampled outputs. To plan $k+1$ early, the CPU must refer to tokens that do not exist yet.

SGLang builds step $k+1$ from request slot numbers only. Step $k$'s sampling writes each new token into a GPU buffer indexed by slot, and step $k+1$'s first kernel reads its inputs from that buffer. Both are on the same stream, so lesson 3's in-order rule guarantees the read sees the write without the CPU ever waiting (the *SGLang* course, not a prerequisite, traces this `FutureMap`). vLLM's scheduler config describes `async_scheduling_depth` as the step on the GPU plus depth minus 1 steps scheduled ahead of it; the default, 2, overlaps one step's host work (output processing, scheduling, input preparation) with the next step's GPU work.

The price is that the CPU sees every token one step late. Stop checks (end of sequence, stop strings), streaming, grammar updates and freeing finished requests happen for step $k$ while step $k+1$ already runs. A request that finishes at step $k$ still holds a slot in step $k+1$, and that token is thrown away; vLLM's async output processing accepted the same cost of one extra step per request. The ShareGPT set (conversations shared from ChatGPT) in vLLM's benchmarks averages 179 output tokens, so that is 1 slot in 180, 0.56 percent: cheap next to the toy serial loop's 47 percent GPU idle time.

CUDA graphs finish the job. Input preparation writes into persistent buffers (vLLM V1's persistent batch caches the input tensors and applies only each step's changes), and fixed addresses are what lesson 6's replay needs. Decode steps replay graphs captured per size, with padding: vLLM keys graphs by token count and by default (FULL_AND_PIECEWISE) replays a full graph for uniform decode batches, one token per request; SGLang captures decode graphs up to `--cuda-graph-max-bs-decode`.

> **key:** An engine step is a two-stage pipeline: CPU work and GPU work. Overlap turns the period from their sum into their maximum, CUDA graphs shrink the launch cost inside the GPU stage, and the CPU must never become the larger stage. The price of planning ahead is seeing each token one step late.

**Quiz:** Why is overlapping step k+1's scheduling with step k harder than overlapping a copy with a kernel, and what does it cost?
A. Step k+1's inputs are step k's sampled tokens, so the plan must refer to tokens not yet produced (filled in on the GPU); the cost is stop checks one step late, a wasted slot per finished request
B. Python cannot run a scheduler thread while the GPU driver is active, so a second process is needed; the cost is IPC latency
C. The GPU cannot queue two forward passes, so step k+1 needs a host synchronize before launch
D. Each in-flight step needs its own copy of the KV cache, doubling memory

*Answer:* A. Step k+1's inputs are step k's sampled tokens, so the plan must refer to tokens not yet produced (filled in on the GPU); the cost is stop checks one step late, a wasted slot per finished request. A copy for chunk i+1 never depends on chunk i, but a decode step's inputs are the previous step's outputs. Engines plan with placeholders (SGLang's slot-indexed buffer) that the GPU resolves in stream order. Because outputs are processed one step late, a request that finished at step k rides along in step k+1 and its extra token is discarded.

**Quiz:** A fully overlapped loop has 4 ms of scheduling, 3 ms of input preparation and 2 ms of output processing per step, and an 8 ms GPU step. What is the step period, and what helps?
A. 8 ms; overlap hides all CPU work
B. 17 ms; overlap cannot help once the CPU is slow
C. 9 ms with the GPU busy about 89 percent; only less CPU work per step helps, for example a persistent batch or moving work to other processes
D. 4.5 ms, because scheduling and preparation run in parallel

*Answer:* C. 9 ms with the GPU busy about 89 percent; only less CPU work per step helps, for example a persistent batch or moving work to other processes. Overlap gives max(G, S + P + O) = max(8, 9) = 9 ms, and the simulator prints 9.01 ms per step with the GPU busy 88.8 percent. The CPU is now the slowest stage, so a faster GPU or graphs would not help. Cutting CPU work, as vLLM V1 did with its persistent batch and fewer Python objects, does.

**Quiz:** On a lightly loaded vLLM v0.6 server you raise --num-scheduler-steps from 1 to 10. What should you expect?
A. Lower time to first token, because scheduling happens less often
B. Possibly better throughput, but new requests wait for the current 10 steps, so time to first token rises at low load and tokens arrive in bursts
C. No change, since multi-step only matters for prefill
D. The GPU idles more, because it must wait for ten schedules

*Answer:* B. Possibly better throughput, but new requests wait for the current 10 steps, so time to first token rises at low load and tokens arrive in bursts. Multi-step scheduling spreads one scheduling pass over n steps, which reduces CPU overhead per step. vLLM's post lists the trade-offs: bumpy inter-token latency, since output tokens for several steps are returned together, and higher time to first token (TTFT) at low request rates, since a new request can start only after the current multi-step run finishes.

**Quiz:** vLLM V1 keeps its input tensors in a persistent batch and applies only each step's changes, instead of building fresh tensors every step. Which rule from lesson 6 makes this fit decode graphs?
A. Graphs can only read pinned host memory, so inputs must stay in pinned host buffers
B. Every replay reads and writes the same addresses, so inputs must land in the same buffers
C. Graphs are instantiated per batch size, so fresh tensors would force a new capture every step
D. Synchronizing calls are invalid during capture, so the tensors must be built on the GPU

*Answer:* B. Every replay reads and writes the same addresses, so inputs must land in the same buffers. PyTorch's notes say every replay reads from and writes to the same (virtual) memory addresses. A replayed graph reads whatever sits in the buffers it captured, so each step's tokens and positions must be written into those persistent tensors; fresh tensors would sit at addresses the graph never reads. Changing batch sizes are handled by bucketing, not by the persistent batch.

## Sources

- [CUDA Programming Guide: Asynchronous Execution (streams, events, default stream)](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/asynchronous-execution.html)
- [CUDA Programming Guide: Unified and System Memory (page-locked host memory)](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/understanding-memory.html)
- [CUDA Programming Guide: CUDA Graphs (capture, prohibited operations, update)](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html)
- [CUDA C++ Best Practices Guide (pinned memory, staged concurrent copy and execute)](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html)
- [NVIDIA: Getting Started with CUDA Graphs (measured launch overheads)](https://developer.nvidia.com/blog/cuda-graphs/)
- [NVIDIA: How to Optimize Data Transfers in CUDA C/C++ (pageable vs pinned bandwidth)](https://developer.nvidia.com/blog/how-optimize-data-transfers-cuda-cc/)
- [PyTorch: CUDA semantics (async execution, streams, pinning, CUDA graphs)](https://docs.pytorch.org/docs/stable/notes/cuda.html)
- [PyTorch: good usage of non_blocking and pin_memory (measured timings)](https://docs.pytorch.org/tutorials/intermediate/pinmem_nonblock.html)
- [PyTorch: torch.utils.data (DataLoader pin_memory)](https://docs.pytorch.org/docs/stable/data.html)
- [CUDA Runtime API reference (cudaMemcpyAsync, cudaMallocHost, cudaStreamWaitEvent)](https://docs.nvidia.com/cuda/cuda-runtime-api/index.html)
- [NVIDIA Nsight Systems User Guide (reading the CUDA timeline)](https://docs.nvidia.com/nsight-systems/UserGuide/index.html)
- [CUDA Programming Guide: Programming Model (thread blocks, SMs, scheduling)](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)
- [CUDA Programming Guide: Unified Memory (page faults, prefetching, coherence)](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/unified-memory.html)
- [CUDA Runtime API: API synchronization behavior (pageable staging)](https://docs.nvidia.com/cuda/cuda-runtime-api/api-sync-behavior.html)
- [NCCL User Guide: CUDA stream semantics](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/streams.html)
- [NVTX documentation (NVIDIA Tools Extension)](https://nvidia.github.io/NVTX/)
- [PyTorch: torch.profiler](https://docs.pytorch.org/docs/stable/profiler.html)
- [vLLM v0.6.0: 2.7x Throughput Improvement and 5x Latency Reduction (CPU overhead profile)](https://blog.vllm.ai/2024/09/05/perf-update.html)
- [vLLM V1: A Major Upgrade to vLLM's Core Architecture](https://blog.vllm.ai/2025/01/27/v1-alpha-release.html)
- [vLLM docs: SchedulerConfig (async scheduling)](https://docs.vllm.ai/en/latest/api/vllm/config/scheduler.html)
- [vLLM docs: CUDA Graphs design](https://docs.vllm.ai/en/latest/design/cuda_graphs.html)
- [SGLang v0.4: Zero-Overhead Batch Scheduler](https://lmsys.org/blog/2024-12-04-sglang-v0-4/)
- [Sheng et al., FlexGen: High-Throughput Generative Inference of Large Language Models with a Single GPU](https://arxiv.org/abs/2303.06865)
- [Zhu et al., NanoFlow: Towards Optimal Large Language Model Serving Throughput](https://arxiv.org/abs/2408.12757)
