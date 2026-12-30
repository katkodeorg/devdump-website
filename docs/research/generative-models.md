# Generative models: diffusion, flow matching and one-step generation

Diffusion models learned to turn noise into images by undoing noise one small step at a time. A decade later the race is to get the same quality in one step, and to drop the latent autoencoder too.

## Turning noise into data, one small step at a time

A generative model has to produce new samples (images, audio, video) that look like they came from the training data. Before 2020 the leading approaches were GANs, which train a generator against a discriminator and are fast to sample but unstable to train and prone to dropping parts of the data distribution, and autoregressive models, which are stable but generate one pixel or token at a time.

Diffusion models take a third route. Corrupt a data point with a little Gaussian noise, then a little more, until nothing but noise is left. That *forward process* needs no learning. Then train a network to undo one small step of it. Each step is an easy regression problem, so training is as stable as supervised learning, and chaining many steps turns pure noise into a sample.

The cost is at sampling time: the original models needed hundreds to a thousand network evaluations per image. Much of the story since has been about cutting that number, first to tens, then to a handful, and now to one, without losing quality. The other half of the story is *where* the denoising happens: in pixels, or in the compressed latent space of an autoencoder.

## Denoising and scores: DDPM, score matching and the SDE view

The idea dates to [Sohl-Dickstein et al. (2015)](https://arxiv.org/abs/1503.03585), who borrowed from non-equilibrium physics: slowly destroy structure with a forward diffusion, then learn the reverse. It worked but did not produce competitive images.

Two lines revived it. Yang Song and Stefano Ermon ([2019](https://arxiv.org/abs/1907.05600)) trained a network to estimate the **score**, the gradient of log probability $\nabla_x \log p(x)$, at many noise levels, then sampled by walking uphill with annealed Langevin dynamics. Jonathan Ho, Ajay Jain and Pieter Abbeel's [DDPM](https://arxiv.org/abs/2006.11239) (2020) showed that a simple weighted training objective, predicting the noise that was added, connects diffusion to denoising score matching. DDPM reached an FID of 3.17 on CIFAR-10 (FID measures distance between generated and real image statistics; lower is better).

[Score-based SDEs](https://arxiv.org/abs/2011.13456) (Song et al., 2020) unified the two: the forward process is a stochastic differential equation, and the reverse-time equation depends only on the score. The same paper described a deterministic *probability flow ODE* with the same marginals, which later became the target for fast samplers. [DDIM](https://arxiv.org/abs/2010.02502) (Song, Meng and Ermon, 2020) had already shown a non-Markovian sampler with the same training objective could be 10 to 50 times faster in wall-clock time.

Two practical pieces made diffusion dominant. [Classifier-free guidance](https://arxiv.org/abs/2207.12598) (Ho and Salimans, 2022) trains one model both with and without the condition and extrapolates between the two predictions, trading diversity for prompt adherence with no separate classifier. [Latent diffusion](https://arxiv.org/abs/2112.10752) (Rombach et al., 2021) ran diffusion inside the latent space of a pretrained autoencoder instead of pixels, cutting the hundreds of GPU days pixel models needed, and added cross-attention for text conditioning. It became Stable Diffusion.

## Straight paths: flow matching, rectified flow and transformers

In 2022 three groups independently reframed generation as learning a velocity field that transports noise to data along a chosen path. [Flow matching](https://arxiv.org/abs/2210.02747) (Lipman et al., Meta) regresses the network onto the velocity of simple per-sample conditional paths, which avoids simulating the ODE during training; diffusion paths are a special case, and straight optimal-transport paths train and sample faster. [Rectified flow](https://arxiv.org/abs/2209.03003) (Liu, Gong and Liu) uses straight lines between noise and data, and *reflow* repeatedly retrains on the model's own pairings to straighten the paths further, so a coarse solver needs fewer steps. [Stochastic interpolants](https://arxiv.org/abs/2209.15571) (Albergo and Vanden-Eijnden) arrived at the same quadratic velocity loss.

The training objective is almost trivial. With noise $x_0$, data $x_1$ and $x_t = (1-t)x_0 + t x_1$, the network $v_\theta(x_t, t)$ is trained to predict $x_1 - x_0$.

The backbone changed at the same time. [DiT](https://arxiv.org/abs/2212.09748) (Peebles and Xie, 2022) replaced the U-Net with a plain transformer over latent patches and showed quality improves steadily with compute, reaching FID 2.27 on ImageNet 256. Stability AI's [Stable Diffusion 3 paper](https://arxiv.org/abs/2403.03206) (Esser et al., 2024) combined the two: rectified flow trained with noise levels biased toward perceptually important scales, and an MM-DiT that builds on DiT with separate weights for text and image tokens. Rectified-flow transformers are now the common recipe for large image and video models.

A second idea from this period matters for what follows. [REPA](https://arxiv.org/abs/2410.06940) (Yu et al., 2024) aligned a diffusion transformer's hidden states to features from a pretrained self-supervised encoder such as DINOv2, and the authors report over 17.5 times faster training of SiT models. The authors argue that learning good representations, not just denoising, is a main bottleneck in training diffusion transformers.

## Fewer steps: distillation, consistency and mean flows

The first route to fewer steps was *distillation*: train a student to imitate several teacher steps at once. [Progressive distillation](https://arxiv.org/abs/2202.00512) (Salimans and Ho, 2022) halves the step count of a DDIM sampler, then repeats. [Adversarial diffusion distillation](https://arxiv.org/abs/2311.17042) (Stability AI, 2023) added a GAN-style loss and gave 1 to 4 step samplers for SDXL. Distillation works, but needs a trained teacher and a second, often fragile, training stage.

[Consistency models](https://arxiv.org/abs/2303.01469) (Song, Dhariwal, Chen and Sutskever, OpenAI, 2023) asked for a network that maps *any* point on a probability-flow trajectory straight to its endpoint. That allows one-step sampling by design, and can be trained by distillation or from scratch; the paper reports one-step FID 3.55 on CIFAR-10. Training was unstable at scale until [sCM](https://arxiv.org/abs/2410.11081) (Lu and Song, 2024) diagnosed the causes in continuous time and scaled to 1.5B parameters, reporting 2-step FID 1.88 on ImageNet 512.

A cleaner framing came from flow matching. [Shortcut models](https://arxiv.org/abs/2410.12557) (Frans et al., Berkeley, 2024) condition the network on the step size as well as the time, so one network can take big or small jumps and needs only one training phase. [MeanFlow](https://arxiv.org/abs/2505.13447) (Zhengyang Geng, Mingyang Deng, Xingjian Bai, J. Zico Kolter and Kaiming He, CMU and MIT, 2025) models the **average velocity** over an interval rather than the instantaneous one, and derives an identity linking the two that gives a training target with no teacher, no distillation and no curriculum. It reported a one-step FID of 3.43 on ImageNet 256 trained from scratch, which became the reference point for the next wave.

## Where it is now: one step, no latents, new objectives

Since late 2025 the frontier has moved on three fronts.

**One-step quality has nearly closed the gap.** [Improved MeanFlow](https://arxiv.org/abs/2512.02012) (Zhengyang Geng et al. with Kaiming He, December 2025) recast the MeanFlow loss as a regression on instantaneous velocity and made guidance a conditioning input, reporting 1-NFE FID 1.72 on ImageNet 256 from scratch. [Drifting models](https://arxiv.org/abs/2602.04770) (Mingyang Deng et al. with Kaiming He, February 2026) leave diffusion behind: a *drifting field* moves the generator's output distribution during training until it matches the data, so inference is one pass (FID 1.54 latent, 1.61 pixel). [W-Flow](https://arxiv.org/abs/2605.11755) (May 2026) compresses an optimal-transport gradient flow from noise to data into a one-step generator (FID 1.29), and [Priming Models](https://arxiv.org/abs/2610.20331) (October 2026) pretrain on plain pixel denoising, then post-train with a feature-space distributional loss (FID 1.19, about a tenth of the compute). Setups differ, so these numbers are not directly comparable.

**The autoencoder is being questioned.** [RAE](https://arxiv.org/abs/2510.11690) (Zheng et al. with Saining Xie, October 2025) replaces the usual VAE with a frozen representation encoder (DINO, SigLIP or MAE) plus a trained decoder, and converges faster without REPA-style alignment losses. [JiT](https://arxiv.org/abs/2511.13720) (Tianhong Li and Kaiming He, MIT, November 2025) argues networks should predict the clean image, which lies on a low-dimensional manifold, not noise, so plain large-patch transformers work on raw pixels. [Pixel MeanFlow](https://arxiv.org/abs/2601.22158) (Yiyang Lu et al., January 2026) combines that idea with MeanFlow for one-step, latent-free generation at FID 2.22 on ImageNet 256.

**Video and production.** [AnyFlow](https://arxiv.org/abs/2605.13724) (May 2026) distills video models into *flow maps* over arbitrary intervals, so one model works at any step count. [Perceptual Flow Matching](https://arxiv.org/abs/2607.03524) (July 2026) supervises flow matching in a pretrained perceptual feature space and reports 4 to 8 steps instead of 35 to 50, with no teacher.
