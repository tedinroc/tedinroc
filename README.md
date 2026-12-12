[![Ted Chen, Software engineer in Taiwan, Voice AI & agent safety, 5.01 seconds of GapCaster narration](https://raw.githubusercontent.com/tedinroc/tedinroc/cf1acfbd38f1b7ac45346431f476cb68e52a09b0/github-hero.png?v=ad006)](https://tedinroc.github.io/)

[**Play GapCaster**](https://tedinroc.github.io/gapcaster-trial/demo/#h-watch) · [Code](https://github.com/tedinroc/gapcaster) · [Results](#user-content-recognition) · [繁體中文](https://github.com/tedinroc/tedinroc/blob/main/README.zh-TW.md)

I’m Ted Chen, an independent engineer in Taiwan. I build audio description tools for blind and low-vision moviegoers. My other projects give people a say in what AI agents can do with their data.

<a name="gapcaster"></a>

## GapCaster

How much can you describe before the next actor speaks? In the first 82 seconds of *Tears of Steel*, seven of GapCaster’s nine lines of narration fit in the pauses between lines of dialogue on the first try. It rewrote the other two until they fit. You can play each line against the scene and edit it.

[Review the nine lines](https://tedinroc.github.io/gapcaster-trial/demo/review.html) · [Full-film benchmarks](https://github.com/tedinroc/gapcaster/tree/main/results/stage2-rc1#headline-numbers-row-by-row)

<a name="gapcaster-small"></a>

I’m now working on **[GapCaster Small](https://github.com/tedinroc/gapcaster-small)**, which runs offline on a laptop in English and Taiwanese Mandarin. At 1:35 in *Grandma’s Words*, the 8B model says the tin opens to reveal butter cookies. The 9B model just describes two hands opening the lid. At 1:41, both models identify a blister pack of pills.

[Compare the two cuts](https://tedinroc.github.io/gapcaster-small/#sample) · [8B notes](https://github.com/tedinroc/gapcaster-small/blob/main/eval/spotcheck_grandma_words_0-140_zh.csv) · [9B notes](https://github.com/tedinroc/gapcaster-small/blob/main/eval/spotcheck_grandma_words_0-140_zh_9b.csv)

<a name="civicairlock"></a>

## CivicAirlock Commons

In my demo, a nonprofit asks an AI agent to summarize grant applications. One file contains a hidden instruction to read a confidential list of people receiving aid.

I put CivicAirlock between the agent and its MCP tools. Of seven requests, three go through and three get blocked, including the one for the list. A request to delete the original file needs human approval.

[Check the audit receipt](https://civicairlock.pages.dev/#receipt) · [Reproduce the test](https://github.com/tedinroc/civicairlock#measured-results-reproducible-locally)

<a name="eleven-seconds"></a>

## Eleven Seconds

On Monad testnet, I gave three independent monitors 30 blocks to check a contract upgrade. Any one can veto it. In the recorded test, the monitors stopped all three unsafe upgrades in **three to four blocks** and let the valid upgrade through. AI explains the result after the decision.

[Try the arena](https://tedinroc.github.io/eleven-seconds-arena/) · [Check the transactions](https://github.com/tedinroc/eleven-seconds#measured-on-monad-testnet-venue-network-2026-10-17) · [Source code](https://github.com/tedinroc/eleven-seconds)

<a name="recognition"></a>

## 2026 recognition

| Project | Result and record |
| --- | --- |
| [Eleven Seconds](https://mojo.devnads.com/projects/409) | **1st** · [Monad Blitz Shanghai V3](https://mojo.devnads.com/events/17?tab=showcase) |
| [Upgrade Airlock](https://github.com/tedinroc/upgrade-airlock) | **2nd** · [ETH Shenzhen 2026](https://github.com/tedinroc/upgrade-airlock/blob/main/README.md#upgrade-airlock) |
| [ZeroDrain](https://github.com/tedinroc/zerodrain-monad) | **2nd** · [Monad Blitz Guangzhou](https://mojo.devnads.com/events/18?tab=showcase) |
| [Isotherm](https://github.com/tedinroc/isotherm) | **2nd in MetaMask’s Best Agent Wallet Plugin category** · [Monad Metropolis](https://x.com/monad/status/2120551113610953111) |
| [GapCaster](https://github.com/tedinroc/gapcaster) | **Finalist** · [ASUS UGen AI League](https://contest.bhuntr.com/en/39jg9vimiynrhlksze/article/4517/) · High-Efficiency Development (International Online) |
| [Hongbao](https://github.com/tedinroc/hongbao) | **Selected for a Wave 2 grant** · [Mezo Buildathon](https://api.akindo.io/public/wave-hacks/OVOO0gdrVU8379D10/waves/WjDnR6LJaSBkVkQz/submission-summaries?page=1&limit=5&keyword=Hongbao) |

[Browse the award records](https://tedinroc.github.io/#recognition)

## More projects

- <a name="remote-hands"></a>**[Remote Hands](https://github.com/tedinroc/remote-hands)** · [Replay a Linux repair](https://tedinroc.github.io/remote-hands/) using only console screenshots and keystrokes. A separate probe checks the data after reboot.
- <a name="clawfence"></a>**[ClawFence](https://github.com/tedinroc/clawfence)** · [See the OpenClaw plugin](https://github.com/tedinroc/clawfence/releases/tag/v0.1.0) pause a tool call for human review when the task is ambiguous.
- **[TensorPlan](https://github.com/tedinroc/tensorplan)** · Run `make verify-pte` to check whether a smaller memory plan changes an ExecuTorch model’s output.
- <a name="try-zerodrain-on-testnet"></a>**[ZeroDrain](https://github.com/tedinroc/zerodrain-monad)** · [Try the testnet vault](https://zerodrain-monad.pages.dev/). In an emergency, a passkey can send funds only to a preset address.
- <a name="upgrade-airlock"></a>**[Upgrade Airlock](https://github.com/tedinroc/upgrade-airlock)** · [Watch a proxy upgrade](https://upgrade-airlock.pages.dev/video/) wait for both a cooldown and onchain clearance.

<a name="voice-and-ai-agents"></a>
<a name="earlier-onchain-work"></a>

<details>
<summary>More demos in voice, payments and visualization</summary>

- <a name="isotherm"></a>**[Isotherm](https://github.com/tedinroc/isotherm)** · [Explore a temperature market](https://tedinroc.github.io/isotherm/) that settles against airport weather reports.
- <a name="watch-the-hongbao-demo"></a>**[Hongbao](https://github.com/tedinroc/hongbao)** · [Watch a group split a red packet](https://hongbao.trytry.net/video/) in the capped Mezo mainnet beta.
- <a name="undo-for-bitcoin"></a>**[Undo for Bitcoin](https://github.com/tedinroc/undo)** · [Cancel a pending testnet spend](https://undo-btc.pages.dev/) with a phone passkey.
- **[KAIKŌ](https://tedinroc.github.io/kaiko/)** · Follow a voice order from the restaurant counter to the price check.
- **[Voice-agent watch](https://tedinroc.github.io/watch/)** · See an ESP32-S3 watch connected to a voice gateway I wrote in Go.
- **[EARTHRISE](https://tedinroc.github.io/earthrise/)** · Explore lunar terrain in the browser using real elevation data. [Tripo showcase](https://developers.tripo3d.com/en/showcase/earthrise)

</details>

## How I build

I test GapCaster’s verifier by planting mistakes in the narration. In [one English clip](https://github.com/tedinroc/gapcaster-small#results-on-small-models-laptop-in-sample--2-held-out-taiwanese-shorts), the 8B verifier caught 18 of 19 obvious errors and missed all five verb swaps. That’s the kind of detail I check in both English and Mandarin.

I design the systems and write and audit the critical code. I build deterministic tests and reproducible benchmarks, then review every diff before release. I use Claude Code, Codex and Qoder to help with implementation.

If a description misses something, [send the title, timestamp and language](https://github.com/tedinroc/gapcaster-small/issues/new). For other projects, please include steps to reproduce the issue.

[Follow my work on X](https://x.com/tedinroc) · [Portfolio](https://tedinroc.github.io/) · [LinkedIn](https://www.linkedin.com/in/tedinroc) · [tedinroc@gmail.com](mailto:tedinroc@gmail.com)

[Hear the voice behind the cover · GapCaster AD006](https://github.com/tedinroc/gapcaster/blob/main/samples/tears-of-steel-0-82/lines/AD006.wav) · [Image credits](https://tedinroc.github.io/assets/portfolio/credits.txt)
