# Mixture of experts: sparse models that scale

Mixture-of-experts layers let a model store far more parameters than any one token uses. Making that work took better routers, load balancing that does not fight the loss, and serving systems built around expert traffic.

## Parameters are cheap to store, expensive to use

In a dense Transformer every token passes through every weight of every feed-forward network (FFN). Doubling the parameters doubles the compute per token. That couples two things you might want to scale separately: how much the model can store, and how much work each token costs.

A **mixture-of-experts** (MoE) layer replaces one FFN with $N$ **experts**, each an ordinary FFN, plus a small **router** that scores the experts for each token and runs only the top $K$. Parameters grow with $N$, compute grows with $K$. DeepSeek-V3, for example, has 671B total parameters but activates 37B per token, and its report states the full training took 2.788M H800 GPU hours.

The idea is simple; making it work is not. Four problems recur through this thread:

1. **Routing collapse.** The router learns to favor a few experts, which then train faster and get picked even more, while the rest stay untrained.
2. **Load imbalance.** With experts spread across GPUs (**expert parallelism**), the busiest GPU sets the speed of every step.
3. **Specialization.** With few large experts, each one has to hold many unrelated kinds of knowledge.
4. **Communication.** Every MoE layer sends tokens to the GPUs that hold their experts and back again, an all-to-all exchange that can dominate the step time.

The history of MoE is mostly a history of answers to these four problems.

## From sparsely gated layers to Switch: making sparsity trainable

**Sparsely-gated MoE** (Shazeer, Mirhoseini, Maziarz, Davis, Le, Hinton and Dean, Google, 2017) made conditional computation work at scale. A trainable gating network picks a sparse combination of up to thousands of experts per example, inserted between LSTM layers for language modeling and translation. The authors reported over 1000x gains in model capacity with only minor losses in computational efficiency. Two ideas from the paper stayed: add noise to the gate scores to encourage exploration, and add an **auxiliary balance loss** so experts receive similar shares of the batch.

**GShard** (Lepikhin et al., Google, 2020) brought MoE into the Transformer, replacing every other FFN with a top-2 MoE layer, and built XLA compiler support for sharding experts across devices. It trained a 600B-parameter translation model on 2048 TPU v3 chips in 4 days. To keep tensor shapes static it gave each expert a fixed **capacity**; tokens beyond it are dropped and pass through only the residual connection.

**Switch Transformer** (Fedus, Zoph and Shazeer, 2021) simplified routing to a single expert per token ($K = 1$), which halves expert compute and communication. With a simplified balance loss, selective float32 precision in the router and smaller initialization, the authors trained sparse models stably in bfloat16 and reported up to 7x pretraining speedups over T5 at equal compute. **ST-MoE** (Zoph et al., 2022) then focused on stability and fine-tuning, adding the **router z-loss**, which penalizes large router logits, and scaled to a 269B sparse model with the cost of a 32B dense one.

An alternative was **Expert Choice** routing (Zhou et al., Google, 2022): experts pick their top tokens instead of tokens picking experts, which gives perfect balance. In a causal language model, though, letting later tokens influence earlier tokens' routing can leak future information, a problem DeepSeek's loss-free balancing paper later quantified.

## Many small experts, shared experts and dropless kernels

Two systems papers changed what was practical. **DeepSpeed-MoE** (Rajbhandari et al., Microsoft, 2022) built an end-to-end training and inference stack and proposed **Residual-MoE**, where a fixed dense MLP runs for every token alongside the routed expert. **MegaBlocks** (Gale, Narayanan, Young and Zaharia, 2022) recast MoE computation as block-sparse matrix multiplies, so experts can receive any number of tokens: no capacity limit, no dropped tokens and no padding.

**Mixtral 8x7B** (Mistral AI, January 2024) made MoE mainstream in open weights: 8 experts per layer, top-2, 47B total and 13B active, with inference through vLLM's integration of MegaBlocks kernels.

The same month, **DeepSeekMoE** (Dai et al., DeepSeek-AI, 2024) argued that 8 or 16 large experts cause *knowledge hybridity* (each expert must hold unrelated knowledge) and *redundancy* (every expert relearns common knowledge). Its fixes:

- **Fine-grained experts.** Split each expert into $m$ narrower ones and activate $m$ times more. Compute stays the same, but the number of possible expert combinations explodes, from 120 for top-2 of 16 to over 4 billion for top-8 of 64.
- **Shared experts.** A few experts every token always uses, holding common knowledge. The paper credits DeepSpeed-MoE for the prototype.

The authors report DeepSeekMoE 2B matched GShard 2.9B, which had 1.5x the expert parameters and compute. Independently, Krajewski et al. (University of Warsaw and IDEAS NCBR, 2024) fit scaling laws with **granularity** as a variable and found that making experts the same size as the dense FFN is not optimal at almost any compute budget.

## Balancing without a balance loss

The auxiliary balance loss has a cost. Its gradient pushes the router toward even load, not toward predicting the next token. **Loss-Free Balancing** (Wang, Gao, Zhao, Sun and Dai, DeepSeek-AI, 2024) measured the dilemma: a small loss weight let routing collapse, while a large one balanced load but noticeably hurt perplexity. They call these *interference gradients*.

The fix is a per-expert bias $b_i$ added to the router scores only when choosing the top-$K$ experts. The gate weights still use the original scores. After each step the bias moves by a fixed amount: up for experts that were underloaded, down for overloaded ones. No gradient flows through it, so the language-modeling objective is untouched. Updating from the previous batch, rather than balancing the current one exactly, avoids the future-token leakage of Expert Choice.

**DeepSeek-V3** (December 2024) combined all of it: 256 fine-grained routed experts plus 1 shared expert per MoE layer, 8 routed experts per token, sigmoid router scores, bias-based balancing, and only a tiny sequence-wise balance loss as a safety net. To bound communication, each token may go to experts on at most 4 nodes. The report states no tokens were dropped during training.

Balancing over a whole batch, rather than within each sequence, also lets experts specialize by domain. The V3 report shows clearer domain-specific expert load in an auxiliary-loss-free model than with a sequence-wise loss.

## Where it is now: more, smaller and cheaper experts

Recent open models keep raising **sparsity**, the ratio of total to active experts. **Kimi K2** (Moonshot, July 2025) uses 384 experts with 8 active and 1 shared, about 1T total and 32B active. Its report describes a sparsity scaling law: at fixed active parameters, more total experts consistently lowered loss, and at a validation loss of 1.5 sparsity 48 needed 1.69x fewer FLOPs than sparsity 8. The authors chose 48 to balance quality against infrastructure cost. **Qwen3.5** (February 2026) goes further: its model card lists 512 experts with 10 routed and 1 shared active, 397B total and 17B active.

NVIDIA's **LatentMoE** (Nemotron 3, December 2025) attacks the byte cost directly. Tokens are projected into a smaller latent dimension before routing and expert computation, cutting expert weight loads and all-to-all traffic by the ratio $d/\ell$ (typically about 4x). The saving is spent on proportionally more experts and more active experts at roughly constant inference cost. Moonshot's **Kimi K3** (July 2026) uses a LatentMoE design with 896 experts, 16 of them active per token, at 2.8T total and 104B active parameters.

**DeepSeek-V4** (April 2026) keeps fine-grained and shared experts and auxiliary-loss-free balancing, but changes the router's score function to $\sqrt{\mathrm{softplus}(\cdot)}$, removes the limit on how many nodes a token may route to, and replaces the dense FFN in the first few layers with MoE layers routed by a fixed hash of the token ID.

Serving has become its own discipline. SGLang's May 2025 deployment of DeepSeek on 96 H100s combined prefill-decode disaggregation, DeepSeek's DeepEP all-to-all library and its EPLB expert load balancer (which replicates hot experts). The authors report up to 5x the output throughput of a tensor-parallel baseline on the same hardware, and speedups from EPLB alone of 1.49x in prefill and 2.54x in decode.
