# Yuannuo Feng · 冯源诺

[![Homepage](https://img.shields.io/badge/Homepage-kissmetothemoon.github.io-4362F6?style=flat)](https://kissmetothemoon.github.io)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=3PW4loAAAAAJ)

**Email** · [yanruo.f@gmail.com](mailto:yanruo.f@gmail.com) · [ynfeng@buaa.edu.cn](mailto:ynfeng@buaa.edu.cn)

### 👋 About me

I'm a PhD student at **Beihang University** and an intern at **ByteDance-PH**. I study how to make language model inference faster across languages and more reliable on analog hardware.

### Accepted papers · 2027

| Venue | Paper |
| --- | --- |
| **AAAI 2027** | **[Approximate Speculative Decoding](https://arxiv.org/abs/2608.03447)** · [Code](https://github.com/Kissmetothemoon/ASD) |
| **DATE 2027** | **[Beyond Autoregression: Diffusion Language Model is All Analog In-Memory Computing Need](https://arxiv.org/abs/2611.32223)** · Yubing Ye and I contributed equally. |
| **ASP-DAC 2027** | **[ASSERT: Adaptive Stochastic Sampling for Robust Diffusion Models on Analog Compute-in-Memory Hardware](https://arxiv.org/abs/2609.00955)** · [Conference program](https://easychair.org/smart-program/ASP-DAC2027/2027-01-28.html#talk:329561) |

<!-- 可选：贡献蛇形动画（由 .github/workflows/snake.yml 每日自动生成）。
     学术风做减法时可整段删除。 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kissmetothemoon/Kissmetothemoon/output/github-snake-dark.svg"/>
  <img alt="github contribution snake animation" src="https://raw.githubusercontent.com/Kissmetothemoon/Kissmetothemoon/output/github-snake.svg"/>
</picture>

### 🔍 Research Interests

- **Efficient decoding.** I work on speculative verification, multilingual drafting, and choosing which tokens to commit at each step of diffusion decoding. [ASD](https://arxiv.org/abs/2608.03447) · [WorldDraft](https://kissmetothemoon.github.io/worlddraft-page/) · [SetCommit](https://github.com/Kissmetothemoon/SetCommit)
- **Analog in-memory computing.** My hardware work studies how weight noise affects generation, expert routing, and the KV cache. Earlier projects explored noise-aware training and hybrid projection decomposition. [Publications](https://kissmetothemoon.github.io/publications/) · [ROMER](https://arxiv.org/abs/2605.11800) · [KV cache protection](https://arxiv.org/abs/2607.29076)

### ⚡ Featured Open Source

**WorldDraft** adds word-continuation counts to a parallel drafter before verification. On Qwen3-8B, it raises single-request speedup in Telugu from 1.08× to 1.62× with public DFlash. [Code and results](https://github.com/Kissmetothemoon/WorldDraft) · [Interactive demo](https://kissmetothemoon.github.io/worlddraft-page/#block-demo)

**[ASD](https://github.com/Kissmetothemoon/ASD)** — AAAI 2027 paper and reference implementation ([arXiv:2608.03447](https://arxiv.org/abs/2608.03447)).
Relaxes strict greedy verification by admitting draft tokens whose regret stays within a per-request bounded budget; exact verification is recovered at budget B = 0. Apache-2.0.

**[SetCommit](https://github.com/Kissmetothemoon/SetCommit)** — coordinated token commitments for few-step diffusion LM decoding ([blog post](https://kissmetothemoon.github.io/blog/2026/setcommit-coordinated-token-commitments/)).
Training-free set-selection layer that coordinates *which* tokens commit at each denoising step; +7.4 pp accuracy at 32 NFE and 1.44–1.74x geometric-mean speedup on LLaDA-8B / Dream-7B. MIT.

**[ASD for Transformers](https://huggingface.co/ynFeng/approximate-speculative-decoding)** — ASD as a Hugging Face [`custom_generate`](https://huggingface.co/ynFeng/approximate-speculative-decoding) method (transformers 5.19.x), token-identical to strict verification at B = 0.
```python
model.generate(..., assistant_model=draft,
    custom_generate="ynFeng/approximate-speculative-decoding", trust_remote_code=True,
    assistant_asd_budget=2.0, assistant_asd_local_ratio=0.25, assistant_asd_max_mismatches=2)
```

### Open-source contributions

- **Sentence Transformers** — Fixed an MS MARCO training example that could use the same passage as both a positive and a hard negative for one query. [PR #4722](https://github.com/huggingface/sentence-transformers/pull/4722)
- **lmms-eval** — Documented how to interpret evaluation logs: a single text answer is stored as a string in JSONL, but the scorer receives a list. [PR #2019](https://github.com/EvolvingLMMs-Lab/lmms-eval/pull/2019)

[All merged upstream PRs](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AKissmetothemoon+-user%3AKissmetothemoon&type=pullrequests)

### 📝 Latest Blog Posts

<!-- BLOG-POST-LIST:START -->- [SetCommit: Coordinating Parallel Token Commitments in Few-Step Diffusion Language Models](https://kissmetothemoon.github.io/blog/2026/setcommit-coordinated-token-commitments/) (2026-10-22)
- [ASD: Trading a Bounded Regret Budget for Faster Speculative Decoding](https://kissmetothemoon.github.io/blog/2026/asd-bounded-regret/) (2026-09-02)
<!-- BLOG-POST-LIST:END -->
*(auto-updated daily from [my homepage](https://kissmetothemoon.github.io) via GitHub Actions)*

### Social profiles

Outside the lab, I enjoy photography.

[Douyin · kissmetothemoon](https://www.douyin.com/user/MS4wLjABAAAA8cnsA7Uh2KaHoVrkqyjtc7Rtn8PvaF9T3MgYzR6EKIKU6Y5YaC514rhnTFYbHAu5) · [Xiaohongshu](https://www.xiaohongshu.com/user/profile/68cba2df000000002102beb5) · [X · @kiss_tothemoon](https://x.com/kiss_tothemoon)
