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

[![Research Harness coordinates reviewers and checks that the evidence still matches the draft before handoff.](assets/research-harness.png)](assets/research-harness.png)

<div class="entry-copy" markdown="1">

### Reuse or Rerun? Evidence-Guided Decisions in Multi-Agent Research

**Zhenyi Yi** and Yang Shen (equal contribution), Linrong Shi, Ziyi Zhao, Lijun Sun, and Qi Zhao

When two AI reviewers disagree about a result, can the team settle it with existing evidence, or does it need a new experiment? Our interactive demo lets visitors explore this question using predictions from a code search study on 765 CPython functions.

Visitors can remove one correct prediction and watch the reported gain drop from 53 to 52. Research Harness detects the change and blocks the team from passing on a paragraph reviewed against the original data.

Yang Shen and I ran the experiments, built the demo, and wrote the paper together. Submitted to the **AAMAS 2027 Demonstration Track**.

</div>
</div>

<div class="entry" markdown="1">

[![Three workers send messages before the receiver sees the question. Open the full figure.](assets/latent-preview.png)](assets/latent.png)

<div class="entry-copy" markdown="1">

### Tracing Private Facts Across Workers in One Round of Latent Communication

A model can name a film’s director yet fail to identify another film by the same director. When different agents supplied the records, which message needs improvement?

Before seeing the question, each agent sends a set of vectors fitted to reconstruct a summary of its private records. A coordinator reads the decoded notes. I change one agent’s records and test whether the coordinator can retrieve the updated fact and match it to another agent’s evidence.

I designed the study and am independently developing the evaluation pipeline and writing the paper. Planned submission to **ACL 2027**.

</div>
</div>

## Publications

<div class="entry" markdown="1">

[![At a warehouse junction, a robot yields to let a queue pass. Open the full figure.](assets/w3c-preview.png)](assets/w3c.png)

<div class="entry-copy" markdown="1">

### W3C: Learning Who-What-When Coordination for Heuristic Lifelong Multi-Agent Path Finding in Warehouse Automation

W3C learns which nearby robots should exchange information and when to adjust their priorities. An existing path planner then uses those priorities to route the robots through busy aisles and avoid collisions.

Across the Amazon and Symbotic warehouse maps, adding W3C to EPIBT increased the total number of completed tasks by **14.60%** over EPIBT alone.

As co-first author, I implemented the full system, designed and ran all experiments, including the ablations, and contributed to writing the paper.

Accepted to **AAMAS 2027 Findings**.

</div>
</div>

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

I built and maintain PowerMeet for IPFcn using TypeScript, React, and Electron. For the past year, officials have used the Windows app to time attempts, record judges’ decisions, and display live scores at powerlifting meets.

## Projects

### Auto Research Harness · In development

I’m integrating open-source tools to help coding agents consult previous results before launching new experiments. My goal is to avoid redundant runs and keep research codebases manageable.

## Education

**Southern University of Science and Technology** · Shenzhen, China  
Computer Science, undergraduate · Expected June 2028

## Technical Skills

Python, PyTorch, Transformers, LoRA fine-tuning, multi-GPU training, Docker, Git, TypeScript, React, and Electron.

## Teaching

**Digital Logic** · Teaching Assistant, SUSTech · 2026–27  
I design course materials and assessments for undergraduate students.

## Beyond Research

I serve as Vice President of the [SUSTech Alumni Fitness Club](https://aa.sustech.edu.cn/aorg/lists/cid/96.html). In April 2025, I won the men’s junior 105 kg class at the IPF South China regional meet, setting regional junior records with a 245 kg squat and a 233 kg deadlift. [Meet report](https://newshub.sustech.edu.cn/html/202504/46463.html)
