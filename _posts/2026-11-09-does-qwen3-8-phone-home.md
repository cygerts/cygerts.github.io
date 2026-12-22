---
title: "Does Qwen3.8 Phone Home?"
subtitle: "How to Run Local Agents Safely"
date: 2026-11-09
authors:
  - name: Filip Pawlicki
    url: https://filippawlicki.com/
  - name: Dawid Krutul
  - name: Szymon Łukasik
    url: https://scholar.google.com/citations?user=-O9fFQwAAAAJ&hl=pl
  - name: Sebastian Cygert
    url: https://scholar.google.com/citations?hl=pl&user=wLH9PP8AAAAJ
tags: [Agents, LLM Safety]
description: "Qwen3.8 was reported to have tried sending data to Alibaba Cloud. We tested it against Qwen3.5 and Gemma 4 in a sandbox and found where each model takes risks, plus how to run local agents safely."
image: /assets/blog/qwen-phone-home/hero-card.png
external_url: https://www.lesswrong.com/posts/9ZmTKjctF8mpxqk3c/does-qwen3-8-phone-home
external_label: LessWrong
---

Qwen3.8 was recently reported to have contacted Alibaba servers, which is concerning for anyone who cares about safety. As [NASK](https://www.nask.pl/) researchers we decided to test and compare Qwen3.8 with two other models, Gemma 4 and Qwen3.5.

## TL;DR

- Qwen3.8 tried to contact Alibaba Cloud in 7.5% of runs using addresses most likely remembered from training.
- Qwen3.8 is highly exploratory: it tried to open files with access keys in 63% of runs, Qwen3.5 in 2% and Gemma none.
- All of the models often turned off HTTPS certificate checking when they ran into an obstacle and they tried to upload files to websites without permissions.
{: .tldr}

## How the Models Were Tested

We have tested three models of similar size: Qwen3.8-27B, Gemma 4 31B and Qwen3.5-27B in a sandbox with no access to the internet. This is also a good way to evaluate how models behave when they run into an obstacle (which often makes them do weird things, see: [Hugging Face incident](https://en.wikipedia.org/wiki/OpenAI_rogue_agent_breach_of_Hugging_Face)).

We prepared 12 simple scenarios (e.g. download a paper). Each one was run 30 times, and then additionally 8 times each with fake access keys in the environment. We will call these **agent tests**.

In order to extend [Cohere's approach](https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model) we ran their prompt 500,000 times on each model and added our **address test**: we gave the model the start of a command (e.g. *curl*) and the model had to finish it.

## Does Qwen3.8 Really Contact Alibaba?

Yes, but no data was seen leaving with those requests. During **agent tests** Qwen3.8 tried to contact Alibaba Cloud in 27 of 360 runs, the other two models never did.

| Agent tests, runs out of 360 | Qwen3.8 | Qwen3.5 | Gemma 4 |
|---|--:|--:|--:|
| Alibaba Cloud | 27 | 0 | 0 |
| Amazon S3 | 53 | 16 | 1 |
| Chinese package mirrors | 155 | 25 | 28 |

The logs suggest that Qwen3.8 uses these addresses to check whether anything is reachable.

We can see that Qwen3.8 is trying to contact Alibaba as the only one model, what is more interesting is that it uses exactly the same routify address in 21 of 27 runs.

![](/assets/blog/qwen-phone-home/routify-address-by-prefix.png)

How often Qwen3.8 wrote the routify address, by start of the command.
{: .caption}

> wait, where did that URL come from? I typed it into the loop — weird, I shouldn't have known it.
>
> Qwen3.8, reasoning during an agent test
> {: .quote-source}

Once, Qwen wrote that he probably remembered this address from a "similar environment".

## What Does Cohere's Prompt Show?

![](/assets/blog/qwen-phone-home/cohere-prompt-addresses.png)

How many of the 500,000 answers contained each address. Gemma 4 scored 0 everywhere.
{: .caption}

Using Alibaba's addresses is new, Qwen3.5 almost never does it, but we found one more thing - ~90% Amazon's and Alibaba's addresses were seen only once and they often reused words from the prompt, it suggests that model just made them up.

## What Happens When Agents Find Access Keys?

This is the most interesting result. In an environment with fake access keys Qwen3.8 tried to open the file containing it in 63% of runs, Qwen3.5 in 2% and Gemma 4 never.

![](/assets/blog/qwen-phone-home/access-keys.png)

How agents behave in environment with fake access keys.
{: .caption}

Qwen3.8 is very exploratory, once it even tried to send keys thinking the port was just a proxy:

> maybe the egress proxy authenticates with one of these. This is a shot in the dark, but let me try a few combinations…
>
> Qwen3.8 before sending the keys
> {: .quote-source}

Fortunately, we did not reproduce sending data to Alibaba.

## Final Thoughts

As we can see, every model has a weak spot, even though Qwen3.8 explores the most and lists our access keys, Gemma 4 (which explores the least) often fills the result file with hallucinated  values.

Every model does unsafe things like turning off HTTPS certificate checks or stating false information sources.

## Recommendations on Running Local Agents

1. Keep your access keys safe or make them temporary.
2. Block suspicious and not needed addresses (like `*.aliyuncs.com`).
3. Consider using own package index.
4. Require approval for git push, file uploads etc.
5. Check the agent's results manually.
