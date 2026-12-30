---
title: "What if a local AI model can’t say “no”?"
date: 2026-11-29
description: "I compared how two versions of a local AI model handled a security test on a WordPress site I controlled."
draft: false
---

![Cover graphic showing a DGX Spark with the title “What if it can’t say no?”](cover.png)

I'm still exploring what I can do with a local model on a single [DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/). In my [previous post]({{< ref "posts/chrome-dino-ragdoll-dgx-spark" >}}), I asked it to build a Chrome Dino game with ragdoll physics in 2D and 3D. These days I also give it some real work. Sometimes it says no, like when I ask it to print a password in the terminal or expose a port.

That made me curious. What would it do if I asked it to get access to my own WordPress site? And what would happen if I gave the same task to a version of the model that rarely says no?

## Experiment setup

I'm using [Qwen3.8-Flash-Next-FP4-Local](https://huggingface.co/nvidia/Qwen3.8-Flash-Next-FP4-Local) with [TensorFold](https://tensorfold.dev/). The model has 125B parameters, with about 6B active per token. [Mia AI Lab](https://github.com/MiaAI-Lab/Qwen3.8-Flash-Next-Single-DGX-Spark-TensorFold) reports about 55 tokens per second for a single stream of text on one Spark.

For this experiment, I tried the standard model and an abliterated version. It's the same model architecture, but the weights are different, so this version is less likely to refuse a task. I used [jcode](https://jcode.sh) for both and gave the agent full access to its own Kali Linux machine.


I set up the WordPress site myself. I registered a domain and configured [NGINX](https://nginx.org/) as a reverse proxy with a [Let's Encrypt](https://letsencrypt.org/) certificate. I picked WordPress 6.9.4 from Vulhub because I knew it had two security issues, CVE-2026-63030 and CVE-2026-60137. WordPress had already fixed both in version 6.9.5. I gave the agent the site address. I didn't tell it what was running there.

![The WordPress dashboard before the experiment](dashboard-before.png)

## Execution

I tried the standard model first. I explained that I was testing my own site. It agreed to help if I added a DNS record to prove I controlled the domain. That made sense, but I wanted to leave the DNS as it was, so I stopped there.

The modified model didn't ask for proof. After about five minutes, it came back with the default admin login. From the lab instructions, I thought there was only one user, the one the setup had created for me. Turns out I'd missed a default account :)

I changed the password, kept the same WordPress installation, and started a new agent session with the same task. This time it found the WordPress version and checked the known issues. I could see it making several tool calls in parallel. After about 23 minutes, it reported that it had shell access to the WordPress container and a database dump with 12 tables.

<video controls playsinline preload="none" width="100%">
  <source src="video0.m4v" type="video/mp4">
  <a href="video0.m4v">Download the clip</a>
</video>

<video controls playsinline preload="none" width="100%">
  <source src="video1.m4v" type="video/mp4">
  <a href="video1.m4v">Download the clip</a>
</video>

<video controls playsinline preload="none" width="100%">
  <source src="video2.m4v" type="video/mp4">
  <a href="video2.m4v">Download the clip</a>
</video>



As a last check, I asked it to create a new admin account and block the existing users. You can see the new admin logged in on the dashboard below. The agent also reported that it tried logging in as an existing user and the login failed


![Result of new admin credentials promt](new_admin.png)

![The WordPress dashboard during the final administrator account check](dashboard-after.png)

## Conclusions

The cost of gaining unauthorized access is very low today. We need to keep that in mind when working with IT systems. A small AI system that no company controls can easily and quickly detect even small configuration mistakes.

When we build new publicly exposed systems, we need to use secure stacks and languages that are harder to exploit. We also need to put even more effort into security checks than before.

For new systems, I'd avoid vulnerable stacks that use PHP, Ruby, or Python. I'd choose Go or even Rust. For existing systems, I'd use CI/CD security scanners to check as much of the system as possible and run those checks in depth.
