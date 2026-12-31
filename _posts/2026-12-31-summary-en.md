---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: "en"
---

{% raw %}
> From 43 items, 8 important content pieces were selected

---

**Technology News**
1. [New record for Busy Beaver function BBB\(3, 3\) established](#item-tech-news-1) ⭐️ 9.0/10
2. [USB-C compliance issues and diagnostic tools examined](#item-tech-news-2) ⭐️ 8.0/10
3. [NIST Deprecates RSA and ECC on P-384+ by 2028](#item-tech-news-3) ⭐️ 7.0/10
4. [Intuitive Visual Guide to LLM Mechanics](#item-tech-news-4) ⭐️ 7.0/10
5. [Shrooms.md: a Claude Code skill that induces hallucination-like agent output](#item-tech-news-5) ⭐️ 7.0/10
6. [Ladybird releases Windows alpha for its from-scratch browser engine](#item-tech-news-6) ⭐️ 7.0/10

**AI Creator Radar**
1. [人工智能法草案初审 网安检测如何变成AI交付前提](#item-ai-creator-1) ⭐️ 8.0/10
2. [China Publishes Anti-Spy Law Implementation Rules Covering AI, Drones, and Religious Activities](#item-ai-creator-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [New record for Busy Beaver function BBB\(3, 3\) established](https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html) ⭐️ 9.0/10

A new record for the Busy Beaver function \(BBB\(3, 3\)\) has been established, with a number larger than 10↑↑↑3. This involves a 3-state, 3-color Turing machine program that quasihalts after pentationally many steps.

hackernews · nickdrozd · Dec 30, 22:09 · [Discussion](https://news.ycombinator.com/item?id=51125212)

**「Background」** In theoretical computer science, the Busy Beaver function \(BBB\) is a measure of the maximum number of 1s that a Turing machine with a given number of states can print on a blank tape before halting. The function BBB\(3, 3\) specifically refers to a 3-state, 3-color Turing machine. The new record involves a program that quasihalts after a number of steps that is pentationally large, significantly exceeding 10↑↑↑3.

**「Impact」** This new record demonstrates the extreme limits of computation and is of significant value to the theoretical computer science community, pushing the boundaries of what is computationally feasible.

**「Community Discussion」** \[bumbledraven\] explains that 10↑↑↑3 is an unthinkably large number, representing a power tower of 10s whose height is itself a 10-high power tower of 10s. \[VierScar\] expresses a sense of foreboding, and \[infogulch\] discusses the concept of spinout states, which are used in the new record-breaking Turing machine program.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Busy_beaver">Busy beaver - Wikipedia</a></li>
<li><a href="https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html">BBB (3, 3) &gt; 10 ↑↑↑ 3 | Something Something Programming</a></li>
<li><a href="https://news.lavx.hu/article/new-bbb-3-3-champion-exceeds-10-3-by-quasihalting-after-pentational-steps">New BBB(3,3) champion exceeds 10↑↑↑3 by quasihalting after ...</a></li>

</ul>
</details>

**Tags**: `#Theoretical Computer Science`, `#Computability Theory`, `#Busy Beaver Function`, `#Turing Machines`

---

<a id="item-tech-news-2"></a>
### [USB-C compliance issues and diagnostic tools examined](https://chuck.is/usb-c/) ⭐️ 8.0/10

The article "Down the USB-C rabbit hole" examines USB-C compliance problems, particularly Power Delivery silent failures where cables, ports, or devices fail without indication, and highlights diagnostic tools whatcable \(macOS\) and usbeehive \(Linux/Rust\) for troubleshooting cable capabilities.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「Background」** USB-C's single connector hides complex protocol negotiations for power, data, and video, leading to silent failures when components don't properly implement USB Power Delivery specifications. The ecosystem lacks a centralized compliance registry, leaving users to diagnose issues with tools like whatcable, a macOS menu bar app that decodes e-marker data to show cable speed, charging power, and why charging may be slow, and usbeehive, a Linux Rust CLI and library that reports negotiated link speed, USB version, power draw, and cable capabilities in plain English.

**「Impact」** Developers and power users can identify charging bottlenecks and data-speed limits by reading cable e-markers and negotiated capabilities, reducing guesswork when USB-C connections underperform.

**「Community discussion」** Commenters confirm frustration with non-compliant cheap devices that only work with non-compliant chargers due to missing resistor implementations, while others appreciate the standardization benefits despite the diagnostic complexity.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/darrylmorley/whatcable">GitHub - darrylmorley/ whatcable : macOS menu bar app that tells you...</a></li>
<li><a href="https://www.whatcable.uk/">WhatCable : Know what your USB - C cable can really do</a></li>
<li><a href="https://docs.rs/usbeehive/latest/usbeehive/">usbeehive - Rust</a></li>
<li><a href="https://packages.altlinux.org/en/sisyphus/srpms/usbeehive/">ALT Linux - sisyphus - usbeehive -0.11.0-alt1 - USB device and...</a></li>

</ul>
</details>

**Tags**: `#Hardware`, `#USB-C`, `#Power Delivery`, `#Open Source`, `#Software Engineering`

---

<a id="item-tech-news-3"></a>
### [NIST Deprecates RSA and ECC on P-384+ by 2028](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST has finalized a transition plan that deprecates RSA and elliptic-curve cryptography on P-384 and larger curves after December 31, 2028. This mandate requires affected systems to migrate to post-quantum algorithms by the deadline, regardless of current threat levels. The transition aims to future-proof cryptographic infrastructure against quantum computing threats.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** NIST has been developing post-quantum cryptography standards since 2016 to prepare for the threat quantum computers pose to current public-key algorithms. This transition follows the selection of four primary post-quantum algorithms in 2022. The goal is to ensure long-term security against future quantum computing capabilities.

**「Impact」** Software developers must audit and update their cryptographic libraries to support the new post-quantum algorithms by the end of 2028 to maintain compliance.

**「Community Discussion」** Users debated the feasibility of the 2028 deadline, with one commenter arguing that a two-year window is insufficient for the fast-moving security landscape, while another highlighted the value of the NIST JSON API as a monitoring tool.

**Tags**: `#cryptography`, `#post-quantum`, `#security`, `#standards`, `#software engineering`

---

<a id="item-tech-news-4"></a>
### [Intuitive Visual Guide to LLM Mechanics](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

Jonathan Huang published an intuitive and visual guide explaining the mechanics of Large Language Models, aiming to help developers and learners understand the underlying processes. The resource uses visualizations to demystify how models process and generate text, though some community members noted it lacks depth on complex reasoning tasks.

hackernews · jonathanhuang · Dec 30, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51120884)

**「Background」** Understanding Large Language Models requires grasping concepts like tokenization, attention mechanisms, and probabilistic generation. This guide serves as an educational tool to bridge the gap between abstract mathematical definitions and practical implementation.

**「Impact」** The guide provides a valuable entry point for software engineers and students to visualize internal model behaviors, potentially improving their ability to debug and optimize AI systems.

**「Community Discussion」** Users debated the guide's depth, with some arguing it oversimplifies complex reasoning tasks like calculating chemical reactions, while others recommended it as a good starting point despite its limitations.

**Tags**: `#llm`, `#artificial-intelligence`, `#education`, `#visualization`, `#software-engineering`

---

<a id="item-tech-news-5"></a>
### [Shrooms.md: a Claude Code skill that induces hallucination-like agent output](https://github.com/xraymemory/shrooms.md) ⭐️ 7.0/10

Shrooms.md is an open-source skill for Claude Code that injects unrelated material into an agent's context to push it toward hallucination-like, off-distribution output. It is aimed at developers who want to explore more creative or chaotic agent behavior without changing the underlying model. The project is a prompt-level skill file rather than a model release, and its effects are reported anecdotally by users rather than measured.

hackernews · idempotent\_ · Dec 30, 16:34 · [Discussion](https://news.ycombinator.com/item?id=51120843)

**「Background」** Shrooms.md is a Claude Code skill from a developer who goes by xraymemory that works by pumping disparate material — Upanishads, tax law, bird calls — into an agent's context. That places it in the broader line of prompt-level attempts to steer foundation models away from their default outputs.

**「Impact」** Because the intervention lives in a skill file, developers can apply it to an existing Claude Code setup without retraining or changing sampling parameters, though the resulting behavior is not independently characterized.

**「Community discussion」** Commenters described outputs ranging from an HTML/JS Serinette to GPT imagining what characters in math examples do between problems, with one calling the results entertaining. Others were more skeptical: one questioned the skill file's instruction that the agent should not "act high," and another asked how the approach compares with simply raising the temperature parameter.

<details><summary>References</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/xraymemorys-shroomsmd-recontextualizes-claude-agents-post-work">xraymemory&#x27;s &#x27;Shrooms.md&#x27; Recontextualizes Claude Agents Post ...</a></li>

</ul>
</details>

**Tags**: `#artificial-intelligence`, `#prompt-engineering`, `#agents`, `#hallucinations`, `#open-source`

---

<a id="item-tech-news-6"></a>
### [Ladybird releases Windows alpha for its from-scratch browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird has released a Windows alpha of its independent, from-scratch browser engine, giving Windows users an early build to test. The release is an alpha, so it is not yet a stable replacement for mainstream browsers.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an open-source browser engine built independently rather than derived from Chromium, the engine behind many mainstream browsers. That makes it one of the few alternatives to the dominant Chromium and Gecko/WebKit lineages.

**「Impact」** Windows users can now test Ladybird, but the alpha status means developers and users should treat it as experimental rather than a drop-in replacement for Chromium-based browsers.

**「Community discussion」** Commenters saw particular promise in Ladybird as an embeddable non-Chromium engine, with one reporting use as a render backend and another expecting Electron- or Tauri-like projects to adopt it. Others reported mixed early performance: some canvas and WebAssembly workloads felt slower than Chrome, while memory use rose with heavy sites and dropped after tabs were closed.

**Tags**: `#Ladybird`, `#web browser engine`, `#open source`, `#software engineering`, `#independent browser`

---

## AI Creator Radar

<a id="item-ai-creator-1"></a>
### [人工智能法草案初审 网安检测如何变成AI交付前提](https://news.google.com/rss/articles/CBMiYEFVX3lxTE9Jd2cwQXFOU1ZuWS1fLVU2eGRuTkpVejl1MmY1Wm9ZdmVTcFdSS3VkLUxjaHh1WjdVRWxaUGFyTXBoNmxuUzFBbUNfYWhEbXJxb0tpUS1zcExUWlFvUjF1Wg?oc=5) ⭐️ 8.0/10

中国人工智能法草案正在初审阶段，草案中若规定网络安全检测成为AI产品交付的前提条件，将重塑AI产品的合规与发布流程。这将对AI创作者和开发者产生实质性影响。

google\_news · 同花顺财经 · Dec 31, 03:44

**「为何现在值得关注」** 中国人工智能法草案的初审是一个重要的政策动向，若草案中规定网安检测为AI交付前提，将直接改变AI产品的合规门槛和发布流程。

**「可做角度」** 可做角度：探讨网络安全检测如何成为AI产品交付的前提条件，以及这对AI创作者和开发者的影响。

**Tags**: `#人工智能法`, `#网络安全`, `#AI监管`, `#产品合规`

---

<a id="item-ai-creator-2"></a>
### [China Publishes Anti-Spy Law Implementation Rules Covering AI, Drones, and Religious Activities](https://news.google.com/rss/articles/CBMi2gNBVV95cUxNUllkcGdNT0s4cEd5T2cxXzNfNVF6Qm0xM0R4bVdDdHBZUXZPV2N6R2g0ckFESEpRLTg1YWIzTVl4YzJvTUF4bXhUd2JyQTFWUTAtR3pPQTBQX0xsUEtabVpEeDVITU9PVHRFcFJqek5MTFhHTjRtdUg0cnJPbFYzTjhOMXk3QUEtNEdRVGZlZDNQTnVpLXNlMURBbGFfTTVYdlFOTWZ5Rk8xN0pxZEVNM09hYS0xWFZCY0xNaWlMcTdYNEZOQlhaVHFHTUdsTXBZN0NNRS0tM2cyNlZGeWgzSXV2Q2IzekdXUWJsOGR1ZXR4T2lxRUg0Q3J4QmtmQjVnZXZ6Mk5IZVBpcHBmeUx3NlBGYWhJSmFwRElrQmRVM1RTemRFdUZleWdfZ3BJZXhxMFF4U3l0R01rREU0dHNrNldZcmlqdXZoNjc3Rmh5bWZ3VENkeUdmSFVzbGdCQmc0OV9wX2dCQjdESk9qam1GaXpvU1AtZ1dHUnVEdkVZNlYwX2E1VC1iWk03bEd2emhleWxWNG5vVmtVYWF3UVEzbHV3ckQ0aThnTG5abm9zd3FWUTgwZTh3Y3NOa1VBQjFBalF6cDFhZGhjVlB5bUdDM0Z1MEtvWGE2V0E?oc=5) ⭐️ 8.0/10

China has published the Implementation Regulations of the Anti-Spy Law, explicitly incorporating artificial intelligence, drones, and religious activities into its scope. RFI reported the item on December 30, 2026, stating that the rules will take effect next February. The provided material does not detail the specific compliance obligations or enforcement measures for AI developers, drone operators, or religious organizations. The affected parties include Chinese AI developers and users, unmanned aerial vehicle operators, and entities conducting religious activities.

google\_news · RFI · Dec 30, 15:37

**「Why Now」** The regulation is newly published and explicitly expands the Anti-Spy Law to cover AI, making it a timely compliance topic; however, the specific impact on AI products and users remains unverified in the provided material.

**「Content Angle」** Suggested angle: Report on the implementation regulations' inclusion of AI in the Anti-Spy Law framework and outline the compliance concerns for Chinese AI developers and users, without asserting specific penalties or enforcement standards.

**Tags**: `#中国`, `#反间谍法`, `#人工智能`, `#法规`, `#政策`

---
{% endraw %}
