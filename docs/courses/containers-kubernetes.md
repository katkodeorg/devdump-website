# Containers and Kubernetes: namespaces, cgroups and scheduling

A container is a process with namespaced views and cgroup limits. Build one by hand, then follow Kubernetes from the API server and scheduler to networking, eviction, shutdown, storage and autoscaling.

Storage, I/O and distributed · Core · 15 lessons · about 215 minutes · https://devdump.katkode.com/courses/containers-kubernetes

## What you will learn

- Explain why a container is an ordinary process with namespaced views and cgroup limits, not a virtual machine
- Compute the CPU a cgroup gets from cpu.max and predict the throttling stall per period
- Explain why layer order decides build cache hits and why a deleted file still ships in the image
- Build a container by hand with unshare, pivot_root and cgroup files, and map each step to the OCI runtime spec
- Trace a packet through veth, bridge, NAT and kube-proxy DNAT, and explain why open connections stick to one pod
- Predict placement from requests, taints, affinity, topology spread, scoring and preemption, and read reconcile loops
- Tell a cgroup OOM kill from a node-pressure eviction, and explain how a CPU request becomes cpu.weight
- Set probes, graceful shutdown and disruption budgets that survive rollouts and drains, and read HPA and GPU decisions

## Lesson 1: A container is a process with a narrowed view

You run one command and a web server appears, apparently sealed off from everything else on the machine. It is tempting to picture a small virtual machine: its own kernel, its own CPUs, its own memory. That picture is wrong, and most production surprises in this course come from it being wrong.

A virtual machine runs a second operating system kernel on virtualized hardware. A container does not. A container is an ordinary Linux process, or a small tree of them, started by the same kernel that runs everything else on the node, meaning the machine, physical or virtual, that hosts it. Two kernel features make it feel separate: **namespaces**, which narrow what the process can see, and **cgroups**, which cap how much it may use.

Start with the naive attempt. `chroot` changes a process's idea of `/`, so it cannot name files outside a subtree. That is one view out of many. The process still sees every other process in `ps`, still shares the host network stack and its port numbers, and still runs as the host's user IDs. Changing one view is not isolation.

Linux generalizes the idea. The number in parentheses after a name like namespaces(7) is its section in the Linux manual: section 2 holds system calls such as `clone(2)`, section 7 holds overviews. The namespaces(7) manual page puts it precisely: a namespace wraps a global system resource in an abstraction that makes it appear to the processes within the namespace that they have their own isolated instance of that resource. Changes are visible inside and invisible outside. The page then says plainly that one use of namespaces is to implement containers.

There are eight namespace types, each created by passing its own `CLONE_NEW...` flag to the system call that creates a process or detaches it:

- **pid**: process IDs, so the container has its own pid 1 and its own numbering.
- **mount**: the mount table, so it has its own root filesystem.
- **net**: network devices, stacks and ports, so two containers can both bind port 80.
- **user**: user and group IDs, so root inside can map to an unprivileged ID outside.
- **ipc**: inter-process communication objects, meaning System V shared memory, semaphores and message queues, plus POSIX message queues (POSIX, the Portable Operating System Interface, is the Unix compatibility standard).
- **uts**: hostname and NIS domain name (NIS is the old Network Information Service; uts comes from UNIX Time-sharing System, the origin of the name of struct utsname, the kernel struct that holds these strings).
- **cgroup**: the cgroup root directory the process sees.
- **time**: the boot and monotonic clocks.

`clone(2)` and `unshare(2)` create them, `setns(2)` joins an existing one. Creating most of them needs the `CAP_SYS_ADMIN` capability. Linux splits root's powers into separate **capabilities** that can be granted one at a time, and `CAP_SYS_ADMIN` is the broad one covering most administrative operations; user namespaces are the exception and have needed no privilege since Linux 3.8.

**Animation: Two containers, one kernel**
1. Two containers are two ordinary processes. Nothing here is a second operating system: there is no guest kernel and no virtual hardware.
2. Namespaces narrow each process's view. Each has its own pid numbering, its own mount table, its own network stack and its own user IDs, so each can think it owns the machine.
3. cgroups cap how much each may consume. The limits are files in a directory, and they are enforced by the same kernel that runs everything else.
4. Both processes are scheduled by one kernel, which also serves their page faults and their TCP connections. That is why containers start in milliseconds, and why a node's kernel is shared fate for everything on it.

There is no container object in the kernel to point at. What exists is a `/proc/PID/ns/` directory per process, holding one symbolic link per namespace. The link text is the type plus an inode number, the number the kernel uses to identify a file object, for example `uts:[4026531838]`. Two processes are in the same namespace exactly when those links resolve to the same device and inode, which a program can test with `stat(2)`. A container, from the kernel's side, is just a set of processes whose namespace links happen to match.

```
# the kernel exposes namespaces as links, not as containers
readlink /proc/self/ns/pid
# pid:[4026531836]
readlink /proc/self/ns/net
# net:[4026531969]

# run a shell in fresh pid and mount namespaces (needs privilege)
unshare --pid --mount --fork --mount-proc /bin/sh

# inside that shell, the same binaries see a different world:
ps -e          # only this namespace's processes
readlink /proc/self/ns/pid   # a different inode number

```
*Nothing was installed and no image was used. unshare(2) plus a fork is already most of what a container runtime does for isolation.*

The pid namespace has one rule worth memorizing. The first process created in it gets pid 1 and becomes the namespace's init process. It inherits orphans (processes whose parent has exited are re-parented to it), and other members of the namespace can only send it signals for which it has installed a handler, even if they are privileged. Recall the signals involved: SIGTERM politely asks a process to exit and can be caught by a handler, while SIGKILL (kill now) and SIGSTOP (pause) can never be caught or ignored. Signals from an ancestor namespace, such as the host's, obey the same rule, except that SIGKILL and SIGSTOP are forced through, which is how the host still shuts a container down.

If that pid 1 terminates, the kernel sends SIGKILL to every remaining process in the namespace, and later attempts to fork into it fail with ENOMEM, the error code that normally means out of memory, reused here. This is why a container stops when its main process exits, and why an application running as pid 1 that ignores SIGTERM cannot be asked to shut down politely.

**Animation: The same processes, two pid numberings**
1. From the host pid namespace, ps shows every process on the node: five here, including three that belong to container A.
2. From inside container A, the pid namespace renumbers what it can see and hides the rest. Host 4821 is pid 1 here; 4820 and 5107 do not exist at all.
3. If pid 1 of the namespace exits, the kernel sends SIGKILL to every remaining process in it. That is why a container dies when its main process dies, not because a supervisor noticed.

> **warn:** A container is not a virtual machine. Every container on a node runs on one kernel: the same scheduler, the same page cache (the kernel's cache of file data), the same TCP stack, the same kernel bugs. By default `/proc/cpuinfo` and `/proc/meminfo` inside a container still report the host's hardware, because nothing in the namespace list virtualizes them. Code that sizes a thread pool from the CPU count it reads there will be badly wrong once a cgroup limit is applied, as the next lessons show.

**Predict:** Two containers on the same node both run a server bound to port 80, and neither uses host networking. A network stack has only one port 80. How can both succeed?

*Answer:* Each container has its own **network namespace**, and a network namespace has its own network devices, its own routing table and its own port space. There are two independent port 80s, and neither process had to be changed.

What they cannot both have is port 80 in the host's own namespace. That is why publishing a port maps a host port into one container's namespace (lesson 5 builds that mapping) rather than letting both share a socket, and why two Kubernetes pods (groups of containers, introduced in lesson 6) using host networking, which skips the network namespace and binds in the host's own, do collide.

**Quiz:** A process inside a pid namespace runs the equivalent of kill -TERM 1, aiming at its own init process, which has installed no SIGTERM handler. What happens?
A. The signal is delivered, pid 1 exits, and the kernel SIGKILLs the rest of the namespace
B. Nothing reaches pid 1: a namespace member may only signal its init process for signals that init handles
C. The signal is redirected to the host's pid 1
D. The kernel rejects the call because pid 1 is in another namespace

*Answer:* B. Nothing reaches pid 1: a namespace member may only signal its init process for signals that init handles. pid_namespaces(7) says only signals for which the init process has established a handler can be sent to it by other members of the namespace, and that this holds even for privileged processes. It exists to stop a container accidentally killing its own init. SIGKILL and SIGSTOP are forced through only when sent from an ancestor namespace.

**Quiz:** Which statement about a container and a virtual machine running on the same node is correct?
A. Both run their own kernel, so a kernel panic affects only one of them
B. The container has its own scheduler, so cgroup limits are advisory
C. The container's threads are scheduled by the host kernel, which also serves their page faults and TCP connections
D. A container cannot share a CPU with other work

*Answer:* C. The container's threads are scheduled by the host kernel, which also serves their page faults and TCP connections. The container's threads are plain tasks on the host kernel's run queues. That is what makes containers start in milliseconds, and also what makes the node's kernel shared fate for everything on it. A virtual machine does run a second kernel, at the cost of booting one.

## Lesson 2: What an image actually is: layers, unions and digests

A container needs a root filesystem, and that is what an image provides. It is not a disk image and not a snapshot of a running machine. The OCI image specification (OCI is the Open Container Initiative, the industry group that standardizes container formats) defines it as a small set of content-addressed blobs: a blob is just a stored chunk of bytes, and content-addressed means its name is computed from a hash of those bytes, as shown shortly.

Three kinds of object. A **manifest** lists the image's parts. A **config** holds the process settings (entrypoint, environment, working directory) and the ordered list of filesystem layers. The **layers** are the filesystem content. Every reference between them is a *descriptor*: a media type (a string naming the format of the target, such as a gzip-compressed layer tar), a size in bytes, and a digest, the hash-based name.

A layer is not a filesystem; it is a tar archive describing a **changeset**. Additions and modifications appear as ordinary tar entries. A removal cannot, because a tar has no way to say "this file is gone", so the spec defines a **whiteout**: an empty file named `.wh.` followed by the basename of the path to delete. Applying a layer extracts its tar, except that a whiteout hides the matching name in the layers below and then hides itself.

Whiteouts apply only to lower layers. A path deleted in layer 3 therefore still exists, in full, inside the blob for layer 1.

Stacking is the job of a union filesystem. On Linux that is usually overlayfs, which merges the directories named by `lowerdir` with one writable `upperdir` into a single `merged` tree. Lookup checks the upper layer first, then each lower in order, so the topmost definition of a path wins.

All of the container's writes land in the upper layer. Modifying a file that lives in a lower layer first copies it up, which the kernel documentation calls `copy_up`; deleting one writes a whiteout rather than touching the lower blob. That is why ten containers started from one image share a single on-disk copy of the read-only layers and differ only by a thin writable layer each.

**Animation: overlayfs: stacking read-only layers under one writable layer**
1. The image's layers are mounted as lowerdirs, newest first, with one empty writable upperdir on top. Lookup searches the upper layer, then each lower in order, and the first definition of a path wins.
2. Reading /usr/bin/server: it is absent from the upper layer and from L3, and found in L2. No copy is made, and ten containers from this image read the same blob on disk.
3. Writing to that file cannot touch a read-only lower layer, so overlayfs first copies it up into the writable upper layer. Later reads then stop at the upper copy.
4. Deleting a file from a lower layer writes a whiteout marker into the upper layer. The name disappears from the merged view, and the bytes stay in the lower blob, untouched.
5. A second container from the same image adds only its own thin upperdir. The read-only layers are shared, which is why starting the tenth replica costs almost no disk.

Every blob is named by a **digest**: an algorithm plus an encoded hash of the exact bytes, such as `sha256:6c3c624b58db...`. The spec calls this content addressability, and two consequences follow immediately. A **registry**, the server that stores images and serves them over HTTP (you push an image to it and pull from it), stores one copy of a blob however many images reference it, and a pull can skip any layer whose digest is already on the node. A client that trusts a digest can fetch the bytes from anywhere, hash them itself, and know it got the right content.

Two different hashes appear here and they are easy to confuse. The manifest's layer digest is taken over the blob as distributed, usually compressed with gzip or zstd (Zstandard), two common compression formats. The config's `rootfs.diff_ids` are **DiffIDs**: digests over each layer's *uncompressed* tar, in order from first to last. Compression output is not reproducible across tools, so the uncompressed tar is the stable identity of a changeset.

Identity of a *stack* needs more, because applying the same changesets in a different order gives a different filesystem. The spec folds the list into a **ChainID**:

$$
\mathrm{ChainID}(L_0) = \mathrm{DiffID}(L_0), \qquad \mathrm{ChainID}(L_{0..n}) = \mathrm{Digest}\big(\mathrm{ChainID}(L_{0..n-1}) \;\Vert\; \text{space} \;\Vert\; \mathrm{DiffID}(L_n)\big)
$$
*In words: the first layer's ChainID is its DiffID; each later ChainID is the digest of the previous ChainID, then a single space, then this layer's DiffID. Digest is the same hash used for descriptors. Because the previous ChainID is an input, order matters.*

```
# toy example: two one-line "layers", hashed the way the spec hashes blobs
printf 'layer A: /usr/lib\n'    | shasum -a 256
# a053629867adb5eb38d...   = DiffID(A)
printf 'layer B: /app/server\n' | shasum -a 256
# 399fad200d70cc0cb56...   = DiffID(B)

# fold them: Digest(ChainID(previous) + " " + DiffID(next)),
# where each digest is the whole string, sha256: prefix included
# ChainID(A|B) = sha256:d1234bd967fa4cbb06a...
# ChainID(B|A) = sha256:29d0c5e04e145f80dcf...

```
*Computed with sha256 over exactly those bytes. Swapping the order gives an unrelated ChainID, which is why a stack's identity cannot be a hash of an unordered set of layers.*

Now the practical payoff. A container build follows a recipe file, usually a Dockerfile, whose instructions such as `COPY` (copy files from your machine into the image) and `RUN` (run a command such as a package install) each produce a layer, and layers are a stack. The [build cache documentation](https://docs.docker.com/build/cache/) states the rule: once a layer changes, every layer after it must be rebuilt, even if it would produce identical bytes. The **order** of instructions, not just their content, decides what an edit costs.

So put the instructions that rarely change first and the ones that change on every commit last: dependency manifest, then dependency install, then source code, then build.

**Predict:** Two builds install the same dependencies and compile the same program. One copies the whole source tree and then installs dependencies; the other copies only the dependency manifest, installs, then copies the source. You edit one source file. What does each rebuild cost?

*Answer:* Using 1 s per copy, 95 s to install and 40 s to compile:

- source first: the COPY layer changes, so install and compile both rerun. 1 + 95 + 40 = **136 s**.
- source last: the manifest is unchanged, so the install layer is a cache hit. 1 + 40 = **41 s**, about 3.3 times faster.

The push shrinks too. With layer sizes of 120 MB for dependencies, 2 MB for source and 45 MB for build output, the first order produces 167 MB of new blobs and the second 47 MB.

**Animation: Layer order decides what an edit costs**
1. A cold build does the same work either way: copy, install dependencies, compile. Modelled at 1 s per copy, 95 s to install and 40 s to compile.
2. Now edit one source file. In the first order the COPY layer changes, and every layer after it must rerun even though it would build identical bytes: 1 + 95 + 40 = 136 s.
3. Same edit, second order. The dependency manifest did not change, so its install layer is a cache hit and only the late COPY and the compile rerun: 1 + 40 = 41 s, about 3.3 times faster.
4. Edit the dependency manifest instead and both orders pay the full install. Ordering does not make dependency changes cheap; it makes the common case, a source edit, cheap.

> **key:** An image is an ordered list of content-addressed changesets plus a config. Everything else follows from that one sentence: identical layers are stored and transferred once, a deletion only adds a marker, and changing any layer invalidates every layer after it. Order your build steps from least to most frequently changing.

**Quiz:** The last instruction in a build deletes a 300 MB cache directory that an earlier instruction created. What happens to the size of the pushed image?
A. It shrinks by 300 MB, because the final filesystem no longer contains the directory
B. The build fails, because whiteouts may not refer to lower layers
C. The earlier layer is rewritten without the directory
D. A new layer of whiteouts is added; the 300 MB stays in the earlier blob and is still pulled

*Answer:* D. A new layer of whiteouts is added; the 300 MB stays in the earlier blob and is still pulled. A removal is recorded as a whiteout in the new layer, and whiteouts only hide names in lower layers. The earlier blob is immutable and content addressed, so it still holds the bytes and is still downloaded. To avoid shipping them, create and delete within one layer, or build in one stage and copy only the output into a second.

**Quiz:** Why does the image config record DiffIDs over uncompressed tars instead of reusing the manifest's layer digests?
A. Compression is not byte-for-byte reproducible across tools, so the uncompressed tar is the stable identity of a changeset
B. Hashing uncompressed data is cheaper
C. The manifest digests are not cryptographic hashes
D. Registries refuse to store compressed blobs

*Answer:* A. Compression is not byte-for-byte reproducible across tools, so the uncompressed tar is the stable identity of a changeset. The spec asks that layers be packed and unpacked reproducibly so the DiffID does not change, and warns explicitly not to confuse DiffIDs with the manifest's layer digests, which cover the distributed bytes. Hashing the uncompressed tar lets two tools agree that a layer is the same changeset even when their gzip output differs.

## Lesson 3: cgroup v2: cpu.max throttling and memory.max kills

Namespaces answer what a process can see. They say nothing about how much it may use: a process alone in its own namespaces can still take every core and all the memory on the node. That is what control groups are for.

cgroups(7) describes them as a kernel feature that organizes processes into hierarchical groups whose use of resources can be limited and monitored, exposed through a pseudo-filesystem, one whose files the kernel generates on demand rather than storing on disk. Version 2, official since Linux 4.5, replaces version 1's one hierarchy per controller (a controller is the kernel component that enforces one kind of resource, such as cpu, memory or io) with a single unified hierarchy, usually mounted at `/sys/fs/cgroup`. A cgroup is a directory, its limits are files in that directory, and putting a process into it means writing a pid to `cgroup.procs`.

```
# a cgroup is a directory; its limits are files
mkdir /sys/fs/cgroup/demo

# a controller only works in a child once the parent hands it down
echo '+cpu +memory' > /sys/fs/cgroup/cgroup.subtree_control

# half a CPU: 50000 microseconds of runtime per 100000 microsecond period
echo '50000 100000' > /sys/fs/cgroup/demo/cpu.max

# 512 MiB hard memory limit, in bytes
echo 536870912 > /sys/fs/cgroup/demo/memory.max

# move a process (and all its threads) in
echo 4821 > /sys/fs/cgroup/demo/cgroup.procs

# and read back what the limit cost you
cat /sys/fs/cgroup/demo/cpu.stat
cat /sys/fs/cgroup/demo/memory.events

```
*This is all a container runtime does for limits. An OCI runtime config expresses the same thing as cpu quota and period and memory limit fields, plus a unified map for writing cgroup v2 files directly.*

`cpu.max` is a two-value file: a maximum amount of runtime and a period, both in microseconds. The default is `max 100000`, meaning no limit with a 100 ms period. Writing `50000 100000` says this group may consume up to 50 ms of CPU time in each 100 ms window. The ceiling expressed in CPUs is simply the ratio.

$$
\text{CPUs} = \frac{\text{quota}}{\text{period}} = \frac{50000}{100000} = 0.5
$$
*A quota larger than the period means more than one CPU: 200000 over 100000 is 2 CPUs. Kubernetes writes the same number as 500m, m for milli: 1000m is 1 CPU, meaning one physical core or one virtual core, and the finest step allowed is 1m.*

The limit is not a rate shaper that slows each thread down. It is a budget per period. The group's runnable threads run at full hardware speed until this period's budget is gone, then the kernel stops all of them until the next period begins.

That makes the thread count matter in a way that surprises people. Four runnable threads under a 50 ms budget burn it in 50 / 4 = 12.5 ms of wall time and then sit throttled for 87.5 ms. Throughput is unchanged, 50 ms of CPU time per period either way. What changes is the shape: more threads, shorter burst, longer stall, and any request that arrives during the stall waits for it. Those waits show up in **tail latency**, the latency of the slowest requests, such as the slowest 1 percent.

**Animation: cpu.max is a budget per period, not a speed limit**
1. cpu.max of 50000 100000: 50 ms of CPU time per 100 ms period. Four busy threads run at full speed and burn the whole budget in 50 / 4 = 12.5 ms, then all four are stopped for the remaining 87.5 ms.
2. The next period refills the budget and the pattern repeats. Over 1 s that is 10 periods, 10 of them throttled, and about 3500000 microseconds of throttled time in cpu.stat, because each CPU's stall is counted separately.
3. Same limit, one thread instead of four. Identical throughput, 50 ms of CPU time per period, but the work is spread over 50 ms and the stall is 50 ms. Thread count changes the shape of the stall, never the ceiling.
4. Raise cpu.max to 200000 100000, which is 2 CPUs. The same four threads now get 50 ms of wall time each period before being throttled: more budget, so a longer burst and a shorter stall.

**Animation: Threads do not buy throughput under a quota**
1. Milliseconds spent throttled in each 100 ms period, at a fixed cpu.max of 50000 100000. More runnable threads means the budget is spent sooner and the stall is longer: 50, 75, 87.5, 93.75.
2. CPU milliseconds actually delivered per period: identical in all four cases. The quota caps work, not parallelism. Threads only decide how tightly that work is bunched at the start of each period.

You can measure this instead of guessing. `cpu.stat` in the cgroup reports `nr_periods` (number of periods that elapsed while the group had runnable threads), `nr_throttled` (number of those periods in which the budget ran out and the group was stopped) and `throttled_usec` (total time stopped, in microseconds). For the four-thread example over one second that is 10 periods, 10 of them throttled, and about 3500000 microseconds throttled, because each of the four CPUs' 87.5 ms stalls is counted separately, so `throttled_usec` can exceed wall time. A high ratio of `nr_throttled` to `nr_periods` on a service whose CPU graph looks calm is the signature of this bug.

`cpu.max` is a ceiling. The other CPU knob is `cpu.weight`, default 100, which decides how spare CPU is divided between sibling cgroups when the machine is busy. A cgroup with no `cpu.max` and a low weight is not capped at all; it simply loses when there is contention.

The kernel's accounting adds a wrinkle of its own. The [CFS bandwidth documentation](https://docs.kernel.org/scheduler/sched-bwc.html), for the scheduler code that enforces cpu.max (CFS is the Completely Fair Scheduler), explains that the group's quota is handed out to each CPU in slices, 5 ms by default (`sched_cfs_bandwidth_slice_us`), as its threads become runnable there. Indeed's engineers traced a rise in throttling across their fleet to this design: after a fix that shipped in Linux 4.18, slack left on each CPU expired at the end of every period, so groups were throttled before they had used their quota, and the loss grew with the number of cores. Their change removing that expiration is in mainline kernels from 5.4 ([Indeed Engineering](https://engineering.indeedblog.com/blog/2019/12/cpu-throttling-regression-fix/)).

cgroup v2 also offers `cpu.max.burst`, default 0, which lets a group accumulate unused runtime up to that amount and spend it in a short burst past its quota.

> **warn:** Nothing in `cpu.max` changes what the process sees. `/proc/cpuinfo` still lists every core on the node and `nproc` still counts them, so runtimes that size thread pools, garbage collector threads or worker counts from that number create far more runnable threads than the quota can feed. The result is exactly the figure above: a short burst, a long stall, and tail latency nobody can explain from a CPU utilization graph. Size pools from the quota, not from the hardware.

Memory behaves differently, because memory is not compressible: you cannot hand a process less memory per second the way you hand it less CPU per second.

`memory.max` is the hard limit, default `max`. When a cgroup's usage reaches it, the kernel first tries to reclaim pages from that cgroup: it drops cached file pages, writes modified ones back to disk, and swaps out other memory if swap is configured. If reclaim cannot bring usage down, the out of memory (OOM) killer is invoked **inside the cgroup**: a kernel routine that picks a process, mostly by how much memory it uses, and kills it with SIGKILL to free memory, and `memory.events` counts `max` and then `oom_kill`. There are softer knobs: `memory.high` throttles the cgroup's processes and puts them under heavy reclaim pressure but never invokes the OOM killer, while `memory.min` and `memory.low` protect memory from reclaim instead of limiting it.

Three more limit files are worth knowing. `pids.max` is a hard limit on the number of processes in the cgroup and its descendants; once it is reached, `fork()` and `clone()` fail with EAGAIN, so a fork bomb exhausts only its own container. The kubelet exposes it as a per-pod limit, `--pod-max-pids` ([PID limiting](https://kubernetes.io/docs/concepts/policy/pid-limiting/)). The io controller has `io.weight`, a relative share of IO time from 1 to 10000 against sibling cgroups, and `io.max`, per-device caps such as `8:16 rbps=2097152 wiops=120` (2 MiB per second of reads and 120 write operations per second on device 8:16).

And `memory.events` counts more than kills: `high` is how often the cgroup was throttled into direct reclaim for exceeding memory.high, `max` how often usage was about to exceed memory.max, `oom` how often an allocation was about to fail, and `oom_kill` how many processes an OOM killer killed.

**Predict:** A cgroup has cpu.max of 50000 100000 and memory.max of 512 MiB (a mebibyte is 1024 x 1024 bytes). Its process tries to do four CPUs worth of work, and to allocate 600 MiB. What happens in each case?

*Answer:* **CPU**: nothing is killed. The work is throttled and simply takes longer. Four threads get 50 ms of CPU per 100 ms period, so the job proceeds at one eighth of the rate four unlimited cores would give.

**Memory**: the kernel reclaims what it can, and when it cannot get under 512 MiB the cgroup's OOM killer terminates a process in it. Exceeding a CPU limit costs latency; exceeding a memory limit costs the process. Note the timing as well: the kill happens when an allocation presses against the limit, not when the limit is set, so a slow leak can run for hours before anything happens.

**Quiz:** A service has cpu.max of 100000 100000 (1 CPU) and runs 8 busy threads. cpu.stat shows nr_periods 600 and nr_throttled 598. The service must answer within 50 ms. What is the right first move?
A. Add replicas and leave the limit alone, since one CPU is one CPU
B. Set the period and quota to 1000000 each, keeping 1 CPU but throttling less often
C. Reduce the thread count toward the quota, and raise the quota if the work genuinely needs more CPU
D. Remove memory.max so the kernel stops reclaiming

*Answer:* C. Reduce the thread count toward the quota, and raise the quota if the work genuinely needs more CPU. With 8 threads and a 1 CPU budget the group burns its 100 ms of runtime in about 12.5 ms and stalls for 87.5 ms, which alone misses a 50 ms target. Fewer threads stretch the same budget across the period instead of bunching it at the start. Keeping 1 CPU with a 1 s period makes bursts and stalls ten times longer, not shorter, and memory limits have nothing to do with CPU throttling.

**Quiz:** Which pairing correctly matches a cgroup v2 limit to what happens when a workload pushes past it?
A. cpu.max kills the process; memory.max throttles it
B. cpu.max stalls the threads until the next period; memory.max reclaims first, then OOM kills inside the cgroup
C. Both throttle: allocations are slowed to the configured rate
D. Both kill: the OOM killer handles CPU overuse as well

*Answer:* B. cpu.max stalls the threads until the next period; memory.max reclaims first, then OOM kills inside the cgroup. CPU is compressible, so the kernel can withhold it and let the workload continue more slowly. Memory is not: once reclaim fails there is nothing left to withhold, so the cgroup's OOM killer runs and memory.events records the oom_kill. memory.high is the one memory knob that throttles rather than killing.

## Lesson 4: Build it: a container from scratch, then the runtime stack

Lessons 1 to 3 handed you the parts separately: namespaces narrow what a process sees, an image supplies a root filesystem, and cgroup files cap what it uses. Nothing yet shows that they add up to a container. So build one by hand, then look at the programs that do the same thing for you.

The target is small and checkable: a shell whose `ps` lists only itself and its children, whose hostname is `ctr1`, whose `/` is an unpacked Alpine root filesystem, and which may use at most half a CPU, 256 MiB of memory and 64 processes. If each of those holds, the claim that a container is just a configured process has been demonstrated rather than asserted.

```
# needs a Linux VM with cgroup v2; run as root
mkdir -p /tmp/ctr/rootfs
tar -C /tmp/ctr/rootfs -xf alpine-minirootfs.tar.gz  # any small rootfs

# 1. a cgroup with limits, and this shell inside it
echo '+cpu +memory +pids' > /sys/fs/cgroup/cgroup.subtree_control
mkdir /sys/fs/cgroup/ctr
echo '50000 100000' > /sys/fs/cgroup/ctr/cpu.max      # half a CPU
echo 268435456      > /sys/fs/cgroup/ctr/memory.max   # 256 MiB
echo 64             > /sys/fs/cgroup/ctr/pids.max
echo $$             > /sys/fs/cgroup/ctr/cgroup.procs # children inherit it

# 2. new namespaces; --fork so the child becomes pid 1
unshare --pid --mount --uts --ipc --net --fork /bin/sh

# 3. inside the new namespaces
mount --bind /tmp/ctr/rootfs /tmp/ctr/rootfs  # new root must be a mount
cd /tmp/ctr/rootfs && mkdir -p old_root
pivot_root . old_root                         # swap the root mount
cd / && umount -l /old_root && rmdir /old_root
mount -t proc proc /proc                      # a /proc for this pid ns
hostname ctr1
exec /bin/sh

# 4. check: inside the new shell, then from a host terminal
ps                       # only this tree, and sh is pid 1
readlink /proc/self/ns/pid; readlink /proc/self/ns/net   # differ from the host's
cat /sys/fs/cgroup/ctr/cpu.stat /sys/fs/cgroup/ctr/pids.current  # on the host

```
*Run it as root on a Linux VM with cgroup v2. Commands follow unshare(1), pivot_root(2) and the cgroup v2 documentation.*

Every line has a reason you have already met.

- **cgroup first.** A child inherits its parent's cgroup, so putting the shell in `ctr` before `unshare` puts everything it starts there too.
- **`--fork`.** `unshare(2)` with a new pid namespace does not move the caller; its *first child* becomes pid 1 of the new namespace ([pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)).
- **The bind mount.** [pivot_root(2)](https://man7.org/linux/man-pages/man2/pivot_root.2.html) requires `new_root` to be a mount point, and a plain directory becomes one by bind mounting it onto itself. It also refuses shared mount propagation; unshare(1) already makes the new mount namespace private by default.
- **Detach the old root.** After the pivot the host's whole filesystem still hangs at `/old_root`. Unmounting it is what actually seals the view.
- **A fresh `/proc`.** `ps` reads `/proc`. The host's proc mount left with the old root, so the Alpine tree's `/proc` is an empty directory until a proc instance for the new pid namespace is mounted on it.

**Animation: Which views are new after each step**
1. Before anything: an ordinary root shell. Every view is the host's and nothing caps its CPU or memory.
2. Step 1 wrote cpu.max, memory.max and pids.max and moved the shell into the cgroup. Only the limits changed; the shell still sees every host process, file and interface.
3. Step 2: unshare gives the child fresh pid, mount, uts, ipc and net namespaces. The mount namespace is a private copy, so / and /proc still show the host.
4. Step 3a: pivot_root swaps the root mount and the old root is detached, taking the host's /proc mount with it. Now / is the Alpine tree, whose /proc is an empty directory, so ps would list nothing yet.
5. Step 3b: a fresh proc mount describes the new pid namespace, so ps shows only this tree. The hostname write stays inside the uts namespace. That is the whole container.

```
#define _GNU_SOURCE
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/mount.h>
#include <sys/syscall.h>
#include <sys/wait.h>
#include <unistd.h>

static void die(const char *what) { perror(what); exit(1); }

int main(int argc, char **argv) {           /* argv[1]: unpacked rootfs */
    if (argc < 2) return 2;
    if (unshare(CLONE_NEWPID | CLONE_NEWNS | CLONE_NEWUTS |
                CLONE_NEWIPC | CLONE_NEWNET) == -1) die("unshare");
    pid_t pid = fork();                     /* first child is pid 1 */
    if (pid == -1) die("fork");
    if (pid > 0) { waitpid(pid, NULL, 0); return 0; }

    if (mount(NULL, "/", NULL, MS_REC | MS_PRIVATE, NULL)) die("private");
    if (mount(argv[1], argv[1], NULL, MS_BIND | MS_REC, NULL)) die("bind");
    if (chdir(argv[1])) die("chdir rootfs");
    if (syscall(SYS_pivot_root, ".", ".")) die("pivot_root");
    if (umount2(".", MNT_DETACH)) die("detach old root");
    if (chdir("/")) die("chdir /");
    if (mount("proc", "/proc", "proc", 0, NULL)) die("mount /proc");
    if (sethostname("ctr1", 4)) die("sethostname");

    char *const sh[] = { "/bin/sh", NULL };
    execv(sh[0], sh);
    die("execv");
}

```
*The namespace and mount steps as system calls, using the pivot_root(".", ".") sequence from pivot_root(2). Syntax-checked against a stub header. The cgroup step is the same file writes as above.*

Nobody types those lines in production, because the [OCI runtime specification](https://github.com/opencontainers/runtime-spec/blob/main/runtime.md) turns them into data. A **bundle** is a directory holding a root filesystem and a `config.json`. The config's `root` names the filesystem (with a `readonly` flag), `mounts` lists `/proc` and friends, `linux.namespaces` lists the namespace types, `linux.resources` holds the cgroup limits, and `process` holds the program, its environment, user and capabilities.

Besides querying state, the spec defines four operations. **create** builds the environment from the config and applies everything except the user's program. **start** runs that program. **kill** sends a signal, and **delete** undoes what create built. [runc](https://github.com/opencontainers/runc), the reference runtime, exposes them as commands, and its `runc spec` writes a template config. Its README points out why create and start are separate: the network stack is commonly set up after create but before start.

```
# the same container through the OCI runtime (from runc's README)
mkdir -p /mycontainer/rootfs && cd /mycontainer
tar -C rootfs -xf alpine-minirootfs.tar.gz
runc spec                    # writes a template config.json
# create/start run detached: set "terminal": false and non-interactive args
runc create mycontainerid    # namespaces, mounts, cgroup: all but the program
runc list                    # status: created
runc start mycontainerid     # now process.args runs
runc kill mycontainerid KILL
runc delete mycontainerid

# the parts of config.json that match the hand-built steps
"root":     { "path": "rootfs", "readonly": true },
"hostname": "ctr1",
"process":  { "terminal": false, "args": ["sleep", "60"], "capabilities": {...} },
"mounts":   [ { "destination": "/proc", "type": "proc", "source": "proc" }, ... ],
"linux": {
  "namespaces": [ {"type": "pid"}, {"type": "network"}, {"type": "ipc"},
                  {"type": "uts"}, {"type": "mount"}, {"type": "cgroup"} ],
  "resources":  { "cpu": {"quota": 50000, "period": 100000},
                  "memory": {"limit": 268435456}, "pids": {"limit": 64} }
}

```
*Commands from runc's README; field names from the OCI runtime and Linux configuration specs, values matching the hand-built container. Elided parts are marked with dots.*

Kubernetes never calls runc itself. The **kubelet**, the Kubernetes agent on every node that runs its pods (lesson 6), is a gRPC (Google's remote procedure call framework) client of a **CRI** runtime (Container Runtime Interface), such as containerd or CRI-O, over the endpoint set by `--container-runtime-endpoint` ([CRI](https://kubernetes.io/docs/concepts/architecture/cri/)). The CRI API has calls such as `RunPodSandbox`, which creates the pod-level sandbox whose namespaces the pod's containers will share, `PullImage`, `CreateContainer` and `StartContainer`.

containerd does not launch containers directly either. Its [runtime v2](https://github.com/containerd/containerd/blob/main/docs/runtime-v2.md) design starts a **shim** process, `containerd-shim-runc-v2` for runc, which takes commands from containerd and runs runc to create and start the container. containerd itself pulls the image and uses a snapshotter to lay out the layers from lesson 2, which is where the overlay mount comes from. The shim groups one pod's containers and reports each exit status back up.

**Animation: From the kubelet to a running process**
1. The kubelet asks the CRI runtime for a pod sandbox over gRPC. The sandbox owns the namespaces, notably the network namespace, that the pod's containers will join.
2. Image and container: containerd pulls the layers, unpacks them with a snapshotter (lesson 2), and writes an OCI bundle with config.json for this container.
3. containerd starts (or reuses) the pod's shim and hands it the task. The shim invokes runc, which performs the create operation: namespaces, mounts, cgroup, everything but the program.
4. StartContainer reaches runc start, and the user's program begins. runc's job is done; the shim stays next to the container and will report its exit status to containerd.
5. When the program exits, the shim returns its status to containerd, and the kubelet learns it through the CRI. That is where the exit codes and restart counts shown by kubectl come from.

> **warn:** The hand-built shell runs as real root with every capability. Runtimes fence it at this same create step: dropped capabilities (runc's template keeps three), a seccomp filter (a system call allowlist), a Linux Security Module profile (such as SELinux or AppArmor), `root.readonly`, and a user namespace mapping root inside to an unprivileged user outside (`runc spec --rootless`; `hostUsers: false` in a pod). container-kubernetes-security and os-security-isolation cover how they work.

> **key:** A container is a cgroup, a set of namespaces, a pivoted root and an exec, in that order. The OCI config is that list written as data, runc executes it, a shim parents the result, and the kubelet only ever talks to the CRI runtime above them.

**Quiz:** You run `unshare --pid --mount --fork /bin/sh` without --mount-proc and without pivoting the root. The new shell is pid 1 of its namespace, yet `ps` lists hundreds of host processes. What explains it?
A. The pid namespace was never created, because unshare needs --mount-proc to create one
B. ps asks the kernel directly, and the kernel ignores pid namespaces for root
C. The cgroup was not entered, so the kernel shows all processes
D. ps reads /proc, and the only /proc mounted still describes the host's pid namespace

*Answer:* D. ps reads /proc, and the only /proc mounted still describes the host's pid namespace. The pid namespace exists (the shell is pid 1), but ps builds its list by reading /proc, and the procfs mounted there was created for the host's pid namespace. Mounting a fresh proc instance from inside the namespace fixes the view; --mount-proc does exactly that. In the hand-built steps the host's /proc leaves with the old root, so skipping the proc mount there gives an empty /proc and ps lists nothing.

**Quiz:** An orchestrator must attach a network interface to a container before its program starts. Where in the OCI lifecycle does that fit?
A. Before create, because create builds the network namespace from scratch and would discard any interface
B. After start, because the program must create the network namespace itself
C. Between create and start: create has built the namespaces but has not run process.args yet
D. It cannot: OCI runtimes forbid changes to a created container

*Answer:* C. Between create and start: create has built the namespaces but has not run process.args yet. create must apply every config property except running the user's program, and start runs the program. The gap between them is exactly where a caller can configure the already created network namespace, and runc's README names network setup as the common use. In Kubernetes the CRI runtime wires up the pod sandbox's network through a CNI plugin (lesson 11).

## Lesson 5: Container networking on one host: veth, bridges and published ports

Lesson 1 said each container has its own network namespace, which is why two of them can both bind port 80. The flip side is less obvious. A brand new network namespace contains only a loopback interface, and it starts down, which is why the examples in [ip-netns(8)](https://man7.org/linux/man-pages/man8/ip-netns.8.html) bring it up right after creating one. A process in it cannot reach the host, other containers or the internet, and nothing can reach it. Every container network is built up from that empty state.

[network_namespaces(7)](https://man7.org/linux/man-pages/man7/network_namespaces.7.html) lists what the namespace isolates: network devices, IPv4 and IPv6 stacks, routing tables, firewall rules and port numbers. It also says a physical device lives in exactly one namespace at a time, so the host cannot simply lend its network card to each container.

The building block is the **veth** pair ([veth(4)](https://man7.org/linux/man-pages/man4/veth.4.html)): two virtual Ethernet devices created together, where a packet sent into one end is immediately received on the other. Put one end inside the container's namespace and keep the other on the host, and you have a cable through the namespace wall.

One cable per container is not a network yet. A **bridge** is a software Ethernet switch inside the host kernel: attach every host-side veth end to it and the containers share one layer 2 segment, the same broadcast domain a physical switch gives machines plugged into it. Give the bridge itself an address and it doubles as the containers' gateway, the next hop for anything not on their subnet. Docker's default network is exactly this shape: its [bridge driver](https://docs.docker.com/engine/network/drivers/bridge/) lets containers on one bridge reach each other, blocks other access, and uses masquerading for outbound traffic.

```
# Linux VM, as root. Two "containers" are two network namespaces.
ip netns add red
ip netns add blue
ip netns exec red ip link        # only lo, and it is DOWN

ip link add br0 type bridge      # the host's software switch
ip addr add 10.10.0.1/24 dev br0
ip link set br0 up
for ns in red blue; do
  ip link add veth-$ns type veth peer name ceth-$ns   # a cable with two ends
  ip link set ceth-$ns netns $ns                      # one end into the container
  ip link set veth-$ns master br0 up                  # other end into the switch
  ip netns exec $ns ip link set lo up
  ip netns exec $ns ip link set ceth-$ns up
done
ip netns exec red  ip addr add 10.10.0.2/24 dev ceth-red
ip netns exec blue ip addr add 10.10.0.3/24 dev ceth-blue
ip netns exec red  ping -c1 10.10.0.3                 # red to blue, via br0

# outbound: route via the bridge, let the host forward, rewrite the source
ip netns exec red ip route add default via 10.10.0.1
sysctl -w net.ipv4.ip_forward=1
iptables -t nat -A POSTROUTING -s 10.10.0.0/24 ! -o br0 -j MASQUERADE

# inbound: publish red's port 80 as the host's port 8080
iptables -t nat -A PREROUTING -p tcp --dport 8080 \
         -j DNAT --to-destination 10.10.0.2:80

```
*Device commands follow veth(4) and ip-netns(8); the NAT targets are from iptables-extensions(8). On hosts whose FORWARD chain policy is DROP, matching ACCEPT rules are also needed.*

**Animation: Two namespaces, one bridge, and the host's NAT rules**
1. The layout after the commands. Each namespace holds one end of a veth pair; the host ends hang off br0. The host's address is an example from a documentation range.
2. red pings blue: both are on 10.10.0.0/24, so the frame crosses the bridge like a switch and never touches routing or NAT.
3. red fetches a web page: its default route points at 10.10.0.1, the host forwards, and MASQUERADE rewrites the source to the address of the outgoing interface. The far end sees only the host.
4. A client connects to 203.0.113.5:8080. The DNAT rule rewrites the destination to 10.10.0.2:80 before routing, so the packet goes to red. Without that rule nothing outside could address red at all.

Outbound traffic needs three things. A default route in the container sends unknown destinations to the bridge address. IP forwarding lets the host pass packets between interfaces. And [MASQUERADE](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html), valid in the nat table's POSTROUTING chain, maps the source address to that of the interface the packet leaves by. The rewrite is necessary because 10.10.0.0/24 is private to this host: replies addressed to 10.10.0.2 would never find their way back across the internet.

Inbound is the reverse problem. Nobody outside can route to 10.10.0.2, so a container is unreachable until the host rewrites a destination. **DNAT**, valid in PREROUTING and OUTPUT, does that, and the man page adds the detail that matters most: all future packets in this connection are rewritten too. Docker's `-p 8080:80` is this mapping, and its [port publishing](https://docs.docker.com/engine/network/port-publishing/) page describes it as firewall rules performing NAT, port address translation and masquerading.

**Animation: One published-port connection, both directions**
1. The client knows only the host's address and the published port. Its SYN, the first packet of a TCP connection, arrives at 203.0.113.5:8080.
2. PREROUTING matches the DNAT rule. The kernel rewrites the destination to 10.10.0.2:80 and records the mapping for this connection.
3. red replies from 10.10.0.2:80. On the way out the host reverses the recorded translation, so the client sees an answer from the address it called. Without that the reply would be dropped as unexpected.
4. Every later packet of this connection follows the stored mapping instead of re-running the rules. Lesson 11 shows why that one property explains Service behavior in Kubernetes.

**Predict:** red can download packages from the internet, yet a client on another machine cannot open red's port 80 until the DNAT rule is added. Both directions cross the same bridge and the same host. Why is one automatic and the other not?

*Answer:* Outbound, red starts the connection, so the host learns the mapping from red's first packet: masquerade rewrites the source and remembers the connection, and replies are translated back. Inbound, the client must name a destination it can route to, and 10.10.0.2 is a private address that exists only on this host. Until a DNAT rule ties a reachable address and port to red, there is nothing for the client to aim at.

The same asymmetry is why publishing a port is an explicit choice, and why Docker's documentation warns that a published port is reachable from outside the host unless you bind it to a loopback address.

There is an opt-out. With **host networking** a container skips the network namespace and joins the host's: Docker's [host driver](https://docs.docker.com/engine/network/drivers/host/) says the container gets no IP address of its own and shares the host's networking namespace, while staying isolated in other respects. No veth, no bridge and no NAT means no translation cost, but the container now competes for the host's port space. That is the collision from lesson 1's predict block: two host-network containers that both want port 80 cannot both have it.

> **key:** Container networking on one host is three kernel features: a veth pair through the namespace wall, a bridge joining the host ends, and NAT at the edge, masquerade outbound and DNAT for each published port. NAT decides once per connection and then reuses that decision for every later packet.

**Quiz:** A container on the default bridge can reach the internet but a colleague's laptop cannot reach its web server on port 80. The container is healthy and listening. What is missing?
A. A second veth pair dedicated to inbound traffic
B. IP forwarding, which only affects inbound packets
C. A published port: a DNAT rule mapping a host address and port to the container's private address
D. A MASQUERADE rule for inbound connections

*Answer:* C. A published port: a DNAT rule mapping a host address and port to the container's private address. Outbound works because the container initiates and masquerade records the mapping. The laptop cannot route to the bridge's private subnet at all, so it needs a reachable host address and port that the host rewrites to the container, which is what publishing a port installs. Forwarding is already on, or outbound would fail too, and masquerade rewrites sources of outgoing packets, not destinations of incoming ones.

**Quiz:** You remove the DNAT rule while a client is in the middle of a long download through the published port. New connections now fail. What happens to the download already in progress?
A. It continues: its packets follow the translation recorded when the connection started
B. It stops at once, because every packet is checked against the current rules
C. It is redirected to another container on the bridge
D. It continues only if the container also has host networking

*Answer:* A. It continues: its packets follow the translation recorded when the connection started. DNAT is applied when a connection is first seen, and the kernel keeps rewriting that connection's packets from the stored mapping without consulting the rule again. Deleting the rule stops new connections only. Lesson 11 meets the same behavior in kube-proxy, where it decides how traffic leaves a pod that was removed from a Service.

## Lesson 6: Kubernetes: pods, requests versus limits, and placement

Everything so far happened on one machine. Kubernetes runs a cluster of such machines, each called a **node**, and is the layer that decides which node, and keeps that decision true as machines and processes fail.

Its unit is not a container but a [**pod**](https://kubernetes.io/docs/concepts/workloads/pods/): one or more containers that are always co-located and co-scheduled and run in a shared context. The documentation is explicit that this shared context is a set of Linux namespaces and cgroups, the same things that isolate a single container. Every container in a pod shares the network namespace, so they share one IP address and one port space and reach each other over `localhost`. Containers in different pods cannot, and must use the network.

You rarely create pods directly. A [**Deployment**](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) declares a pod template and a replica count. A Kubernetes **controller** is a control loop: it reads the declared state of objects stored in the cluster and keeps acting until the actual state matches it. Lesson 7 shows how controllers read and write that state through the API server. The Deployment controller creates a **ReplicaSet**, and the ReplicaSet keeps exactly that many matching pods alive. Changing the template creates a *new* ReplicaSet and scales it up while scaling the old one down, which is what a rolling update is.

Two fields bound the churn: `maxUnavailable` and `maxSurge`, both 25% by default. A pod counts as available once it reports Ready, meaning its readiness check passes (lesson 10). During a rollout the number of pods stays between replicas minus maxUnavailable and replicas plus maxSurge.

**Animation: Deployment, ReplicaSet and a rolling update**
1. A Deployment holds a pod template and a replica count. It creates a ReplicaSet, and the ReplicaSet is what keeps exactly four matching pods alive, recreating any that die.
2. Change the template and the Deployment creates a second ReplicaSet rather than editing pods in place. maxSurge of 25% of 4 allows one extra pod, so a fifth may exist while the rollout runs.
3. Once a new pod is Ready, an old one can go. maxUnavailable of 25% of 4 means at least three must stay available at every moment, which is what keeps a rollout from becoming an outage.
4. The old ReplicaSet ends at zero pods but is kept, which is what a rollback scales back up. The Deployment itself never touched a pod: it only resized two ReplicaSets.

Each container may state two numbers per resource, and they do completely different jobs.

A **request** is what the scheduler uses. It picks a node with enough unclaimed capacity and subtracts the request from it; the docs phrase this as the **kubelet**, the Kubernetes agent that runs on every node and starts its containers, reserving at least that much for the container. At runtime a CPU request becomes a relative weight under contention, and by default nothing in the kernel reserves memory for a memory request; lesson 9 follows both onto the node. A **limit** is the cap the kernel enforces, and here the first half of this course reappears: the kubelet turns a CPU limit into the cgroup's `cpu.max` and a memory limit into `memory.max`. So a CPU limit is enforced by throttling, and a memory limit by an OOM kill when the kernel detects pressure, exactly as in lesson 3.

A container may use more than its request when the node has spare capacity. It may never exceed its limit. If you set a limit and no request, Kubernetes copies the limit into the request.

The capacity the scheduler divides up is not the machine's capacity. The kubelet [reserves resources](https://kubernetes.io/docs/tasks/administer-cluster/reserve-compute-resources/) for itself and the container runtime (`kube-reserved`), for system daemons (`system-reserved`), and holds back an eviction threshold: when free memory on the node falls below it, the kubelet starts **evicting**, that is terminating, pods to win memory back. What is left is **allocatable**, and the documentation states that the scheduler does not over-subscribe it.

$$
\text{allocatable} = \text{capacity} - \text{kube reserved} - \text{system reserved} - \text{eviction threshold}
$$
*Mi and Gi are mebibytes and gibibytes, 1Gi = 1024Mi. On a 4 core, 16 GiB node with kube-reserved 100m and 1Gi, system-reserved 100m and 512Mi, and a 256Mi eviction threshold: allocatable is 3800m CPU and 14592Mi memory, not 4000m and 16384Mi. The figures below use those numbers.*

Placement itself is [two steps](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/). **Filtering** keeps only the *feasible* nodes, for example those whose unclaimed allocatable still covers every one of the pod's requests. **Scoring** ranks the survivors, the highest score wins, and equal scores are broken at random. The result is written to the API server, the front door to the cluster's stored state that every component reads and writes; the documentation calls this write binding. If no node is feasible the pod stays Pending: nothing is ever squeezed onto an overfull node.

**Animation: Filtering: a pod fits only if every request fits**
1. Each node has 3800m and 14592Mi allocatable. Subtracting the requests of the pods already placed there leaves the free amounts shown. pod-1 requests 1000m and 6144Mi.
2. CPU filter: node-b has 800m free, less than the 1000m requested, so it is not feasible. Its 11992Mi of free memory does not help at all.
3. Memory filter: node-c has 2092Mi free against a 6144Mi request, so it drops out too. A node can be short on one dimension and useless despite plenty of the other.
4. Only node-a survives filtering, so scoring has a single candidate and the scheduler binds pod-1 there. Had no node survived, the pod would simply stay Pending.
5. pod-2 arrives wanting 700m and 2048Mi. node-a now has only 500m and 1448Mi left and fails, while node-b and node-c both fit, so this time scoring has a real choice. Lesson 8 computes both scores.

Requests and limits also decide a pod's **QoS class**, which decides who dies first when a node runs short.

- **Guaranteed**: every container sets CPU and memory requests and limits, all nonzero, with request equal to limit for both resources.
- **Burstable**: not Guaranteed, but at least one container sets some CPU or memory request or limit.
- **BestEffort**: no container sets any CPU or memory request or limit at all.

Under node resource pressure the kubelet evicts BestEffort pods first, then Burstable, then Guaranteed; and when the eviction is caused by resource pressure, pods using more than their requests go first. A pod with no requests is therefore both invisible to the scheduler's arithmetic and usually first in the queue to be evicted. That order is the documented rule of thumb; lesson 9 shows the kubelet's exact ranking, in which a Burstable pod far over its request can go first.

> **warn:** The sum of **limits** on a node may exceed allocatable: a limit is a per-container ceiling, and overcommitting ceilings is normal. The sum of **requests** may not, because requests are what the scheduler subtracts. Two mistakes follow. Setting limits only copies each limit into the request, so the node looks full long before it is. Setting requests only leaves no memory ceiling, so one pod can take all spare memory and push the node into eviction; a CPU request with no CPU limit only lets the pod use idle CPU, and under contention the weights still protect everyone's requests.

**Quiz:** Nodes have 3800m allocatable CPU and 14592Mi allocatable memory. Free right now: node-a 1500m and 7592Mi, node-b 800m and 11992Mi, node-c 2000m and 2092Mi. A pod requests 1000m and 6144Mi. Which nodes are feasible?
A. node-a and node-c, because both have enough CPU
B. All three, because no limits were set
C. node-b and node-c, because each has the most of one resource
D. node-a only

*Answer:* D. node-a only. Filtering needs every requested resource to fit at the same time. node-b fails on CPU (800 < 1000) and node-c fails on memory (2092 < 6144), so only node-a clears both and scoring has one candidate. Having plenty of one resource does not help when the other is short, which is how a cluster ends up with idle CPU and nowhere to put a pod.

**Quiz:** A pod has one container with requests of cpu 200m and memory 256Mi, and limits of cpu 1 and memory 256Mi. What is its QoS class?
A. Guaranteed, because the memory request equals the memory limit
B. BestEffort, because the CPU is not pinned
C. Burstable, because the CPU request and limit differ
D. Guaranteed, because both requests are set

*Answer:* C. Burstable, because the CPU request and limit differ. Guaranteed requires request to equal limit for both CPU and memory, in every container. Memory matches here but CPU does not (200m against 1000m), so the pod is Burstable: evicted after BestEffort pods and before Guaranteed ones, and sooner when it is using more than its requests.

## Lesson 7: What happens on kubectl apply: API server, watches and reconcile loops

Run `kubectl apply` on a Deployment of three replicas and, a few seconds later, three containers are running on machines you never named. No component told a node to start anything. Understanding why tells you what a controller is, why the cluster converges after failures, and why a pod can sit in Pending.

The [cluster architecture](https://kubernetes.io/docs/concepts/architecture/) has a small cast. The **API server** (`kube-apiserver`) exposes the Kubernetes API and is the front end of the control plane; it scales by running more instances. **etcd** is the consistent, highly available key value store that backs all cluster data. The **scheduler** watches for newly created pods with no assigned node and picks one. The **controller manager** runs the built-in controllers, compiled into one binary and one process. On every node the **kubelet** runs the pods assigned there.

**Animation: Everyone talks to the API server; nobody talks to each other**
1. The hub. kubectl, controllers, scheduler, kubelets and kube-proxy are all clients of the API server, which stores objects in etcd. There is no arrow from the scheduler to a kubelet.
2. A write: kubectl sends the desired state, the API server checks the request and persists it. Nothing has run yet; an object now says what should exist.
3. Every other component holds a watch open on the kinds it cares about. A stored change streams out to those watchers, and each one reacts by writing more objects back through the same front door.

The streaming mechanism is the **watch** ([API concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/)). A client lists a collection, and the response carries a `resourceVersion`, the version of the data in the underlying store. The client then opens a watch from that version, for example `GET /api/v1/namespaces/test/pods?watch=1&resourceVersion=10245`, and receives a stream of ADDED, MODIFIED and DELETED events for everything that happened after it. If the connection drops, it resumes from the last version it saw.

History is finite: with etcd 3 the server keeps changes for the last 5 minutes by default. A client that asks for an older version gets HTTP 410 Gone and must clear its cache, list again and watch from the new version. Client libraries wrap this list then watch loop for you; in Go it is the Reflector.

**Animation: One kubectl apply, end to end**
1. The request is authenticated, authorized and admitted, then the Deployment is stored. container-kubernetes-security takes that front door apart.
2. The Deployment controller's watch fires. It owns the rollout, so it creates a ReplicaSet for the current pod template.
3. The ReplicaSet controller sees a ReplicaSet wanting 3 pods and owning 0, so it creates 3 pods. They have no nodeName: they are Pending.
4. The scheduler watches unbound pods. For each it filters and scores nodes and writes a binding, which sets the pod's nodeName.
5. The kubelet on node-2 watches pods bound to its node. It calls the CRI runtime (lesson 4) and reports status. Once readiness passes, the EndpointSlice controller marks the pod's IP ready in matching Services' EndpointSlices (lesson 10).

The trace also explains the most common status question. A pod's **Pending** phase, per the [pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) page, covers time spent waiting to be scheduled as well as time spent downloading images. So Pending has two very different causes. If the pod has no node, the scheduler could not place it and its events say why (lesson 8). If it has a node, its containers are in the Waiting state, and the Reason field says what they are waiting for, such as an image pull.

Each controller in that trace runs the same loop: read the desired state, observe the actual state, act on the difference. The Kubernetes [API conventions](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md) state the consequence. The system drives toward the most recent spec regardless of earlier versions: if a value goes from 2 to 5 and then to 3, it need not visit 5 on the way. Its behavior is **level-based** rather than **edge-based**, which enables robust behavior when intermediate state changes are missed.

An edge-triggered design reacts to each change event, so a lost event is a lost action. A level-triggered one treats an event only as a hint to look again. The controller writing guide puts it bluntly: you cannot count on having seen a field turn from false to true, only on observing that it is true now.

```
# toy ReplicaSet controller: desired 3 pods; a watch event can be lost
import itertools
desired, pods, ids = 3, [], itertools.count(4)

def crash(name, lose_event):
    pods.remove(name)
    return None if lose_event else ("DELETED", name)

def edge(event):          # acts only on the change it was told about
    if event and event[0] == "DELETED":
        pods.append(f"p{next(ids)}")

def level(_event):        # ignores the event: compares desired with observed
    while len(pods) < desired:
        pods.append(f"p{next(ids)}")
    while len(pods) > desired:
        pods.pop()

for name, ctl in [("edge", edge), ("level", level)]:
    pods[:], ids = ["p1", "p2", "p3"], itertools.count(4)
    ctl(crash("p1", lose_event=False))
    crash("p2", lose_event=True)        # the watch dropped this one: no call
    ctl(None)                           # periodic resync: no event at all
    print(f"{name:5s}: {len(pods)} pods {pods}")

# output (python3 -I reconcile.py):
# edge : 2 pods ['p3', 'p4']
# level: 3 pods ['p3', 'p4', 'p5']

```
*A toy ReplicaSet controller. One delete event is dropped; the edge-triggered version never recovers the missing pod, while the level-triggered one fixes it on the next resync.*

Many writers share one store, so the API server needs a rule for concurrent updates. It uses **optimistic concurrency**: every object carries a `resourceVersion`, the server changes it on every modification, and an update that includes a stale version fails with HTTP 409 Conflict. The correct client action, say the conventions, is to GET the object again, reapply the change and retry. The value is currently backed by etcd's modification revision, but clients must treat it as opaque.

The design choice has a lineage. Google's [Omega](https://research.google/pubs/omega-flexible-scalable-schedulers-for-large-compute-clusters/) paper proposed cluster schedulers built on shared state and lock-free optimistic concurrency control instead of one monolithic scheduler, which is the shape of the API server and its many independent clients.

```
# toy API server with resourceVersion preconditions (optimistic concurrency)
store = {"rv": 41, "replicas": 3, "image": "web:1"}

def get():
    return dict(store)

def put(obj):
    if obj["rv"] != store["rv"]:
        return "409 Conflict"
    store.update(obj, rv=store["rv"] + 1)
    return f"200 OK rv={store['rv']}"

a = get(); b = get()                 # both read rv=41
a["replicas"] = 5                    # writer A: the autoscaler
b["image"] = "web:2"                 # writer B: a person rolling out
print("A:", put(a))
print("B:", put(b))                  # stale: based on rv=41
b = get(); b["image"] = "web:2"      # re-read, re-apply, retry
print("B retry:", put(b))
print(store)

# output:
# A: 200 OK rv=42
# B: 409 Conflict
# B retry: 200 OK rv=43
# {'rv': 43, 'replicas': 5, 'image': 'web:2'}

```
*Two writers, one object. Neither locks anything; the second writer's stale resourceVersion is rejected, and a re-read lets both changes survive.*

The last piece is cleanup. A ReplicaSet created by a Deployment, and each pod created by that ReplicaSet, carries an **owner reference** naming its owner ([garbage collection](https://kubernetes.io/docs/concepts/architecture/garbage-collection/)). Delete the Deployment and the garbage collector follows the references down, by default with **background cascading deletion**: the owner goes first and the dependents are removed after. Ownership is separate from labels. A Service (lesson 10) finds its EndpointSlices by label, but each slice also names the Service as its owner, so parts of the system do not fight over objects they do not control.

> **key:** Kubernetes is a database with watchers. You write desired state, every component watches the kinds it owns and writes its own corrections, and each loop compares levels rather than replaying edges. resourceVersion conflicts stop concurrent writers from silently overwriting each other, and owner references tie the generated objects to what generated them.

**Quiz:** You delete one pod of a 3-replica Deployment with kubectl. About a second later a new pod with a different name is Running. Which component created it, and why?
A. The ReplicaSet controller: it observes 2 matching pods against a desired 3 and creates one
B. The kubelet on that node, which restarts deleted pods it was running
C. The Deployment controller, which recreates the exact pod by name
D. The scheduler, which keeps a copy of every pod it has bound

*Answer:* A. The ReplicaSet controller: it observes 2 matching pods against a desired 3 and creates one. The pod's owner is a ReplicaSet. Its controller compares the desired count with the pods it observes and creates the difference, which needs no memory of the deleted pod. The new pod then goes through scheduling like any other. The kubelet only restarts containers inside pods that still exist, and the Deployment controller manages ReplicaSets, not individual pods.

**Quiz:** Your controller reads a Deployment, edits an annotation, and the update fails with 409 Conflict. What should it do?
A. Retry the same request with a short delay until it succeeds
B. Delete and recreate the object so that the edit wins
C. GET the object again, apply the edit to the fresh copy, and submit it with the new resourceVersion
D. Remove resourceVersion from the request so that the server skips the check

*Answer:* C. GET the object again, apply the edit to the fresh copy, and submit it with the new resourceVersion. 409 means another writer changed the object after you read it. Resending the stale copy fails forever, and dropping the precondition would overwrite their change. Re-reading, reapplying your change and retrying is the documented client action, and it preserves both writes. Delete and recreate would break ownership, history and every watcher's view of the object.

## Lesson 8: Scheduling beyond fit: affinity, taints, topology spread, preemption

Lesson 6 placed pods by resource fit alone, and when two nodes fitted it left the choice to scoring. Real clusters rarely look like that. A pod sits Pending on a cluster with plenty of free CPU because the only nodes with room carry a taint it does not tolerate, or because placing it would make one zone hold more replicas than its spread rule allows. This lesson covers the rules that dominate placement, then the scoring that settles what is left.

Start with node labels. `nodeSelector` is the simplest constraint: the pod only fits nodes with all the listed labels. [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) is the expressive form, in two kinds. `requiredDuringSchedulingIgnoredDuringExecution` is a filter: no match, no placement. `preferredDuringSchedulingIgnoredDuringExecution` is a preference: each matching term adds its weight, 1 to 100, to the node's score, and the pod still schedules if nothing matches. *IgnoredDuringExecution* means that if a node's labels change later, running pods stay put.

**Inter-pod affinity and anti-affinity** use other pods instead of node labels: run here, or not here, if this topology domain already runs pods matching a selector. The domain is named by a `topologyKey`, a node label such as `kubernetes.io/hostname` (one node) or `topology.kubernetes.io/zone`. The docs warn these rules cost substantial processing and are not recommended in clusters larger than several hundred nodes.

```
# scheduling constraints on a pod template
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:   # a hard filter
        nodeSelectorTerms:
        - matchExpressions:
          - { key: kubernetes.io/arch, operator: In, values: [amd64] }
      preferredDuringSchedulingIgnoredDuringExecution:  # adds to the score
      - weight: 50                                      # 1 to 100
        preference:
          matchExpressions:
          - { key: disktype, operator: In, values: [ssd] }
    podAntiAffinity:                                    # at most one per node
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector: { matchLabels: { app: web } }
        topologyKey: kubernetes.io/hostname
  tolerations:                                          # allow tainted nodes
  - { key: dedicated, operator: Equal, value: gpu, effect: NoSchedule }
  topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule                    # the default
    labelSelector: { matchLabels: { app: web } }
  priorityClassName: high-priority

```
*Field names from the Kubernetes docs on node affinity, taints and tolerations, topology spread and priority.*

[Taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) work the other way round: the node repels pods, and a pod's toleration lets it through. Three effects exist. **NoSchedule**: no new pod without a matching toleration. **PreferNoSchedule**: a soft version the scheduler tries to honor. **NoExecute**: pods already running that do not tolerate it are evicted, and a toleration can set `tolerationSeconds` to stay only that long.

The node controller taints nodes itself. `node.kubernetes.io/not-ready` and `node.kubernetes.io/unreachable` get the NoExecute effect, and Kubernetes automatically adds a toleration for both with `tolerationSeconds=300` to pods that do not set their own. DaemonSet pods get those tolerations without a time limit, so they are never evicted for those conditions.

**Predict:** A node loses power. Its Deployment pods have no tolerations of their own. Roughly how long after the node is marked unreachable do the controllers start replacement pods elsewhere, and what decides it?

*Answer:* About **5 minutes**. The unreachable taint has the NoExecute effect, and every pod got an automatic toleration for it with tolerationSeconds=300, so the pods stay bound to the dead node for 300 s. Only then are they evicted, and the ReplicaSet controller sees too few pods and creates replacements, which go through scheduling as usual.

The time it takes to notice the node is gone comes on top of that. A workload that must fail over faster sets its own, shorter toleration for `node.kubernetes.io/unreachable`; one with a lot of local state can set a longer one and hope the partition heals.

[Topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) bound imbalance directly. For each domain of the `topologyKey`, count the matching pods. The **skew** of a placement is the count in the target domain minus the **global minimum**, the smallest count in any eligible domain, where eligible means the domain's nodes match the pod's node selector (taints do not count unless `nodeTaintsPolicy: Honor` is set). With `whenUnsatisfiable: DoNotSchedule`, the default, a node is feasible only if placing the pod there keeps skew at most `maxSkew`. With `ScheduleAnyway` the rule becomes a scoring preference for domains that reduce skew.

One trap follows from the definition. A zone that has nodes but no free room is still an eligible domain with a count of 0, so it holds the global minimum at 0 and caps every other zone.

**Animation: Five replicas, three zones, maxSkew 1**
1. Replicas 1 and 2 go to zone-a and zone-b. Each placement keeps the count minus the global minimum at 1 or less.
2. Replica 3: zone-a or zone-b would make skew 2 - 0 = 2, so only zone-c is feasible. Now every zone has 1.
3. Replicas 4 and 5 land in two zones, giving 2, 2, 1: the most even split of 5 over 3, and the result a toy model reproduces.
4. Same Deployment, but zone-c's nodes are full. Its count stays 0, so the global minimum is 0 and zone-a and zone-b may each hold only 1. Replicas 3 to 5 stay Pending.
5. With whenUnsatisfiable: ScheduleAnyway the rule is only a scoring preference. All 5 schedule in the zones that have room, alternating toward the emptier one: 3, 2, 0.

Everything so far is a plugin. The [scheduler configuration](https://kubernetes.io/docs/reference/scheduling/config/) lists the extension points a pod passes through: **queueSort** orders the pending queue, **preFilter** and **filter** remove infeasible nodes, **postFilter** runs only when no node is feasible (preemption), **preScore** and **score** rank survivors, and **reserve**, **permit**, **preBind** and **bind** commit the choice. NodeAffinity, TaintToleration, PodTopologySpread and VolumeBinding are default plugins there, and the final ranking is the weighted sum of all score plugins.

The resource part of the score is from **NodeResourcesFit**, whose strategy is `LeastAllocated` by default, with `MostAllocated` and `RequestedToCapacityRatio` as alternatives. *Requested* means the node's existing requests plus this pod's. In the [source](https://github.com/kubernetes/kubernetes/blob/master/pkg/scheduler/framework/plugins/noderesources/least_allocated.go) each resource scores an integer from 0 to 100, and the node score is their weighted average, CPU and memory weighing 1 each.

$$
\text{Least}_r = \left\lfloor \frac{100\,(\text{alloc}_r - \text{req}_r)}{\text{alloc}_r} \right\rfloor, \qquad \text{Most}_r = \left\lfloor \frac{100\,\text{req}_r}{\text{alloc}_r} \right\rfloor, \qquad \text{score} = \left\lfloor \frac{\sum_r w_r\, S_r}{\sum_r w_r} \right\rfloor
$$
*Per-resource scores in exact integer arithmetic, as in least_allocated.go and most_allocated.go. LeastAllocated rewards free room; MostAllocated is its mirror.*

Finish lesson 6's example with real numbers. pod-2 requests 700m and 2048Mi, and only node-b and node-c fit. Both have 3800m and 14592Mi allocatable. node-b already has 3000m and 2600Mi requested, node-c 1800m and 12500Mi.

- node-b, with the pod: CPU 3700 of 3800, memory 4648 of 14592. LeastAllocated gives CPU 2 and memory 68, average **35**. MostAllocated gives 97 and 31, average **64**.
- node-c: CPU 2500 of 3800, memory 14548 of 14592. LeastAllocated gives 34 and 0, average **17**. MostAllocated gives 65 and 99, average **82**.

On this score alone the default favors node-b; other score plugins, such as NodeResourcesBalancedAllocation, also add to the final ranking. MostAllocated packs it onto node-c, which the [bin packing](https://kubernetes.io/docs/concepts/scheduling-eviction/resource-bin-packing/) page recommends to prepare for scale-down of the least utilized nodes. Borg, Google's cluster manager, credits high utilization to efficient task packing and over-commitment ([Borg, EuroSys 2015](https://research.google/pubs/large-scale-cluster-management-at-google-with-borg/)).

**Animation: pod-2's NodeResourcesFit score under two strategies**
1. LeastAllocated (the default): node-b keeps more memory free, node-c would be left with almost none, so node-b wins 35 to 17. Computed with the integer formulas.
2. MostAllocated: the same inputs reversed. node-c would end up fuller, so it wins 82 to 64, keeping node-b's spare room together for a later large pod or for removing a node.

When no node passes filtering, the postFilter step tries **preemption** ([priority and preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)). A pod's priority comes from its PriorityClass, an integer value up to 1000000000 for user classes. The scheduler looks for a node where removing pods of lower priority would let the pending pod fit, and it removes only as many as needed. The victims get their graceful termination period, the pending pod's `nominatedNodeName` records the node it is waiting for, and it may still land elsewhere if room appears first. A class with `preemptionPolicy: Never` queues ahead of lower priorities but never evicts anyone.

PodDisruptionBudgets (lesson 12) are supported but not guaranteed here: the scheduler prefers victims whose budgets survive, and if there are none, it preempts anyway.

**Animation: Preemption frees just enough room**
1. P needs 1500m but node-x has only 500m free, and every other node fails too. Filtering finds nothing, so postFilter runs preemption.
2. Removing low-c alone leaves 1000m free, not enough. Removing one 1500m pod leaves 2000m free, enough. The scheduler evicts no more than it needs, so one victim is chosen.
3. low-a gets its graceful termination period. Meanwhile P's nominatedNodeName is node-x, and the scheduler keeps placing other pods. Short grace periods on low-priority pods shrink this gap.
4. low-a is gone and P binds to node-x. Its ReplicaSet will recreate low-a, which now competes for room elsewhere at priority 0.

> **warn:** A Pending pod is a scheduler decision, not a failure, and its events say which filter rejected each node: insufficient cpu, untolerated taint, affinity or spread mismatch, volume zone. Read them before adding nodes. Adding capacity cannot fix a constraint that no node can satisfy, and a node autoscaler (lesson 14) only provisions nodes it believes would let the pod schedule.

**Quiz:** Three nodes: n1 tainted dedicated=gpu:NoSchedule, n2 and n3 untainted, each in its own zone. A Deployment of 3 replicas has no tolerations and a zone spread constraint with maxSkew 1 and DoNotSchedule. All nodes have room. What happens?
A. 3 replicas run, one per node, because spread overrides taints
B. 3 replicas run, two on n2 and one on n3
C. All 3 stay Pending because one zone is tainted
D. 2 replicas run on n2 and n3; the third stays Pending because n1's zone is still eligible with a count of 0

*Answer:* D. 2 replicas run on n2 and n3; the third stays Pending because n1's zone is still eligible with a count of 0. The taint filters n1 out for every replica. After one replica each on n2 and n3, a third on either would give skew 2 if n1's zone counts as eligible at 0. nodeTaintsPolicy is unset, which behaves as Ignore: taints do not affect which nodes count, so n1's zone stays in the calculation and the pod stays Pending. A toleration, a larger maxSkew, ScheduleAnyway or nodeTaintsPolicy: Honor would let it schedule.

**Quiz:** A batch cluster uses a node autoscaler and pays per node. Which NodeResourcesFit scoring strategy fits it best, and why?
A. LeastAllocated, because spreading keeps every node lightly loaded and fast
B. MostAllocated, because packing pods onto fuller nodes leaves other nodes empty enough to remove
C. Either: scoring cannot affect how many nodes are needed
D. Neither: scoring applies only to extended resources such as GPUs

*Answer:* B. MostAllocated, because packing pods onto fuller nodes leaves other nodes empty enough to remove. LeastAllocated, the default, deliberately spreads, which leaves a little load on every node so none can be consolidated. MostAllocated ranks fuller nodes higher, so new pods fill existing nodes first and stragglers become removable; the bin packing docs give exactly that motivation. Scoring applies to CPU and memory by default, not only to extended resources.

## Lesson 9: Two killers and a fair share: cpu.weight, OOM kills, eviction, PSI

Two pods share a node whose CPUs are all busy. One requests 250m CPU, the other 750m, and neither sets a limit. Lesson 6 said requests are what the scheduler subtracts. If that were all they did, the two would split the CPU however the kernel's fair scheduler happened to, and a request would be bookkeeping. It is more than that, and the memory request is less than it looks. This lesson follows both numbers onto the node, then separates the three different ways a pod's memory use can end in a kill.

The CPU request becomes a cgroup weight. The kubelet first converts millicores to the old cgroup v1 unit, **CPU shares**, in `MilliCPUToShares`: shares = milliCPU x 1024 / 1000 in integer arithmetic, clamped to 2 to 262144. So 250m becomes 256 shares and 750m becomes 768.

On cgroup v2 there are no shares, only `cpu.weight`, from 1 to 10000 with a default of 100 (lesson 3). The OCI runtime converts. Both runc, through the [opencontainers/cgroups](https://github.com/opencontainers/cgroups/blob/main/utils.go) library, and crun use a quadratic in the logarithm of the share value, fitted so that the minimum, the default 1024 and the maximum land on 1, 100 and 10000:

$$
w = \left\lceil 10^{\left(\ell^2 + 125\,\ell\right)/612 \;-\; 7/34} \right\rceil, \qquad \ell = \log_2(\text{shares})
$$
*The shares to cpu.weight conversion in ConvertCPUSharesToCgroupV2Value, also documented in crun's manual. 256 shares give 35 and 768 give 80.*

**Animation: How a busy core is split between requests of 250m and 750m**
1. What a strictly proportional mapping would give: 25% and 75%, the ratio of the requests.
2. What the current conversion gives: weights 35 and 80, so under full contention the sibling cgroups get 30.4% and 69.6%. Computed from the formula; the ratio is close to, not exactly, 1 to 3.
3. The 750m pod goes idle. Weights only divide contended time, so the 250m pod may use the whole core. A request is a floor under contention, not a ceiling: only a limit, cpu.max, caps it.

> **warn:** Do not read exact CPU shares off a pod's requests. The conversion is nonlinear and it has changed between runtime releases, so show and reason about proportions. The [resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) page words it carefully: the CPU request typically defines a weighting, so larger requests get more CPU time under contention.

The memory request has no such translation by default. It is mainly used for scheduling, and it ranks pods for eviction, as below. The same page notes that on cgroup v2 a runtime might use it as a hint for `memory.min` and `memory.low` (the MemoryQoS feature), but nothing in a default node reserves those bytes for the container. The page's own phrase that the kubelet reserves at least the request describes the scheduler's bookkeeping, not a kernel guarantee.

So a container's memory fate is decided by three separate mechanisms, run by two different parties, the kernel and the kubelet, with different symptoms.

**Killer 1: the cgroup OOM killer.** The memory limit is the container's `memory.max` (lesson 3). When usage reaches it and reclaim fails, the kernel kills a process inside that cgroup; `memory.events` counts `max` and then `oom_kill`. If the killed process is the container's pid 1, the container exits and the kubelet restarts it according to `restartPolicy`. The pod stays on its node, and `kubectl describe` shows the documented signature: Last State Terminated, Reason **OOMKilled**, Exit Code **137**, and a growing restart count.

**Killer 2: kubelet eviction.** The kubelet watches the node's [memory.available](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/), capacity minus the working set, and the default hard threshold on Linux is `memory.available<100Mi`. Crossing it makes the kubelet pick pods, set their phase to **Failed** with reason Evicted, and terminate them. Node-pressure eviction ignores PodDisruptionBudgets, and a hard threshold uses a 0 s grace period. The pod is gone, and its controller makes a replacement that may land elsewhere.

Eviction order is not simply BestEffort, then Burstable, then Guaranteed, although that is the usual outcome. The kubelet ranks by three keys: whether usage exceeds the request, then pod priority, then usage minus request. The documentation adds that it does not use the QoS class for this, and the kubelet's comparison function subtracts the request from usage in bytes. Pods using less than their request, which includes every Guaranteed pod within its limit, go last.

**Animation: Eviction ranking: usage minus request, same priority**
1. Node under memory pressure. A requests nothing and uses 300Mi. B requests 1024Mi and uses 1536Mi. C requests 2048Mi and uses 1800Mi. Bars show usage minus request.
2. A and B exceed their requests; C does not, so it ranks last. Among the two with equal priority, B is 512Mi over against A's 300Mi, so the Burstable pod is evicted before the BestEffort one.
3. If evicting B is not enough, A goes next. C is reached only if no candidate exceeding its request is left, and then by priority.

**Killer 3: the node's own OOM killer.** If memory runs out faster than the kubelet reacts, the kernel's global OOM killer chooses, by each process's share of memory plus its `oom_score_adj`. The kubelet sets that adjustment by QoS class: -997 for Guaranteed, 1000 for BestEffort, and for Burstable the formula below. A Burstable container requesting 1Gi on a 16Gi node gets 1000 - 62 = 938; one requesting 4Gi gets 750. Low-QoS containers using a lot of memory relative to their requests die first, and since this is an OOM kill, not an eviction, the kubelet can restart them in place.

$$
\text{oom\_score\_adj}_{\text{Burstable}} = \min\!\left(\max\!\left(2,\; 1000 - \left\lfloor \frac{1000 \cdot \text{memoryRequest}}{\text{machineMemoryCapacity}} \right\rfloor\right),\; 999\right)
$$
*From the node-pressure eviction documentation. The floor is the integer division the kubelet performs.*

What counts as memory decides when each killer fires. The cgroup v2 memory controller charges page cache as well as anonymous memory, and a page belongs to the cgroup that first brought it in. A container that reads a large file therefore looks big. The kubelet's **working set** excludes `inactive_file`, file pages on the inactive list that it assumes are reclaimable: a container using 900Mi with 300Mi of inactive file pages has a working set of 600Mi. The [resource metrics pipeline](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/) reports memory as the working set, which is what `kubectl top` shows.

Utilization alone hides contention, so the kernel also offers [PSI](https://docs.kernel.org/accounting/psi.html), pressure stall information. Each of `cpu.pressure`, `memory.pressure` and `io.pressure` has a *some* line, the share of time at least some tasks were stalled on the resource, and a *full* line, the share when all non-idle tasks were stalled at once, as averages over 10, 60 and 300 s plus a total in microseconds.

```
# reading pressure and kill counters on a cgroup v2 node
cat /proc/pressure/memory           # whole node
# some avg10=0.00 avg60=0.00 avg300=0.00 total=0   (the format in psi.rst)
# full avg10=0.00 avg60=0.00 avg300=0.00 total=0

CG=/sys/fs/cgroup/<the container's cgroup>
cat $CG/cpu.pressure $CG/memory.pressure $CG/io.pressure
cat $CG/memory.events     # low, high, max, oom, oom_kill, oom_group_kill
cat $CG/memory.stat | grep -E '^(anon|file|inactive_file) '
cat $CG/cpu.weight $CG/cpu.max

```
*File names from the cgroup v2 and PSI kernel documentation; the commented lines show the documented format, not a measurement.*

One more knob sits at the CPU end. With the kubelet's default CPU manager policy, `none`, every container floats over the node's CPUs under CFS quota. The [static policy](https://kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/) keeps a shared pool for BestEffort, Burstable and fractional Guaranteed containers, and gives containers that are both in a Guaranteed pod and request an integer number of CPUs exclusive CPUs. It requires a nonzero CPU reservation so the shared pool can never be empty. For latency-sensitive work that suffers from migration or from sharing a core, that is the tool, rather than ever larger limits.

> **key:** A CPU request is a weight under contention; a CPU limit is a quota per period. A memory request schedules and ranks; a memory limit kills inside the cgroup. OOMKilled with exit 137 means the kernel killed it, usually at its own limit, and it restarts in place. Failed with reason Evicted means the node ran short and the kubelet removed the pod.

**Quiz:** Three incidents. (1) A pod shows Restart Count 4 and Last State OOMKilled. (2) A pod is Failed with reason Evicted and a replacement started on another node. (3) dmesg shows the kernel killed a process in a BestEffort pod while the node itself ran out of memory. Which mechanism acted in each?
A. (1) kubelet eviction, (2) cgroup OOM killer, (3) node OOM killer
B. All three are the cgroup OOM killer reported differently
C. (1) cgroup OOM killer at memory.max, (2) kubelet node-pressure eviction, (3) node OOM killer guided by oom_score_adj
D. (1) node OOM killer, (2) kubelet eviction, (3) cgroup OOM killer

*Answer:* C. (1) cgroup OOM killer at memory.max, (2) kubelet node-pressure eviction, (3) node OOM killer guided by oom_score_adj. OOMKilled with restarts on the same node is the kernel enforcing the container's own memory.max. Failed and Evicted is the kubelet reacting to memory.available crossing its threshold, which removes the pod. A kill while the whole node is out of memory is the global OOM killer, and the BestEffort pod's oom_score_adj of 1000 made it the first choice.

**Quiz:** A node's CPUs are saturated. Pod X requests 100m, pod Y requests 1000m, neither has a CPU limit. Using the runtime conversion, roughly what share of the contended CPU does X get?
A. About 9%, from 100 / (100 + 1000)
B. About 15%: shares 102 and 1024 become weights 17 and 100, and 17 / 117 is about 0.15
C. 0%, because a pod without a limit is throttled first
D. 50%, because cgroup weights are ignored without limits

*Answer:* B. About 15%: shares 102 and 1024 become weights 17 and 100, and 17 / 117 is about 0.15. The kubelet converts 100m to 102 shares and 1000m to 1024; the quadratic maps them to cpu.weight 17 and 100. Under contention siblings divide CPU by weight, so X gets about 17 / 117, roughly 15%, more than the 9% a linear mapping would give. Without contention X could use as much as it likes, since there is no cpu.max.

## Lesson 10: Probes, Services and DNS: liveness is not readiness

A scheduled pod is not a working pod. Kubernetes needs two separate answers about a container, and conflating them causes some of the most expensive incidents in this field.

The kubelet runs three kinds of probe.

- A **liveness** probe that fails more times than its tolerance makes the kubelet restart the container.
- A **readiness** probe that fails makes the EndpointSlice controller mark the pod's IP address not ready in the EndpointSlices of every Service that matches it. The container keeps running and keeps being probed, so it can come back. A **Service** is the stable name in front of a set of pods and an **EndpointSlice** is its list of pod addresses; both are built up later in this lesson.
- A **startup** probe runs only at startup. Until it succeeds, liveness and readiness probes do not run at all. If it fails its threshold, the container is killed and restarted.

All three share the same timing fields, and the defaults are where the trouble starts:

- `initialDelaySeconds`: default 0, minimum 0.
- `periodSeconds`: default 10, minimum 1.
- `timeoutSeconds`: default 1, minimum 1.
- `successThreshold`: default 1, and must be 1 for liveness and startup probes.
- `failureThreshold`: default 3, minimum 1.

So a liveness probe tolerates roughly initialDelaySeconds plus failureThreshold x periodSeconds before it restarts the container. The documentation names that quantity directly: if your container usually takes longer than that to start, you need a startup probe. Otherwise the container is killed over and over, and kubectl, the Kubernetes command-line tool, shows the pod's status as CrashLoopBackOff: a crash loop in which each restart waits for a back-off delay that by default starts at 10 seconds and doubles each time, up to five minutes.

**Animation: Probe budgets against a 40 second startup**
1. The app needs 40 s to warm up. Its only probe is liveness with initialDelaySeconds 10, periodSeconds 5 and failureThreshold 3, so the third failure arrives at 10 + 2 x 5 = 20 s. Probes at 10, 15 and 20 s all fail.
2. So the container is killed at 20 s and starts over, and the clock restarts with it. It never reaches second 40. This is the CrashLoopBackOff whose logs show nothing wrong with the application. Simplified: each later restart is also delayed a little longer.
3. Add a startup probe on the same endpoint with periodSeconds 10 and failureThreshold 30, a budget of 300 s. It fails at 0, 10, 20 and 30 s and succeeds at 40. While it has not succeeded, liveness and readiness do not run at all.
4. Only now do the other two begin, and their delays start from the startup success. Readiness (initialDelay 0, period 5) probes at 40, 45, 50, 55; liveness (initialDelay 10, period 5) first probes at 50. Traffic starts at 40 s instead of never.

```
startupProbe:
  httpGet: { path: /healthz, port: 8080 }
  periodSeconds: 10
  failureThreshold: 30    # 30 x 10 = 300 s allowed to start
livenessProbe:
  httpGet: { path: /healthz, port: 8080 }
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 3     # third failure at 10 + 2 x 5 = 20 s
readinessProbe:
  httpGet: { path: /ready, port: 8080 }
  periodSeconds: 5        # /ready may check dependencies; /healthz must not

```
*Startup and liveness deliberately share an endpoint, as the docs suggest, so the slow-start case and the wedged case are judged by the same check with different budgets.*

> **warn:** Three probe mistakes, worst first.
> 
> 1. A **liveness** probe that checks a dependency: the database hiccups, every replica fails liveness, and the kubelet restarts the whole fleet with cold caches.
> 2. A **readiness** probe on a shared dependency: every replica goes NotReady at once, so the Service has no backends, which is worse than degraded.
> 3. **No startup probe** on a slow starter: the container never finishes initializing, and the only symptom is a restart count.

Pod IP addresses are not stable; a rolling update replaces every one of them. A [**Service**](https://kubernetes.io/docs/concepts/services-networking/service/) is the stable name in front of them. The default type, `ClusterIP`, gets a virtual cluster IP: no machine owns that address; instead kube-proxy, a component on every node, programs packet rules that rewrite connections to it toward one ready pod. The Service's `selector` tells a controller which pods belong to it. That controller continuously keeps the Service's **EndpointSlices** in step as pods appear, become ready and disappear.

This is the exact seam where readiness matters: readiness does not slow a pod down or restart it, it marks the pod's address not ready in the EndpointSlices so new connections stop arriving. The rewrite is destination NAT (lesson 5), which picks a backend once per connection, so connections already open to the pod are not cut. Lesson 11 takes the rules apart, and lesson 12 shows what that means for a pod that is shutting down.

Names come from [cluster DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/). A DNS A record maps a name to an IPv4 address and an AAAA record to an IPv6 address. A normal Service gets an A or AAAA record at a name made of the Service name, namespace, `svc` and cluster domain, as in `my-svc.my-namespace.svc.cluster-domain.example`, resolving to its cluster IP. A **headless** Service, one with no cluster IP, gets records at the same kind of name that resolve to the set of IPs of all the pods it selects, which is how clients that must address individual replicas (shards, a stateful database) find them. Named ports additionally get SRV (service) records, which give a port number and a target host name, named by the port name and protocol, each with a leading underscore, then the Service's name: `_port-name._port-protocol.my-svc.my-namespace.svc.cluster-domain.example`.

Inside a pod the resolver's search list, the domain suffixes it tries appending to a short name, makes short forms work: `my-svc` from the same namespace, `my-svc.my-namespace` from another.

**Animation: From a DNS name to a ready pod, and back out again**
1. Discovery is DNS. A normal Service has an A record at my-svc.my-namespace.svc.cluster-domain.example that resolves to its stable cluster IP, not to any pod.
2. The client connects to that virtual IP. The node's proxy rewrites the connection to one pod IP and port drawn from the endpoints the Service's EndpointSlices mark as ready.
3. Backend A's readiness probe starts failing. The EndpointSlice controller marks its IP not ready in every Service that selects it. Nothing kills the container: it keeps running and keeps being probed.
4. New connections now reach only pods still in the slices. Backend A is skipped while it recovers, and rejoins the moment readiness passes again. A liveness failure would instead have restarted it.

**Quiz:** An application takes 40 s to warm its caches. Its only probe is a liveness probe with initialDelaySeconds 10, periodSeconds 5 and failureThreshold 3. What do you observe?
A. The pod becomes Ready at 40 s, because liveness failures only affect traffic
B. The container is restarted at about 20 s and keeps restarting, because the third failure arrives at 10 + 2 x 5 = 20 s
C. The pod stays Pending until the probe succeeds
D. Nothing: the kubelet waits for a first success before it starts counting failures

*Answer:* B. The container is restarted at about 20 s and keeps restarting, because the third failure arrives at 10 + 2 x 5 = 20 s. Probes at 10, 15 and 20 seconds all fail, which reaches failureThreshold, so the kubelet restarts the container and the clock starts over. The fix is a startup probe on the same endpoint: periodSeconds 10 with failureThreshold 30 allows 300 s, succeeds at 40 s, and only then lets liveness and readiness begin.

**Quiz:** Every replica of a service uses one endpoint for both liveness and readiness, and that endpoint returns HTTP 503 (Service Unavailable) while the database is unreachable. The database restarts for 90 seconds. What happens?
A. Only readiness is affected, so traffic pauses and then resumes
B. The Service keeps routing, because liveness does not touch EndpointSlices
C. The scheduler moves the pods to other nodes
D. Every replica fails liveness and is restarted together, so recovery is delayed by cold starts on top of the database outage

*Answer:* D. Every replica fails liveness and is restarted together, so recovery is delayed by cold starts on top of the database outage. A liveness failure restarts the container; a readiness failure only removes it from the EndpointSlices. Because one shared endpoint drives both, a dependency outage triggers both everywhere at once: the fleet goes NotReady and is also restarted, so every replica returns cold. Liveness should test only the process; readiness may fail for a dependency only this pod needs, but a shared database outage is better handled in the app, by degrading or returning errors, than by pulling every replica out of the Service.

## Lesson 11: Pod networking and how a Service routes: CNI, kube-proxy, Gateway

A pod on node-1 runs `curl http://10.244.2.7:8080`, the IP of a pod on node-2, and it simply works: no published port, no NAT rule naming either pod. Lesson 5 needed a DNAT rule for every port a container exposed. Kubernetes asks for something stronger, and this lesson shows who provides it and what a Service's virtual IP really is.

The [Kubernetes network model](https://kubernetes.io/docs/concepts/services-networking/) has three rules. Each pod gets its own unique cluster-wide IP address. A pod has its own private network namespace, shared by all its containers, which is the sandbox from lesson 4. And all pods can communicate with all other pods, on the same node or not, directly, without proxies or address translation.

Kubernetes does not implement that model itself. The CRI runtime sets up the pod's network namespace, and most runtimes on Linux call a **CNI** plugin to give it an interface ([CNI specification](https://github.com/containernetworking/cni/blob/main/SPEC.md)). CNI is deliberately small: the runtime executes a plugin binary, passes the operation and the target in environment variables (`CNI_COMMAND` is one of ADD, DEL, CHECK, STATUS, GC or VERSION, `CNI_NETNS` names the namespace, `CNI_IFNAME` the interface), and supplies the network configuration as JSON on stdin. The plugin answers with a JSON result on stdout. ADD creates or adjusts the interface; DEL undoes it and must succeed when called repeatedly, because cleanup is best effort.

```
# what a CRI runtime does to wire up a new pod sandbox.
# CNI is a plugin binary, parameters in environment variables,
# the network configuration as JSON on stdin, the result as JSON on stdout.
CNI_COMMAND=ADD \
CNI_CONTAINERID=3f9a... \
CNI_NETNS=/var/run/netns/cni-3f9a... \
CNI_IFNAME=eth0 \
CNI_PATH=/opt/cni/bin \
/opt/cni/bin/bridge < pod-net.conf      # prints the interfaces and IPs it set up

# pod-net.conf, shortened from the example in the CNI spec
{ "cniVersion": "1.1.0", "name": "podnet",
  "type": "bridge", "bridge": "cni0",
  "ipam": { "type": "host-local", "subnet": "10.244.1.0/24" } }

# when the pod is deleted: the same call with CNI_COMMAND=DEL.
# DEL must succeed even if it is repeated or the interface is already gone.

```
*Variable names, operations and the configuration shape come from the CNI specification; the IDs are placeholders.*

The plugin's real job is the cross-node path, and there are two families. An **overlay** wraps each pod-to-pod packet in another packet addressed node to node. VXLAN, which the Linux kernel implements as a tunnel device, carries Ethernet frames inside UDP and gives each virtual network a 24-bit identifier ([kernel VXLAN docs](https://docs.kernel.org/networking/vxlan.html)). It works on any network that connects the nodes, at the cost of extra headers per packet.

A **routed** design instead installs a route per node: the subnet of node-2's pods via node-2's IP. Flannel's [backends](https://github.com/flannel-io/flannel/blob/master/Documentation/backends.md) show the trade: VXLAN is the recommended default, while host-gw creates IP routes to subnets via remote machine IPs, performs better, and requires direct layer 2 connectivity between hosts, which cloud networks often do not offer.

**Animation: Pod to pod across nodes: overlay or routes**
1. Each node owns a pod subnet; the CNI plugin gave every pod a veth into a bridge, as in lesson 5, but with addresses unique across the cluster.
2. Same node: A to C crosses node-1's bridge and nothing else. No NAT: C sees A's real pod IP.
3. Overlay: node-1 wraps A's packet for 10.244.2.7 in a UDP packet from 192.0.2.11 to 192.0.2.12. node-2 unwraps it and delivers the original, source address unchanged.
4. Routed: node-1 has a route for 10.244.2.0/24 via 192.0.2.12 and sends the packet as is. Less overhead, but the node network must carry pod addresses.

Lesson 10 introduced a **ClusterIP** Service as a virtual IP that no machine owns. Here is the mechanism ([virtual IPs and service proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)). kube-proxy on every node watches Services and EndpointSlices and programs the node's packet filter. In **iptables** mode, still the default, a rule for the Service's virtual IP and port jumps to per-Service rules, which link to one rule per endpoint, and those redirect traffic with destination NAT to a backend chosen at random by default. The **nftables** mode does the same through the newer kernel API, needs kernel 5.13 or later, and the docs say it will become the default. The **ipvs** mode is deprecated.

That is lesson 5's DNAT, generated automatically from the API.

**Animation: Connections, not packets, are load balanced**
1. The client opens a connection to the Service's virtual IP. The per-endpoint rules pick backend 1 at random and DNAT the first packet to its pod IP.
2. Every later packet of that connection follows the recorded translation. The rules are not consulted again for it.
3. Backend 2 becomes ready and joins the EndpointSlice; kube-proxy adds a rule. The existing connection is untouched, so all of its requests still reach backend 1.
4. Only a new connection is balanced again and may pick backend 2. A client holding one long-lived connection never spreads its load.

The consequences follow from the DNAT rule in iptables-extensions(8): once a destination is chosen, all future packets in that connection are rewritten the same way. Readiness and EndpointSlice updates change the rules, so they stop *new* connections from reaching a pod, but they do not move or cut existing ones. That is why lesson 10 said readiness stops new connections, and why lesson 12 must deal with connections still open to a pod that is shutting down.

It also explains a classic surprise. HTTP/2 and gRPC clients multiplex many requests over one long-lived connection ([Kubernetes blog](https://kubernetes.io/blog/2018/11/07/grpc-load-balancing-on-kubernetes-without-tears/)), so scaling a backend from 2 to 10 replicas can leave the new 8 idle. The fixes move the balancing above the connection: a client that resolves a headless Service (lesson 10) and balances across pod IPs itself, a layer 7 proxy, or connections that are periodically re-established.

**Predict:** A gRPC frontend holds one connection to a ClusterIP Service backed by 2 pods. An autoscaler (the HPA, lesson 14) scales the backend to 6 pods, but CPU stays pinned on the original 2 and the 4 new pods are idle. Nothing is misconfigured. Why?

*Answer:* kube-proxy balances when a connection is created, by picking an endpoint for its first packet and recording the translation. The frontend created its connection while only 2 pods existed and keeps reusing it, so every request goes where that connection went. The new pods are in the EndpointSlice and would receive *new* connections, but none are being made.

Adding replicas cannot help until the client opens more connections or balances per request, for example by resolving the headless Service's pod IPs and spreading requests itself.

Traffic from outside enters in layers. A **NodePort** Service exposes the Service on every node's IP at a static port, allocated by default from 30000 to 32767. A **LoadBalancer** Service asks the cloud provider for an external load balancer. For HTTP, **Ingress** routes by host and path, but the [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) page now says the API is frozen and recommends the [Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/) instead. Gateway is role-oriented: an infrastructure provider defines a **GatewayClass**, a cluster operator runs a **Gateway**, and application teams attach **HTTPRoute** or **GRPCRoute** objects that map requests to Services, with header matching and traffic weighting built in.

All of these sit on top of the pod network model, which is open by default. **NetworkPolicy** is the built-in API for restricting traffic, and it is implemented by the network plugin, so a policy has no effect on a plugin that does not enforce it. Writing policies is taught in container-kubernetes-security.

> **key:** A CNI plugin gives every pod a routable IP, by overlay or by routes. A Service is a set of DNAT rules that kube-proxy generates from EndpointSlices, so it balances connections, not requests, and endpoint changes affect only new connections. Ingress and the Gateway API are HTTP routing layers above that.

**Quiz:** Your nodes sit in different subnets of a cloud network that delivers only packets addressed to node IPs and has no route for pod subnets. Which way of carrying pod-to-pod traffic works without changing that network, and at what cost?
A. An overlay such as VXLAN: pod packets ride inside UDP packets between node addresses, at the cost of extra headers on every packet
B. A routed design such as host-gw, because sending packets as is adds no overhead
C. Either one, because the CNI plugin hides the difference from the network
D. Neither: pods on different nodes must reach each other through NAT on each node

*Answer:* A. An overlay such as VXLAN: pod packets ride inside UDP packets between node addresses, at the cost of extra headers on every packet. A routed design sends pod packets unchanged, so the network between nodes must carry pod addresses, and flannel's host-gw also needs direct layer 2 connectivity between hosts. An overlay needs only node-to-node reachability, because the outer packet is addressed node to node. NAT between pods would break the network model.

**Quiz:** Which statement about the pod network is required by the Kubernetes network model?
A. Pods on different nodes reach each other through NAT on each node
B. All pods can reach each other directly without NAT, each with a cluster-unique IP
C. Each container in a pod gets its own IP address
D. Pod traffic must be encapsulated in VXLAN

*Answer:* B. All pods can reach each other directly without NAT, each with a cluster-unique IP. The model requires a unique IP per pod and direct pod-to-pod communication without proxies or address translation. Containers in one pod share the pod's network namespace and therefore one IP. Encapsulation is one way a plugin can meet the model, and routing is another; the model does not choose.

## Lesson 12: Pod lifecycle: init containers, sidecars, shutdown and disruptions

A Deployment rolls out a new version, every new pod passes readiness, and the error dashboard still shows a burst of HTTP 502s during the rollout. Lesson 6 explained how new pods come up. This lesson is about how old pods go away, which is where those errors come from, and about the other ways pods are removed: drains, evictions and voluntary disruptions.

First the vocabulary from the [pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) page. A pod's **phase** is one of Pending, Running (bound, containers created, at least one running), Succeeded, Failed or Unknown (the node cannot be reached). Each container separately is **Waiting**, **Running** or **Terminated**, and a Terminated container records a reason, an exit code and start and finish times.

Pods can run containers before the main ones. **Init containers** run one at a time, in order, and each must complete successfully before the next starts; the app containers start only after all of them. That suits one-off preparation such as a schema migration.

A **native sidecar** is an init container with `restartPolicy: Always` ([sidecar containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/), stable since v1.33). It starts in its place in the init order, but the kubelet moves on to the next init container once the sidecar has started rather than finished, and it keeps running for the pod's whole life. If it has a readiness probe, that counts toward the pod's readiness. On termination the kubelet waits for the main containers to stop, then stops sidecars in the reverse of their order in the spec, so a log shipper outlives the app it serves.

```
# a pod template using every lifecycle field in this lesson
spec:
  terminationGracePeriodSeconds: 30        # the default, shown for clarity
  initContainers:
  - name: migrate                          # runs to completion, in order
    image: registry.example/app:2.4
    command: ["/app/migrate", "--to=latest"]
  - name: log-shipper                      # a native sidecar:
    image: registry.example/shipper:1.9    # an init container that
    restartPolicy: Always                  # keeps running
  containers:
  - name: app
    image: registry.example/app:2.4
    lifecycle:
      preStop:
        sleep: { seconds: 5 }              # let endpoint removal propagate
    readinessProbe:
      httpGet: { path: /ready, port: 8080 }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: app-pdb }
spec:
  minAvailable: 2                          # or maxUnavailable: 1
  selector: { matchLabels: { app: app } }

```
*Field names from the Kubernetes docs on init containers, sidecar containers, lifecycle hooks and disruption budgets; images are placeholders.*

Now the shutdown. The [pod termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/) flow, for a delete with the default 30 s grace period:

1. The API server records the pod as terminating with its deadline; kubectl shows Terminating.
2. The kubelet sees it and runs any **preStop** hook. The grace period countdown has already started, so the hook's time comes out of the 30 s ([lifecycle hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)).
3. The runtime sends **SIGTERM** to process 1 in each container, or the image's STOPSIGNAL if it sets one.
4. **At the same time**, the control plane marks the pod's endpoints as terminating, which makes them not ready, and kube-proxy on every node updates its rules.
5. When the grace period expires, remaining processes get **SIGKILL** and the pod object is removed.

Step 4 runs in parallel with steps 2 and 3, and nothing makes the app wait for it.

**Animation: Why an instant exit drops connections, and what preStop buys**
1. Simplified model with one assumed number: other nodes' kube-proxy rules stop sending to this pod 2 s after the delete. Real delay depends on cluster size and load. The app exits 0.3 s after SIGTERM.
2. From 0.3 s to 2 s, other nodes still DNAT new connections to this pod's IP, but nothing is listening: each one fails, which a proxy in front reports as 502. The app did nothing wrong except leave first.
3. With a 5 s preStop sleep, SIGTERM arrives only at 5 s. By then every node's rules exclude the pod, so no new connection reaches it, and the app finishes in-flight work and exits at about 5.3 s.
4. The cost is 5 s of extra shutdown per pod, well inside the 30 s grace period that already counts the hook. Without the sleep the same app needs no code change to lose requests.

**Predict:** An app runs as pid 1 in its container and never installs a SIGTERM handler. The pod has the default grace period and no preStop hook. What happens when the pod is deleted, and what does the rollout feel like?

*Answer:* Lesson 1's rule decides it: inside a pid namespace, init receives only signals it has a handler for, so the SIGTERM is simply dropped. The app keeps running until the **30 s** grace period ends, then the runtime sends SIGKILL, which cannot be ignored.

Every old pod therefore takes 30 s to die, which slows each step of a rolling update, and the app never gets a chance to finish requests or close connections cleanly. The fixes are a SIGTERM handler, or a small init process as pid 1 that forwards signals.

Rollouts are one way pods disappear. The [disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) page sorts the rest. **Involuntary** disruptions are failures nobody chose: hardware failure, a deleted VM, a kernel panic, a network partition, or eviction because the node ran out of resources. **Voluntary** ones are deliberate: deleting a Deployment or a pod, updating a template, and above all draining a node for maintenance or scale-down.

A **PodDisruptionBudget** limits how many pods of an application voluntary disruptions may take down at once, with `minAvailable` or `maxUnavailable`. It works only through the [Eviction API](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/): `kubectl drain` evicts each pod, the API server answers 429 Too Many Requests when an eviction would break a budget, and drain retries until it succeeds or times out. Deleting pods directly bypasses budgets. Involuntary disruptions cannot be prevented by a budget but do count against it, and rolling updates are not limited by it.

**Animation: Draining two nodes under minAvailable 2 (the docs' example)**
1. Three replicas, one per node, and a PDB requiring at least 2 available. pod-d and pod-e do not exist yet.
2. Drain node-1: evicting pod-a leaves 2 available, so it is allowed. The Deployment creates pod-d, which lands on node-2 because node-1 is cordoned.
3. Until pod-d is Ready only 2 pods are available, so draining node-2 or node-3 now would block. Once pod-d is Ready there are 3 again.
4. Drain node-2: evicting pod-b is allowed, but evicting pod-d is refused with 429, because that would leave only pod-c. The replacement pod-e has no node with room and stays Pending.
5. The drain is stuck by design: the budget is protecting the service. Adding a node lets pod-e schedule and become Ready, after which pod-d can be evicted and the drain completes.

Two more workload kinds complete the set. A **Job** runs one or more pods to carry out a task and then stop; its controller creates the pods and marks the Job finished when the work is done ([controllers](https://kubernetes.io/docs/concepts/architecture/controller/)). A **DaemonSet** ensures that all, or some, nodes run a copy of a pod, adding one as nodes join ([DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)); node agents such as log collectors and CNI plugins run this way. Recall from lesson 8 that DaemonSet pods tolerate the not-ready and unreachable taints with no time limit, so node problems never evict them.

> **warn:** Rollout 502 checklist. Does the app handle SIGTERM by finishing in-flight requests? Does a short preStop sleep cover the time endpoint removal takes to reach every node? Is the grace period longer than the sleep plus the drain? Is there a PDB, so a drain cannot take every replica at once?

**Quiz:** A service's pods handle SIGTERM correctly: they stop accepting, finish in-flight requests, and exit in under a second. Rollouts still produce a short burst of 502s from the load balancer. Which addition most directly removes them?
A. Raise terminationGracePeriodSeconds from 30 to 120
B. A liveness probe that fails during shutdown
C. Setting maxUnavailable to 0 in a PodDisruptionBudget
D. A preStop sleep of a few seconds, so the pod keeps serving until endpoint removal has propagated

*Answer:* D. A preStop sleep of a few seconds, so the pod keeps serving until endpoint removal has propagated. Endpoint removal and SIGTERM start together. A fast-exiting pod leaves before every node has stopped routing new connections to it, and those connections fail. A preStop sleep delays SIGTERM until the rules have caught up. A longer grace period alone changes nothing because the app exits early anyway, liveness only restarts containers, and PDBs do not limit rolling updates.

**Quiz:** A 3-replica database has a PDB with minAvailable 3. An administrator runs kubectl drain on a node hosting one replica. What happens?
A. The pod is deleted, because drain uses delete rather than eviction
B. Drain keeps retrying: every eviction would violate the budget, so it blocks until timeout or until the budget changes
C. The PDB is ignored for drains and applies only to the scheduler
D. The replica is moved live to another node without stopping

*Answer:* B. Drain keeps retrying: every eviction would violate the budget, so it blocks until timeout or until the budget changes. drain calls the Eviction API, which refuses with 429 whenever an eviction would leave fewer than minAvailable pods, and drain retries until a configurable timeout. With minAvailable equal to the replica count no voluntary eviction can ever succeed, which is a classic way to make nodes impossible to drain. Kubernetes never live-migrates pods.

## Lesson 13: State in a disposable world: volumes, PersistentVolumes, StatefulSets

Write a file inside a running container, then make the container crash. When the kubelet restarts it, the file is gone. Lesson 2 explains why: a container's writes land in the overlay's thin upper layer, and a fresh container gets a fresh upper layer. The [volumes](https://kubernetes.io/docs/concepts/storage/volumes/) page states it directly: after a crash the kubelet restarts the container with a clean state. Anything that must outlive a container has to live in a **volume**, a directory mounted into the container whose lifetime and backing are set by its type.

Some volumes share the pod's lifetime. **emptyDir** is empty scratch space created when the pod is assigned to a node and deleted when the pod leaves that node; it survives container restarts, so containers in the pod can share files through it. With `medium: Memory` it is a RAM-backed tmpfs whose pages count as container memory use, which lesson 9's memory limit then applies to. **configMap**, **secret** and **projected** volumes mount configuration data read-only.

**hostPath** mounts a path from the node itself. The [volume types](https://kubernetes.io/docs/reference/storage/volume-types/) reference warns that it presents many security risks: host files can expose privileged credentials, such as the kubelet's, or privileged APIs, such as the container runtime socket, that enable container escape. container-kubernetes-security covers those escapes.

Durable storage uses two objects ([persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)). A **PersistentVolume** (PV) is a piece of storage with a lifecycle independent of any pod. A **PersistentVolumeClaim** (PVC) is a user's request for storage of a size and access mode, the way a pod requests CPU. A **StorageClass** lets PVs be created on demand: a claim naming the class triggers its provisioner, today normally a **CSI** (Container Storage Interface) driver, the plugin type the docs recommend.

Access modes describe *nodes*, which surprises people. **ReadWriteOnce**: read-write by a single node, though several pods on that node may use it. **ReadOnlyMany**: read-only by many nodes. **ReadWriteMany**: read-write by many nodes. **ReadWriteOncePod**: read-write by a single pod in the whole cluster. When a claim is released, the **reclaim policy** decides: **Delete** removes the PV and its backing storage and is what dynamically provisioned volumes inherit by default, **Retain** keeps the data for manual cleanup, and Recycle is deprecated.

```
# dynamic provisioning of a zonal disk
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata: { name: fast-zonal }
provisioner: ebs.csi.example.com         # a CSI driver's name (placeholder)
reclaimPolicy: Delete                    # the default for dynamic volumes
volumeBindingMode: WaitForFirstConsumer  # provision where the pod lands
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: data }
spec:
  storageClassName: fast-zonal
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 20Gi } }
---
# in a pod: mount the claim, plus scratch space that dies with the pod
  volumes:
  - name: data
    persistentVolumeClaim: { claimName: data }
  - name: scratch
    emptyDir: {}                          # medium: Memory would use tmpfs

```
*Fields from the Kubernetes StorageClass, PersistentVolume and volumes documentation; the provisioner name is a placeholder.*

**Animation: From a claim to a mounted disk**
1. A pod references a claim, and the claim names a class. With WaitForFirstConsumer nothing is provisioned yet: the claim waits for a pod that uses it.
2. The scheduler places the pod first, on a node in zone-b, taking the pod's resources, selectors, affinity and taints into account.
3. Only now does the CSI driver create a disk, in zone-b where the pod landed, and a PV for it, which is bound to the claim.
4. The node attaches and mounts the disk, and the container sees it at its mount path. Container restarts reuse the same mount; the data is on the disk, not in the overlay.

The binding mode matters because many disks are zonal. With the default, **Immediate**, a PV is bound or provisioned as soon as the claim exists, without knowing the pod's scheduling requirements, and the [StorageClass](https://kubernetes.io/docs/concepts/storage/storage-classes/) page warns this may result in unschedulable pods. **WaitForFirstConsumer** delays binding and provisioning until a pod using the claim is created, then follows the pod's resource requirements, node selectors, affinity and tolerations.

After binding, the scheduler enforces the disk's location: the default **VolumeZone** plugin filters out nodes whose zone does not match the volume, and **VolumeBinding** checks that the claims can be bound (lesson 8's plugin list).

**Predict:** A pod using a ReadWriteOnce claim on a zonal disk in zone-b is evicted. Its replacement stays Pending even though zone-a and zone-c have plenty of free nodes. Why, and what would let it schedule?

*Answer:* The claim is already bound to a PV whose disk lives in zone-b. The disk cannot follow the pod, so the volume zone filter rejects every node outside zone-b, and if zone-b has no node with room the pod waits. WaitForFirstConsumer does not help: it chose the zone at first provisioning, and that choice is now fixed.

It schedules when zone-b has capacity again, from a freed node or a node autoscaler that adds one in zone-b. Moving the data to another zone means a snapshot or a copy, not a scheduling change.

A Deployment's pods are interchangeable; a database's replicas are not. A [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) gives each pod a sticky identity. Pods get ordinals 0 to N-1 and names made of the set's name, a dash and the ordinal (`db-0`, `db-1`, `db-2`). With a **headless Service** (lesson 10), each pod gets a DNS name of its own, the pod name followed by the Service's domain, such as `db-1.db.prod.svc.cluster.local`. Pods are created in order from 0 and each waits for its predecessors to be Running and Ready; they are terminated in reverse order.

`volumeClaimTemplates` gives each pod its own PVC, named after the template and the pod (the [StatefulSet tutorial](https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/)'s example is `www-web-0`). When a pod is rescheduled, it mounts the volumes of *its* claims, and by default the claims are kept when pods or the StatefulSet are deleted; `persistentVolumeClaimRetentionPolicy` can change that.

```
# three replicas, three disks, three DNS names
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: db }
spec:
  serviceName: db              # a headless Service (clusterIP: None)
  replicas: 3
  selector: { matchLabels: { app: db } }
  template:
    metadata: { labels: { app: db } }
    spec:
      containers:
      - name: db
        image: registry.example/db:16
        volumeMounts: [ { name: data, mountPath: /var/lib/db } ]
  volumeClaimTemplates:        # one PVC per pod: data-db-0, data-db-1, ...
  - metadata: { name: data }
    spec:
      accessModes: [ReadWriteOnce]
      storageClassName: fast-zonal
      resources: { requests: { storage: 20Gi } }

```
*A StatefulSet and its claim template, following the fields in the StatefulSet documentation.*

**Animation: db-1 dies and comes back as itself**
1. Three pods, each with its own claim from the template and its own DNS name through the headless Service.
2. node-b's machine is deleted, so its Node object goes and db-1 is removed (on a merely unreachable node it would stay Terminating). Its claim, data-db-1, is not deleted: the default retention policy keeps claims when pods go away.
3. The controller recreates a pod with the same name, db-1, which binds to the same claim. If the disk is zonal, the scheduler must place it in that zone, here on a new node-d.
4. db-1 mounts data-db-1 and resumes with its old data and its old DNS name, so clients and peers that address db-1 find it again.

> **key:** Container files die with the container; emptyDir dies with the pod; a PersistentVolume outlives both. A claim asks for size and access mode, a StorageClass provisions, and WaitForFirstConsumer lets the pod's placement pick the disk's zone. A StatefulSet adds stable names, ordered rollout and one claim per replica.

**Quiz:** Two pods of a Deployment mount the same ReadWriteOnce claim. Both run fine on node-a. After a rollout one replacement lands on node-b and fails to start its volume. Why did it work before?
A. ReadWriteOnce means one pod, and the first deployment broke the rule silently
B. The volume was read-only, so sharing was allowed
C. ReadWriteOnce limits the volume to a single node, and several pods on that node may use it
D. ReadWriteOnce allows two nodes but not three

*Answer:* C. ReadWriteOnce limits the volume to a single node, and several pods on that node may use it. Access modes are about nodes. ReadWriteOnce lets one node mount the volume read-write, and the docs note that multiple pods on that node can still use it. Once a pod is on a second node, it cannot attach. If exactly one pod must ever write, use ReadWriteOncePod; if pods on many nodes must write, the storage must support ReadWriteMany.

**Quiz:** A StorageClass for zonal disks uses the default volumeBindingMode. A new pod with a claim stays Pending, and its node affinity requires zone-a. What most likely happened?
A. Immediate binding provisioned the disk as soon as the claim existed, in a zone chosen without the pod's affinity, here not zone-a
B. The CSI driver cannot create disks larger than the node's memory
C. WaitForFirstConsumer delayed the disk forever because the pod had affinity
D. Claims cannot be used by pods with node affinity

*Answer:* A. Immediate binding provisioned the disk as soon as the claim existed, in a zone chosen without the pod's affinity, here not zone-a. The default mode is Immediate, which binds or provisions without knowing the pod's scheduling requirements. A disk created outside zone-a can only be used by nodes in its own zone, which the pod's affinity forbids, so no node passes filtering. WaitForFirstConsumer exists to prevent exactly this by provisioning after the pod's constraints are known.

## Lesson 14: Autoscaling and GPU scheduling: two control loops

A replica count is a guess. A **HorizontalPodAutoscaler** (HPA; horizontal because it changes the number of pods, not the size of each) turns it into a control loop: read a metric, compare it to a target, write a new replica count through the workload's `scale` subresource, a standard endpoint that reads and writes only a workload's replica count. That is why the same object works for Deployments and StatefulSets (the workload kind for pods that need stable names and their own storage, lesson 13).

The loop is not continuous. It runs on an interval set by the `--horizontal-pod-autoscaler-sync-period` flag on the controller manager, the process that runs Kubernetes' built-in controllers, 15 seconds by default. Everything the autoscaler does is therefore quantized to that tick.

The core of the algorithm is a single ratio.

$$
\text{desiredReplicas} = \left\lceil \text{currentReplicas} \times \frac{\text{currentMetricValue}}{\text{desiredMetricValue}} \right\rceil
$$
*Straight from the autoscaling documentation. For a CPU target given as a utilization percentage, the current value is each pod's usage expressed as a percentage of its CPU request, averaged across the pods.*

Work an example. Four replicas, each container requesting 500m CPU, with a target average utilization of 50%, which is 250m per pod. The pods are averaging 400m.

The ratio is 400 / 250 = 1.6, so the desired count is the ceiling of 4 x 1.6 = 6.4, which is 7. The controller skips scaling when the ratio is close enough to 1.0, within a tolerance of 0.1 by default, and 1.6 is far outside it.

Now check that 7 is stable. If total demand stays at 4 x 400 = 1600m, each of 7 pods averages 1600 / 7 = 228.57m, a ratio of 0.914. That is 0.086 away from 1.0, inside the tolerance, so the loop stops. Six replicas would have been stable too (ratio 1.067). The tolerance is exactly what stops the autoscaler hunting between them every 15 seconds.

Where does the current metric value come from? For CPU and memory, from the [resource metrics pipeline](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/). cAdvisor, inside the kubelet, reads each container's cgroup files. **metrics-server** queries every node's kubelet over HTTP and serves the results through the Metrics API, `metrics.k8s.io`, the same data `kubectl top` shows. Its [README](https://github.com/kubernetes-sigs/metrics-server) says it collects every 15 seconds and is meant only for autoscaling. It is an add-on: without it, a CPU-based HPA has nothing to read.

Other metrics arrive through two more APIs, `custom.metrics.k8s.io` for metrics attached to Kubernetes objects and `external.metrics.k8s.io` for metrics from outside the cluster, each served by an adapter you install.

**Animation: Where the HPA's replica count comes from**
1. At 4 replicas with a 250m target, an average of 400m per pod gives a ratio of 1.6, and the ceiling of 4 x 1.6 = 6.4 is 7 replicas. The curve is a staircase because of that ceiling.
2. Recompute at 7 replicas. If total demand is unchanged, each pod now averages 1600 / 7 = 228.57m, a ratio of 0.914. That is 0.086 from 1.0, inside the default tolerance of 0.1, so the loop stops here.
3. Lower the target to 200m and the same measurement demands more replicas everywhere. The target, not the load, is what sets the fleet size, and halving it roughly doubles the bill.

Scaling down is deliberately slower than scaling up. The scale-down stabilization window, set by the `stabilizationWindowSeconds` field under `behavior.scaleDown`, 300 seconds by default, makes the controller look back over the desired counts it computed in the last five minutes and take the highest one. That is a rolling maximum, and its purpose is to stop the autoscaler deleting pods it will have to recreate moments later.

Scaling up has limits too. The default `behavior.scaleUp` has no stabilization window, so the controller acts on the newest recommendation, but two policies cap each 15 s period: add at most 100% of the current replicas, or 4 pods, whichever allows more (`selectPolicy: Max`). From 4 replicas that allows up to 8, so the jump to 7 above happens in one step; from 1 replica the first step can reach only 5.

Horizontal scaling changes the count. Vertical scaling changes each pod's requests, and the [VerticalPodAutoscaler](https://kubernetes.io/docs/concepts/workloads/autoscaling/) does it automatically but is an add-on, not part of Kubernetes by default. In-place resizing of a running pod's CPU and memory is stable since v1.35.

> **warn:** A CPU utilization target is a percentage of the CPU **request**, not of the node or the limit. If a container has no relevant request, the docs say pod CPU utilization is undefined and the autoscaler takes no action for that metric, so the HPA quietly does nothing.
> 
> Because the metric is per pod, the HPA can only fix a shortage of pods. If each pod is already throttled by its own `cpu.max`, adding replicas treats the symptom; raising the limit treats the cause.

Both loops assume nodes have room. When they do not, new pods stay Pending, and that is the trigger for [node autoscaling](https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/). Cluster Autoscaler and Karpenter, the two node autoscalers sponsored by SIG Autoscaling, provision nodes for unschedulable pods, taking their requests and scheduling constraints into account, and **consolidate** underutilized nodes by removing them. Both decisions use pod *requests*, not real usage, which is one more reason requests should be honest.

Removing a node evicts its pods, so budgets matter: the Cluster Autoscaler [FAQ](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md) lists pods whose PodDisruptionBudget is too restrictive among the things that block scale-down of a node (lesson 12).

GPUs reach pods through the [**device plugin**](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/) framework, a second control loop with much stricter arithmetic. A vendor's plugin runs on the node, registers with the kubelet over a gRPC `Registration` service (lesson 4), names what it advertises using the `vendor-domain/resourcetype` scheme (`nvidia.com/gpu`, `amd.com/gpu`), and streams its list of healthy devices. The kubelet advertises that count in the node status, and the scheduler filters on it exactly as it filters on CPU and memory.

Three restrictions make GPUs behave unlike CPU, and all three matter:

- Extended resources, the name for any resource beyond the built-in CPU and memory, are **integer only and cannot be overcommitted**. There is no 0.5 of a GPU and no oversubscription by default.
- Devices **cannot be shared between containers**.
- GPUs are specified in `limits`. You may omit `requests` (the limit is copied into it) or set them equal, but you cannot set a request without a limit.

**Animation: GPUs are allocated whole, and not overcommitted**
1. The vendor's device plugin reported 8 healthy devices, so the kubelet advertises nvidia.com/gpu: 8 in the node status. The scheduler then filters on it like any other resource.
2. A training pod asks for 4 in limits. Because extended resources cannot be overcommitted, those 4 devices leave the schedulable pool for the pod's whole lifetime, whether the GPUs are busy or idle.
3. Two more pods take 2 and 1. Seven of eight are allocated, one is free, and no device is shared between containers.
4. A fourth pod requests 2 GPUs. Only 1 is free, requests are integer, and there is no fractional allocation, so the pod stays Pending until a device is released or another node has 2 free.

Whole devices waste small jobs, so there are ways to share. The [NVIDIA device plugin](https://github.com/NVIDIA/k8s-device-plugin) can **time-slice**: configured with 10 replicas per GPU, a node with 8 GPUs advertises 80 `nvidia.com/gpu`, but nothing isolates the workloads that share a GPU, which all see its memory and share one fault domain, so one crash takes down all of them. Its MPS mode instead partitions memory and compute per workload.

**MIG** partitions supported GPUs into up to seven separate GPU instances with dedicated, isolated paths through the memory system ([MIG user guide](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/introduction.html)); with the plugin's mixed strategy, each profile is its own resource such as `nvidia.com/mig-1g.5gb`. **Dynamic Resource Allocation**, stable since v1.34, replaces counts with claims: drivers publish ResourceSlices, admins define DeviceClasses, and pods use ResourceClaims, which filter devices by attribute and can be shared ([DRA](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/)).

**Quiz:** A Deployment runs 4 replicas, each container requesting 500m CPU. The HPA targets 50% average utilization and the pods average 400m. What does the controller write, and does it keep scaling?
A. 6 now, then 7 on the next tick
B. 8, doubling because utilization is 80%
C. 7, and it stops: at 7 replicas the ratio is 0.914, inside the default 0.1 tolerance
D. 5, because the controller adds at most one replica per period

*Answer:* C. 7, and it stops: at 7 replicas the ratio is 0.914, inside the default 0.1 tolerance. The target per pod is 50% of the 500m request, so 250m. The ratio is 400 / 250 = 1.6 and the ceiling of 4 x 1.6 = 6.4 is 7. If total demand is unchanged, 7 pods average 1600 / 7 = 228.57m, a ratio of 0.914, which is 0.086 from 1.0 and inside the tolerance, so the loop settles. A later scale down would additionally wait out the 300 s stabilization window.

**Quiz:** Two inference pods each need about half of one GPU's memory and compute. You want both on one GPU using plain nvidia.com/gpu requests. What does Kubernetes do?
A. It splits the device, because GPU requests may be fractional like CPU
B. Only one pod gets a device: extended resources are integer and not overcommittable, and devices are not shared between containers
C. It schedules both and lets the driver time-slice them
D. Both pods fail admission

*Answer:* B. Only one pod gets a device: extended resources are integer and not overcommittable, and devices are not shared between containers. Device plugin resources are handed out as whole integer devices that cannot be overcommitted or shared between containers, so two pods asking for 1 need 2 devices and the second waits. Sharing one card needs time-slicing, MPS or MIG, which present it as several devices the plugin advertises so Kubernetes still allocates whole units, or DRA, whose ResourceClaims can be shared.

> **key:** The course in five sentences. A container is a process with namespaced views and cgroup limits, assembled by a runtime from an OCI config. Its image is an ordered stack of content-addressed changesets. Kubernetes stores desired state behind one API, and every component is a level-based loop that watches it. Pods are placed by requests and constraints, capped by cpu.max and memory.max, and reached through DNAT rules. Probes, shutdown hooks, budgets and autoscalers are thin loops on top.

## Lesson 15: Lab: break and fix a workload on a local kind cluster

Every mechanism in this course has a cheap local reproduction, and seeing the event or the cgroup file yourself is what makes the model stick. [kind](https://kind.sigs.k8s.io/) is a tool for running local Kubernetes clusters using Docker containers as nodes, so a laptop with Docker can hold a three node cluster.

This lab is written as commands plus what the documentation says you should see. None of the output below is a measurement. Each step names the lesson that explains it. Do the steps in order on a cluster you can throw away.

**Animation: Seven failures, seven lessons**
1. Step 1: create the cluster and a small app with requests, limits and a Service. Note which worker each pod lands on; you will need it in step 2.
2. Step 2: drive load and read cpu.max and cpu.stat in the container's cgroup on its kind node. The signal is nr_throttled growing almost as fast as nr_periods.
3. Step 3: give a process a memory limit below its needs. The signal is in kubectl describe: Reason OOMKilled, Exit Code 137, restarts on the same node.
4. Step 4: a liveness budget shorter than startup. The signal is a climbing restart count and CrashLoopBackOff; a startup probe fixes it without touching liveness.
5. Step 5: an impossible request, then a taint on every node. The signal is the FailedScheduling event, which names the filter that rejected each node.
6. Step 6: metrics-server plus load. Watch the HPA's replica count against the ratio formula, and the scale-up limits of 100% or 4 pods per 15 s.
7. Step 7: count failed requests during a rollout, then add a preStop sleep and count again. The difference is the endpoint propagation gap.

```
# Needs Docker, kind and kubectl.
cat > kind.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:                     # the three node example from kind's quick start
- role: control-plane
- role: worker
- role: worker
EOF
kind create cluster --config kind.yaml
kubectl get nodes          # expect one control-plane and two workers, Ready

# a small HTTP app with requests and limits, plus a Service in front
kubectl create deployment web --image=registry.k8s.io/hpa-example --replicas=2
kubectl set resources deployment web \
    --requests=cpu=200m,memory=64Mi --limits=cpu=500m,memory=128Mi
kubectl expose deployment web --port=80
kubectl get pods -o wide   # note which worker each pod landed on

```
*Cluster config from kind's quick start; kubectl subcommands as documented. The image is the one used by the HPA walkthrough.*

**Step 2, throttling.** The 500m limit should appear as `50000 100000` in `cpu.max`, from lesson 3's arithmetic. Under load, compare `nr_throttled` with `nr_periods` in `cpu.stat`: a ratio near 1 is the throttling signature. To find the file, ask the runtime inside the kind node for the container's pid, then read that pid's line in `/proc/<pid>/cgroup`, whose cgroup v2 entry has the form `0::path`. Lesson 9's PSI file `cpu.pressure` sits in the same directory.

**Step 3, OOMKilled.** The [memory resources task](https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource/) provides the pod: it tries to allocate 250 MiB under a 100 MiB limit. The documented signature is status OOMKilled, last state terminated with reason OOMKilled and exit code 137, and a restart count that keeps climbing. The pod never moves node; that is the cgroup killer, not eviction.

```
# step 2, throttling (lesson 3): load the app, then read its cgroup on the node
kubectl run load --image=busybox:1.28 --restart=Never -- \
    /bin/sh -c "while true; do wget -q -O- http://web; done"

NODE=$(kubectl get pod -l app=web -o jsonpath='{.items[0].spec.nodeName}')
CID=$(docker exec $NODE crictl ps --name hpa-example -q | head -1)
docker exec $NODE crictl inspect $CID | grep -m1 '"pid"'   # the container's pid
docker exec $NODE cat /proc/<pid>/cgroup        # 0::/path, see cgroups(7)
docker exec $NODE cat /sys/fs/cgroup/<path>/cpu.max /sys/fs/cgroup/<path>/cpu.stat
# expect cpu.max "50000 100000" for the 500m limit, and nr_throttled rising
# against nr_periods while the load runs

# step 3, OOMKilled (lesson 9): the docs' own example, 250M allocated, 100Mi limit
kubectl create namespace mem-example
kubectl apply -f https://k8s.io/examples/pods/resource/memory-request-limit-2.yaml \
    --namespace=mem-example
kubectl get pod memory-demo-2 -n mem-example -w   # STATUS OOMKilled, RESTARTS rising
kubectl describe pod memory-demo-2 -n mem-example # Reason OOMKilled, Exit Code 137

```
*Placeholders in angle brackets are values you read from the previous command. crictl runs inside each kind node.*

**Step 4, CrashLoopBackOff.** With initialDelaySeconds 10, periodSeconds 5 and failureThreshold 3, liveness fails for the third time at 20 s, well before a 40 s startup ends, so lesson 10's quiz predicts the first restart at about 20 s, then back-off delays that start at 10 s and double. Adding a startup probe with a 300 s budget suspends liveness until the app is up.

**Step 5, Pending.** A 64 CPU request cannot fit any kind node, so the scheduler leaves the pod Pending and records a FailedScheduling event naming insufficient CPU. Tainting every node produces the same status for a different reason, an untolerated taint, and the event says so. Read the event before touching anything.

```
# step 4, CrashLoopBackOff (lesson 10): liveness shorter than startup.
# Use a container that sleeps 40 s before serving and a liveness probe with
# initialDelaySeconds 10, periodSeconds 5, failureThreshold 3.
kubectl get pod slow -w      # RESTARTS climbs; STATUS shows CrashLoopBackOff
# fix: add a startupProbe with failureThreshold 30 and periodSeconds 10

# step 5, Pending (lessons 6 and 8)
kubectl run big --image=busybox:1.28 --overrides=\
  '{"spec":{"containers":[{"name":"big","image":"busybox:1.28","command":["sleep","3600"],
    "resources":{"requests":{"cpu":"64"}}}]}}'
kubectl describe pod big     # Events: FailedScheduling, Insufficient cpu
kubectl delete pod big
kubectl taint nodes --all dedicated=lab:NoSchedule   # every node, control plane too
kubectl run tol --image=busybox:1.28 -- sleep 3600
kubectl describe pod tol     # FailedScheduling: untolerated taint
# add a toleration for dedicated=lab:NoSchedule and it schedules

```
*The probe numbers are lesson 10's worked example; the node names are kind's defaults for this config.*

**Step 6, HPA.** metrics-server collects resource metrics every 15 seconds by default and serves the Metrics API that the HPA reads. Then follow the [HPA walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/): autoscale at 50% of the request, start a load generator, and watch the replica count. Check each new count against lesson 14's ratio and its 0.1 tolerance.

**Step 7, rollout errors.** Run a request loop from a pod and restart the Deployment. Then add a 5 s preStop sleep and repeat. Lesson 12 predicts fewer failures the second time; how many you see depends on how fast endpoint changes propagate in your cluster, which is the point of measuring it.

```
# step 6, HPA (lesson 14): install metrics-server, then follow the HPA walkthrough
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
# if metrics-server logs certificate errors, its README's testing-only
# flag --kubelet-insecure-tls disables kubelet certificate verification
kubectl top pods
kubectl autoscale deployment web --cpu=50% --min=1 --max=10
kubectl get hpa web --watch     # compare REPLICAS with ceil(n x current / target)

# step 7, rolling update with and without preStop (lesson 12)
while true; do wget -q -O /dev/null -T 1 http://web || echo FAIL; done   # from a pod
kubectl rollout restart deployment web       # count FAIL lines
# add lifecycle.preStop.sleep.seconds: 5 to the container, repeat, count again

```
*Install command from the metrics-server README; autoscale flags from the HPA walkthrough.*

> **tip:** Clean up with `kind delete cluster`. If a step does not behave as described, that is information too: check the Kubernetes version kind installed, the cgroup version of the node (`stat -fc %T /sys/fs/cgroup` prints cgroup2fs on v2) and the events, and work out which lesson's model your cluster is departing from.

**Quiz:** In step 3, kubectl describe shows Reason OOMKilled and Exit Code 137. Which file in the container's cgroup directory confirms that the kernel, not the kubelet, killed it?
A. memory.events, whose oom_kill counter has increased
B. cpu.stat, whose nr_throttled counts kills
C. memory.max, which is set to 0 after a kill
D. pids.max, which drops when a process dies

*Answer:* A. memory.events, whose oom_kill counter has increased. memory.events counts max (usage about to exceed memory.max), oom and oom_kill (processes killed by an OOM killer) for the cgroup. A rising oom_kill there, with the pod still on the same node, is the cgroup OOM killer. A kubelet eviction would instead fail the pod and leave the counter alone unless the kernel also acted.

**Quiz:** In step 5, after tainting every node, the pod tol is Pending. You remove the taint from kind-worker only. What happens to tol, and why?
A. Nothing until you delete and recreate it, because scheduling decisions are final
B. It is scheduled to kind-worker: the scheduler keeps retrying unschedulable pods, and kind-worker now passes the taint filter
C. It schedules on the control-plane node, because control planes ignore taints
D. It stays Pending because the toleration is still missing

*Answer:* B. It is scheduled to kind-worker: the scheduler keeps retrying unschedulable pods, and kind-worker now passes the taint filter. A Pending pod stays in the scheduler's queue and is retried when the cluster changes. With kind-worker untainted, the TaintToleration filter passes there, so the pod binds to it. Lesson 7's level-based loop is at work: nothing had to remember the earlier failure.

## Sources

- [namespaces(7), Linux manual pages](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [pid_namespaces(7), Linux manual pages](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)
- [cgroups(7), Linux manual pages](https://man7.org/linux/man-pages/man7/cgroups.7.html)
- [Control Group v2, Linux kernel documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Overlay Filesystem, Linux kernel documentation](https://docs.kernel.org/filesystems/overlayfs.html)
- [OCI Image Layer Filesystem Changeset](https://github.com/opencontainers/image-spec/blob/main/layer.md)
- [OCI Image Configuration (DiffID, ChainID, rootfs)](https://github.com/opencontainers/image-spec/blob/main/config.md)
- [OCI Runtime Spec: Linux container configuration](https://github.com/opencontainers/runtime-spec/blob/main/config-linux.md)
- [Kubernetes: resource management for pods and containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes: Pod quality of service classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)
- [Kubernetes: liveness, readiness and startup probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Kubernetes: horizontal pod autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [OCI Runtime Spec: runtime and lifecycle](https://github.com/opencontainers/runtime-spec/blob/main/runtime.md)
- [Kubernetes: Container Runtime Interface (CRI)](https://kubernetes.io/docs/concepts/architecture/cri/)
- [containerd: runtime v2 and shims](https://github.com/containerd/containerd/blob/main/docs/runtime-v2.md)
- [Kubernetes API conventions (level-based behavior, resourceVersion)](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md)
- [Kubernetes: API concepts (list, watch, resourceVersion)](https://kubernetes.io/docs/reference/using-api/api-concepts/)
- [Kubernetes: scheduler configuration, extension points and plugins](https://kubernetes.io/docs/reference/scheduling/config/)
- [Kubernetes: node-pressure eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)
- [Kubernetes: virtual IPs and service proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Container Network Interface (CNI) specification](https://github.com/containernetworking/cni/blob/main/SPEC.md)
- [Kubernetes: pod termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)
- [Kubernetes: persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Indeed Engineering: Unthrottled, how a valid fix becomes a regression](https://engineering.indeedblog.com/blog/2019/12/cpu-throttling-regression-fix/)
