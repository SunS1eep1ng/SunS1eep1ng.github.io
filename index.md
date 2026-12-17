---
layout: default
title: Zhenyi Yi
---

## About Me

I’m a third-year computer science undergraduate at the Southern University of Science and Technology (SUSTech), where I work with Prof. Yuhui Shi.

### Research Interests

My research interests include `Multi-LLM Collaboration`, `Multi-Agent Coordination`, `Multi-Agent Path Finding (MAPF)`, and `Model Simplification and LLM Applications`.

## Ongoing Research

<div class="entry" markdown="1">

[![Three workers send messages before the receiver sees the question. Open the full figure.](assets/latent-preview.png)](assets/latent.png)

<div class="entry-copy" markdown="1">

### What Survives One Round of Latent Communication? Sending Private Evidence Before Workers See the Question

I adapted five tasks so that three language-model agents each see different evidence and send one message before any of them knows the question. By changing one agent’s evidence and keeping the other two messages fixed, I can test whether the receiver uses the changed fact.

On arithmetic problems requiring all three sources, Qwen3-4B answered both versions correctly in **48 of 51 pairs** with aligned hidden states and **47 of 51** with the original token embeddings.

I conceived the project and am independently carrying out the experiments and writing the manuscript. I plan to submit it to **ACL 2027**.

</div>
</div>

<div class="entry" markdown="1">

[![At a warehouse junction, a robot yields to let a queue pass. Open the full figure.](assets/w3c-preview.png)](assets/w3c.png)

<div class="entry-copy" markdown="1">

### W3C: Learning Who-What-When Coordination for Heuristic Lifelong Multi-Agent Path Finding in Warehouse Automation

W3C learns which nearby robots should exchange information and when to adjust their priorities. An existing path planner then uses those priorities to route the robots through busy aisles and avoid collisions.

Across the Amazon and Symbotic warehouse maps, adding W3C to EPIBT increased the total number of completed tasks by **14.60%** over EPIBT alone.

As co-first author, I implemented the full system, designed and ran all experiments, including the ablations, and contributed to writing the paper. The manuscript is **under review at AAMAS 2027**.

</div>
</div>

## Publications

<div class="entry" markdown="1">

[![Diagram comparing subagent and agent-team coordination](assets/agent-coordination.png)](https://arxiv.org/abs/2603.29632)

<div class="entry-copy" markdown="1">

### [An Empirical Study of Multi-Agent Collaboration for Automated Research](https://arxiv.org/abs/2603.29632)

Yang Shen, **Zhenyi Yi**, Ziyi Zhao, Lijun Sun, Dongyang Li, Chin-Teng Lin, and Yuhui Shi

We compared a single agent, parallel subagents, and a team of specialists editing a language-model training script. With the same training budget per candidate, parallel subagents produced the most valid proposals and had the lowest crash rate.

I designed and ran all experiments and contributed to writing the paper. Accepted at the *International Conference on Swarm Intelligence (ICSI), 2026*.

[PDF (arXiv)](https://arxiv.org/pdf/2603.29632) · [Code](https://github.com/yshenfab/MAAR)

</div>
</div>

<div class="entry" markdown="1">

[![OpenArm mobile manipulation prototype and laboratory workspace](assets/openarm.png)](https://arxiv.org/abs/2608.07154)

<div class="entry-copy" markdown="1">

### [Representation Handoffs for OpenArm-Based Laboratory Mobile Manipulation](https://arxiv.org/abs/2608.07154)

Yang Shen, Chonghao Cheng, Ziyi Zhao, Jialuo Zhu, **Zhenyi Yi**, Qi Zhao, Jian Yang, Yuhui Shi, and Chin-Teng Lin

The prototype translates language instructions into robot skills and motion goals for a mobile platform with two OpenArm manipulators. Startup checks and dry runs exposed missing calibration and incomplete object models before physical execution.

Accepted at *[From Perception to Action](https://rcba-workshop.github.io/rss2026/accepted-papers.html), Robotics: Science and Systems Workshop, 2026*

[PDF (arXiv)](https://arxiv.org/pdf/2608.07154) · [OpenReview](https://openreview.net/forum?id=aecUusZZ4H) · [Code](https://github.com/yshenfab/xEI)

</div>
</div>

<div class="entry" markdown="1">

[![Figure 3 from the paper. From left to right, 100, 200 and 300 robots form the same apple shape.](assets/formation.png)](assets/formation.png)

<div class="entry-copy" markdown="1">

### Decentralized Shape Formation for Robot Swarms with Limited Local Interactions

Yang Shen, Linrong Shi, Honglin Jin, **Zhenyi Yi**, Ziyi Zhao, Yuhui Shi, and Chin-Teng Lin

Each robot exchanges target locations with nearby robots, resolves competing claims, and can swap targets to shorten its path. In **all 750 fixed-density simulations**, swarms of 50–500 robots formed the specified shape within the time limit, with one robot at each target.

Accepted at the *IEEE Symposium Series on Computational Intelligence (SSCI 2027)*. Proceedings forthcoming.

</div>
</div>

## Work Experience

### PowerMeet · Freelance Software Developer

**IPFcn** · August 2025–present

I build and maintain PowerMeet for IPFcn using TypeScript, React, and Electron. Competition officials use the Windows app to time attempts, record results, and show live scores to spectators.

## Education

**Southern University of Science and Technology** · Shenzhen, China  
Computer Science, undergraduate · Expected June 2028

## Teaching

**Digital Logic** · Teaching Assistant, SUSTech · 2026–27  
I design course materials and assessments for undergraduate students.

## Beyond Research

I serve as Vice President of the [SUSTech Alumni Fitness Club](https://aa.sustech.edu.cn/aorg/lists/cid/96.html). In April 2025, I won the men’s junior 105 kg class at the IPF South China regional meet, setting regional junior records with a 245 kg squat and a 233 kg deadlift. [Meet report](https://newshub.sustech.edu.cn/html/202504/46463.html)
