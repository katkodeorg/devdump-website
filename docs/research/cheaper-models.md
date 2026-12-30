# Cheaper models: quantization, distillation and LoRA adapters

Three ways to pay less for a capable model: store weights in fewer bits, train a small student to imitate a big teacher, or keep one base model and swap tiny low-rank adapters per task, thousands at a time.

## The bill: weights, copies and specialization

Token-by-token decoding is usually limited by moving weights (and the KV cache) through GPU memory rather than by arithmetic, and every fine-tuned copy multiplies that bill. The LoRA paper put it concretely: deploying independent fine-tuned instances of GPT-3 175B means storing and serving 175B parameters per task, which it calls prohibitively expensive.

Three families of ideas attack this from different sides. **Quantization** keeps the same model but stores (and often computes) weights in 8, 4 or fewer bits, cutting memory and bandwidth. **Distillation** trains a smaller **student** model to imitate a larger **teacher**, so fewer parameters do the work. **Parameter-efficient fine-tuning** (PEFT) leaves the base model frozen and trains a tiny add-on per task, so one shared base can serve many specializations.

The third family matters most on a managed platform, where many customers want their own customized model but nobody wants a dedicated GPU fleet per customer. That is the path from LoRA to **multi-LoRA serving**, where one GPU batches requests for hundreds or thousands of different adapters.

## Why tiny updates work: from intrinsic dimension to LoRA and QLoRA

The theory behind PEFT starts with **intrinsic dimension**. Li et al. (Duke and Uber AI Labs, 2018) trained networks only inside a random low-dimensional subspace of their parameters and found that many problems are solvable in far fewer dimensions than the parameter count. Aghajanyan, Zettlemoyer and Gupta (Facebook, 2020) applied this to fine-tuning: pretrained language models have very low intrinsic dimension for downstream tasks, so optimizing just 200 parameters projected into the full space reaches 90% of full fine-tuning on MRPC with RoBERTa, and bigger pretrained models have lower intrinsic dimension.

Practical PEFT came first as **adapters** (Houlsby et al., Google, 2019): small bottleneck layers inserted into each transformer block, getting within 0.4% of full fine-tuning on GLUE while training 3.6% of the parameters per task. Adapters, however, add layers and therefore latency at inference.

**LoRA** (Hu et al., Microsoft, 2021) cited both intrinsic dimension papers and hypothesized that the weight *update* during adaptation is low rank. It freezes each weight matrix $W$ and learns $\Delta W = BA$, where $B$ and $A$ are thin matrices of rank $r$. On GPT-3 175B it cut trainable parameters 10,000x and GPU memory 3x versus full fine-tuning with Adam, and because $BA$ can be merged into $W$, it adds no inference latency.

**QLoRA** (Dettmers et al., University of Washington, 2023) combined LoRA with quantization: backpropagate through a frozen 4-bit base model into LoRA adapters. It introduced the 4-bit NormalFloat (NF4) data type, double quantization of the scaling constants, and paged optimizers, and fine-tuned a 65B model on a single 48 GB GPU while matching 16-bit fine-tuning on its benchmarks. **DoRA** (Liu et al., NVIDIA, 2024) splits each weight into magnitude and direction and applies LoRA to the direction, aiming to close the remaining gap to full fine-tuning.

## Fewer bits after training: LLM.int8, GPTQ and AWQ

Post-training quantization (PTQ) compresses a trained model with at most a small calibration set and no retraining. The difficulty for LLMs is **outliers**: a few activation channels with huge magnitudes that wreck a uniform 8-bit grid.

**LLM.int8()** (Dettmers et al., 2022) found that these outlier features emerge systematically in large transformers. It keeps the few outlier dimensions in 16-bit and multiplies more than 99.9% of values in 8-bit, halving inference memory with no reported degradation up to 175B parameters.

**GPTQ** (Frantar et al., IST Austria and ETH Zurich, 2022) went to 3 and 4 bits for weights. It quantizes weights column by column and uses approximate second-order (Hessian) information from calibration data to update the not-yet-quantized weights so they compensate for each rounding error. It quantizes a 175B model in about four GPU hours with negligible accuracy loss, enough to fit it on a single GPU.

**AWQ** (Lin et al., MIT, 2023) took a different view: not all weights matter equally, and the important ones are found by looking at activations, not weights. Protecting about 1% of salient channels greatly reduces error, and AWQ protects them by scaling those channels up before quantization, an equivalent transform that avoids mixed-precision formats and needs no backpropagation. Weight-only 4-bit formats from GPTQ and AWQ became standard ways to ship open models.

Quantization below 4 bits and hardware formats such as FP8 and FP4 are covered in the low-precision thread.

## Distillation: from soft targets to on-policy students

Hinton, Vinyals and Dean (Google, 2015) framed **knowledge distillation**: train the student on the teacher's softened output probabilities (raised temperature), because the relative probabilities of wrong answers carry information that hard labels lose. **DistilBERT** (Sanh et al., Hugging Face, 2019) applied it during pretraining and reported a BERT 40% smaller and 60% faster that keeps 97% of its language understanding.

For generative models, plain distillation trains the student on teacher-written or fixed sequences, then deploys it on its own outputs. That mismatch lets small errors compound. Two 2023 papers fixed it by distilling **on-policy**, on sequences the student itself samples. **MiniLLM** (Gu et al., Tsinghua and Microsoft Research) swapped forward KL for **reverse KL**, which keeps the student from spreading probability over regions the teacher considers unlikely, and optimized it with a policy-gradient method. **GKD** (Agarwal et al., Google DeepMind) trained on self-generated sequences with teacher feedback, allowed other divergences, and noted that this blends naturally with RL fine-tuning.

Distillation is also how many small open models are built today, often from a larger sibling's outputs, and how platforms productize specialization: a provider-side workflow generates teacher responses for a customer's prompts and fine-tunes a smaller student.

## Serving thousands of adapters on one GPU

Merging $BA$ into $W$ makes one adapter free, but a multi-tenant service has many. Merging per request is slow, and keeping a merged copy per adapter brings back the per-task model cost. The answer was to keep the base unmerged and compute $xW + xBA$, batching the shared $xW$ across all requests and the small $xBA$ terms per adapter.

**Punica** (Chen et al., University of Washington and Duke, 2023) wrote the key CUDA kernel, **SGMV** (segmented gather matrix-vector multiplication), which batches requests for different LoRA adapters in one launch so a GPU holds one copy of the base model. It reported 12x higher throughput than serving systems of the time, adding about 2 ms latency per token.

**S-LoRA** (Sheng et al., UC Berkeley and Stanford, 2023) built on an earlier version of Punica's kernels and on paging ideas from vLLM. It keeps all adapters in host memory, fetches the ones in use to the GPU, and introduces **unified paging**: one memory pool for both adapter weights of varying rank and KV cache of varying length, which limits fragmentation. It reported up to 4x throughput over HuggingFace PEFT and vLLM with naive LoRA support, and several orders of magnitude more adapters served.

**LoRAX** (Predibase, open-sourced November 2023) packaged this for production on a fork of Hugging Face's text-generation-inference, credits Punica's SGMV kernel, and adds dynamic per-request adapter loading and heterogeneous continuous batching, so requests for different adapters share a batch. Multi-LoRA support of this kind is now a standard feature in open serving engines.

## Where it is now

In 2025 the question of how good LoRA really is got sharper answers. Thinking Machines Lab's [LoRA Without Regret](https://thinkingmachines.ai/blog/lora/) (September 2025) reports that LoRA matches full fine-tuning in sample efficiency and final performance on small-to-medium instruction and reasoning datasets, provided it is applied to all layers, especially MLP and MoE layers rather than attention only, and run at roughly 10x the full fine-tuning learning rate. For policy-gradient RL even rank 1 matched full fine-tuning, which the authors explain by how few bits of information RL feeds the model. LoRA falls behind once a dataset exceeds its capacity.

Distillation moved toward on-policy methods. The same lab's [On-Policy Distillation](https://thinkingmachines.ai/blog/on-policy-distillation/) (October 2025), building on GKD and MiniLLM, trains a student on its own samples with per-token reverse KL to the teacher, and reports 9 to 30x lower compute than off-policy distillation to reach the same AIME'24 score in its setup. On managed platforms, [Amazon Bedrock Model Distillation](https://aws.amazon.com/about-aws/whats-new/2025/05/amazon-bedrock-model-distillation-generally-available) reached general availability in May 2025, automating teacher response generation, data synthesis and student training; AWS states distilled models can be up to 500% faster and 75% cheaper with under 2% accuracy loss for use cases like RAG.

Adapters themselves are being generated and served differently. [Text-to-LoRA](https://arxiv.org/abs/2506.06105) (Sakana AI, June 2025) trains a hypernetwork that produces a LoRA from a task description in one forward pass. Serving research targets scale and heterogeneity: LoRAServe (UIUC and Microsoft, November 2025) places adapters by rank across GPUs; InfiniLoRA (April 2026) moves LoRA computation onto a separate shared LoRA server, motivated by MoE models making adapters larger; PLoRA (August 2026) proposes keeping adapters in pooled CXL or NVLink memory with near-data compute, evaluated in simulation since the hardware does not exist yet.
