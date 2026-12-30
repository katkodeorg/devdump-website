# Optimizers and scaling recipes: Adam to Muon, muP and WSD schedules

For a decade nearly every large model trained with AdamW. Now matrix-aware optimizers like Muon train trillion-parameter models, and recipes like muP, WSD schedules and scaling laws decide if the gains survive scale.

## Why the optimizer recipe is worth millions

A pretraining run is a single shot: you choose model size, token count, learning rate, schedule and optimizer before spending most of the budget, and you cannot afford to tune them at full scale. Two kinds of research address this. **Scaling laws** predict how loss depends on parameters, data and compute so you can pick the size and token count. **Optimizers and parametrizations** decide how much loss each step buys and whether hyperparameters found on a small model still work on a large one.

The stakes are large but easy to overstate. Moonshot AI reports that Muon reaches about 2x the compute efficiency of AdamW in its compute-optimal scaling experiments. A careful controlled study (Wen et al., 2025) found that once every baseline is properly tuned, the speedup of the best alternatives over AdamW shrinks from 1.4x at 0.1B parameters to 1.1x at 1.2B. Both can be true in their own settings, and the gap between them is the story of this thread.

## Adam, AdamW and the scaling-law era

**Adam** (Kingma and Ba, 2014) keeps running averages of each parameter's gradient and squared gradient, and divides the first by the square root of the second. Every coordinate gets its own step size, which makes Adam robust to badly scaled problems. Loshchilov and Hutter (2017) noticed that implementing weight decay as an L2 penalty interacts badly with that per-coordinate scaling, and proposed **AdamW**, which applies decay directly to the weights. AdamW became the default for transformers.

**Scaling laws** then set the budget. Kaplan et al. (OpenAI, 2020) found loss falls as a power law in model size, data and compute across more than seven orders of magnitude, and concluded the compute-optimal move was very large models trained on relatively little data. Hoffmann et al. (DeepMind, 2022) redid the analysis with over 400 models and found parameters and tokens should grow *equally*: their 70B **Chinchilla**, trained on 4x more data than the 280B Gopher with the same compute, beat it across the board. Hoffmann et al. attribute part of the disagreement to Kaplan's use of one fixed learning rate schedule for all runs; they found the best final loss comes from matching the cosine schedule to each run's token count.

That detail hints at the hidden cost of cosine decay: the schedule depends on the final step count, so every point on a scaling curve needs its own run.

## Transferring hyperparameters and decoupling the schedule

Greg Yang and Edward Hu (2020) showed that under the standard parametrization, very wide networks stop learning features, and proposed a fix they named the **maximal update parametrization** (muP): scale initializations and per-layer learning rates with width so each layer's update has the right size regardless of width. **Tensor Programs V** (Yang et al., Microsoft and OpenAI, 2022) turned this into *muTransfer*: tune on a small proxy, copy the hyperparameters to the large model. The paper reports beating published GPT-3 6.7B numbers using hyperparameters from a 40M model, at a tuning cost of 7 percent of pretraining. Yang, Simon and Bernstein (2023) later restated muP as a rule about the spectral norm of weight updates, which matters for Muon below.

**Warmup-stable-decay** (WSD) removes the schedule's dependence on run length. MiniCPM (Hu et al., 2024) held the learning rate constant for most of training and decayed it only in a short final phase, so one long run can be branched into many decayed checkpoints. Hagele et al. (2024) showed constant LR plus cooldown scales as reliably as cosine and lets scaling-law experiments reuse runs. MiniCPM used it to fit data-model scaling laws cheaply and reported a compute-optimal tokens-per-parameter ratio well above Chinchilla's. Not everyone switched: the GLM-4.5 report says WSD-trained models did worse on general benchmarks (SimpleQA, MMLU) in its early experiments, which the team read as underfitting, so it kept cosine decay.

## From diagonal to matrix preconditioning: Shampoo, SOAP, Muon

Adam treats a weight matrix as a bag of independent numbers. **Shampoo** (Gupta, Koren and Singer, Google, 2018) keeps one preconditioner per tensor dimension, a left and a right matrix for each weight matrix, approximating full-matrix AdaGrad at manageable cost. It was hard to engineer; Meta's distributed PyTorch Shampoo (Shi et al., 2023) brought per-step overhead within 10 percent of Adam, and a Distributed Shampoo submission won the external-tuning track of the first AlgoPerf training-algorithms competition.

**SOAP** (Vyas et al., 2024) showed Shampoo is equivalent to running Adafactor in Shampoo's eigenbasis, and proposed running Adam in that slowly rotating basis instead. The authors report over 40 percent fewer iterations than AdamW at large batch sizes.

**Muon** (Keller Jordan and collaborators, December 2024) is simpler. Take the SGD-momentum update for each hidden-layer matrix and approximately replace it with the nearest orthogonal matrix ($UV^\top$ from its SVD), computed with five Newton-Schulz iterations in bfloat16. Embeddings, output head and vectors stay on AdamW. The motivation came from Bernstein and Newhouse (2024), who showed Shampoo without accumulation is steepest descent under the spectral norm. Muon set records in the NanoGPT and CIFAR-10 speedruns.

Moonshot AI's **Moonlight** (2025) found two fixes needed at scale, weight decay and matching the update RMS to AdamW's, and trained a 16B MoE on 5.7T tokens. **Kimi K2** (2025) then hit exploding attention logits with Muon and added **QK-Clip**, which rescales query and key weights whenever a head's max logit gets too large; the 1T-parameter model trained on 15.5T tokens with zero loss spikes.

## Where it is now: Muon at frontier scale, and honest benchmarks

Matrix optimizers moved from speedruns to flagship models within about a year. **GLM-4.5** (Zhipu AI, August 2025) used Muon for all parameters except embeddings, biases and RMSNorm weights in a 355B MoE. **DeepSeek-V4** (April 2026) uses Muon for most modules, keeping AdamW for the embedding, prediction head and norms, and replaces the standard five Newton-Schulz steps with ten in two stages: eight fast-converging steps, then two that pin singular values at 1. It skips QK-Clip because it normalizes queries and keys directly.

Recipes for combining these optimizers with muP are maturing. Essential AI (2025) found Muon keeps data efficiency at batch sizes far beyond AdamW's critical batch size and paired it with muP for transfer. NVIDIA's **SOAP, Muon, and Beyond** (July 2026) reports both beat AdamW on multi-billion-parameter models trained on trillions of tokens, staying stable at batches up to 100M tokens where AdamW degrades.

Two cautions temper the excitement. Wen et al. (2025) found claimed speedups shrink with scale when baselines are tuned fairly and comparisons are made at the end of training. Qiu et al. (December 2025) argue the shrinkage partly reflects badly transferred hyperparameters: with muP-style learning rates and weight decay scaled as 1/width, they report Muon, SOAP and Shampoo hold a near 1.4x speedup over AdamW from 190M to 1.4B parameters. And **Spectral Scaling Laws of Muon** (MIT, June 2026) measured how momentum singular values shrink with model size and predicts some late layers will fall outside what five Newton-Schulz steps can orthogonalize at frontier scale. The authors note that DeepSeek-V4 already uses a 10-step composition, though DeepSeek's own stated reason is to pin singular values precisely at 1.
