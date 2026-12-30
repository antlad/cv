---
title: "Chrome Dino with ragdoll physics using a local model on a DGX Spark"
date: 2026-11-18
description: "A local model on a single DGX Spark built a playable Chrome Dino game in about five hours. Then I asked for 3D - and found its limits."
draft: false
---

![The 3D dinosaur running toward a cactus in a desert landscape](cover.jpg)

In this post, I share my experience with the current state of open-source community projects for locally served AI on a single [DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/) (a machine with 128 GB of unified memory and NVidia GB10 CUDA chip).

## New models and runtimes

My [previous setup](/posts/self-hosted-llm-nats-rust/) with Qwen3.8-Flash-Next (NVFP4 quantization on vLLM and the PLE embedding table offloaded to NVMe) worked well. But I periodically check what's new in the DGX Spark community, and since my last post, there have been a few improvements in local LLM runtimes on Sparks.

First of all, a new version of Qwen3.8-Flash-Next has landed, optimized for local execution through quantization-aware distillation: [nvidia/Qwen3.8-Flash-Next-FP4-Local](https://huggingface.co/nvidia/Qwen3.8-Flash-Next-FP4-Local). According to the authors' Hugging Face model card, it has an accuracy loss of around 1% compared with the original BF16 model.

Second, I've always thought that Python isn't ideal for production LLM runtimes once the weights are fixed and the focus shifts to efficiency. But, to my surprise, neither SGLang nor llama.cpp was able to beat vLLM in my real-world usage.

Recently, a new runtime finally appeared that is much more efficient than vLLM for single-user workloads: [TensorFold](https://tensorfold.dev/). For now, vLLM is still faster for multiple users.

It is written in [Zig](https://ziglang.org/), which I'd describe as a modern C with explicit memory allocators. It's an impressive project under active development, pushing the boundaries of single-stream decoding.

I started looking into how I could combine the new model and runtime in my setup. That's when I found [Mia AI Lab](https://mia-ai.net/), a project with both a nice UI and very useful information about models and runtimes. It combines these two pieces into a single working recipe. You can check this recipe out on [Mia's portal](https://mia-ai.net/models/Qwen3.8-Flash-Next-Single-DGX-Spark-TensorFold) or on [GitHub](https://github.com/MiaAI-Lab/Qwen3.8-Flash-Next-Single-DGX-Spark-TensorFold).

Mia AI Lab reports 55(!) tokens per second in a single stream for this recipe. Unfortunately, the context limit is 256k tokens.

## A few words about the harness

Unfortunately, the Codex CLI I used before changed its API usage and is no longer compatible with TensorFold in my setup. I got an error involving namespaces and couldn't find a workaround. After some research and experimentation, I ended up using [jcode](https://jcode.sh/).

It's tiny, efficient, blazing fast, and written in Rust. It also works very efficiently with locally served LLMs. The downsides are unintuitive configuration and the inability to change the reasoning effort, so all the code below was created with the xhigh setting. Despite those drawbacks, I love it for its speed and efficiency.

It also works well with [Orca ADE](https://orca.dev/). Automatic compaction works well, allowing it to handle long-running sessions. It can also automatically spawn subagents when appropriate.

## Executing a large task

To test the limits of Qwen3.8-Flash-Next-FP4-Local, I looked for a task that would show how far it could go with a simple prompt.

I found this post about recreating the Chrome Dino game with different models: <https://x.com/noclipepe/status/2114438106254299320>.

The model also supports vision, so I wanted to test its visual capabilities alongside its coding abilities.

## A 2D version close to the original Chrome Dino

The prompt given in the X post is "rebuild the Chrome dino with ragdoll physics."

My guess is that the author's environment included additional context specifying a 3D game, but that's speculation. What I did verify was that OpenAI Codex started building a 2D game when I tried the same prompt.

Anyway, I tried leaving the prompt unchanged and letting the task run from start to finish. After about five hours, it was ready. Of course, it wasn't perfect, but it was playable :) You can find the [2D version on GitHub](https://github.com/antlad/chrome-dino-local-llm) and run it with `npm start`.

<video controls playsinline preload="none" width="100%" aria-label="2D ragdoll collision and jump">
  <source src="gameplay-2d-jump.m4v" type="video/mp4">
  <a href="gameplay-2d-jump.m4v">Download the clip</a>
</video>

<video controls playsinline preload="none" width="100%" aria-label="2D dinosaur run">
  <source src="gameplay-2d-run.m4v" type="video/mp4">
  <a href="gameplay-2d-run.m4v">Download the clip</a>
</video>

During execution, I could see the model making implementation mistakes. That's understandable for a model of this size (125B total parameters, 6B active).

What interested me was how it checked its own work: it launched Chrome and took screenshots to inspect the actual rendered state. Then it adjusted the game and fixed the issues it found, fully autonomously.

## Chrome Dino in 3D

The first attempt worked, but I wanted to push it further. This time, I adjusted the prompt to specify a 3D version, a few camera tricks, a nice UI, and so on.

This is where I started to see the model's limitations: implementation and validation were much harder for it.

First of all, it took a long time, and I interrupted the session several times. I also needed to adjust my nginx configuration to increase payload limits and timeouts, and make a few tweaks to session compaction.

<video controls playsinline preload="none" width="100%" aria-label="3D Chrome Dino gameplay" poster="cover.jpg">
  <source src="gameplay-3d.m4v" type="video/mp4">
  <a href="gameplay-3d.m4v">Download the clip</a>
</video>

The initial implementation took about 10 hours, with a few environment changes along the way.

There was one more session after my initial hands-on test. The model wasn't able to capture video through this harness and missed a few issues with the appearance of the legs and the gameplay. After I provided corrective feedback, it fixed them in about an hour.

You can find the [3D version on GitHub](https://github.com/antlad/chrome-dino-local-llm-3d).

## Conclusions

Despite a few interruptions and adjustments, the main implementation ran in a single session with compaction, and the model was able to finish the task. I think creating a 3D game with a local model on a single DGX Spark is a remarkable result.

In practical software development, reviewing AI-generated work after small steps is good practice. With that approach, I found this recipe and model comfortable and practical to work with.

This experiment convinced me that a single DGX Spark can handle substantial local coding tasks. With this model and runtime, it has become a practical development tool for me.
