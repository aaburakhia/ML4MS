---
layout: default
title: "Keeping Score: How Benchmarks Changed What 'State of the Art' Means in Materials AI"
date: 2026-12-01
categories: [Benchmarks, Fundamentals, Strategy]
---

# Keeping Score: How Benchmarks Changed What “State of the Art” Means in Materials AI

Why the least glamorous corner of machine learning, shared tests and leaderboards, is the reason we can finally trust the numbers.

By Ahmed Aburakhia \| Mechanical and Materials Engineer

## The Question Every Engineer Should Ask

When someone shows me a machine learning model for materials, I have one question: how do you know it works?

Not “what is your accuracy on your test set.” Not “which journal published it.” I want to know what happens when the model faces the same exam everyone else took, graded by someone other than the author.

I learned to ask this question in mechanical engineering, not machine learning. In the simulation world I come from, you never trusted an FEA result because the software was expensive or the mesh looked pretty. You trusted it because the method had been verified against known solutions and validated against physical tests. There is a whole discipline for this: the ASME V&V standards for verification and validation, and the benchmark problems that NAFEMS has published for decades. A solver that could not reproduce the benchmark did not get used. End of discussion.

For most of its first decade, machine learning for materials science had no such culture. That is finally changing, and it is the most important thing that has happened to the field. Not a new architecture. Not a bigger model. A scoreboard.

## The Problem: A Field Full of Ungradeable Claims

Here is how a typical materials ML paper worked for years. A group collects or generates a dataset, trains a model, holds out a slice of that data for testing, reports an error metric, and declares state of the art.

Every part of that recipe was the author’s choice. Which dataset. Which split. Which metric. Which baselines to bother comparing against. Two papers could both claim to be “best” while testing on different data with different metrics, which meant neither claim meant anything.

Imagine if every manufacturer of pressure gauges calibrated against their own private reference weight and then advertised accuracy to four decimal places. Technically true. Practically useless. You would not put that gauge in a plant.

This was not dishonesty. It was just immaturity. The field was young, moving fast, and nobody had built the shared infrastructure that makes results comparable. Mechanical engineering built that infrastructure generations ago. Materials AI was still waiting for it.

## 2020: Matbench Gives the Field a Common Exam

The first serious fix arrived in 2020, when a team at the Materials Project and Lawrence Berkeley National Laboratory published Matbench (Dunn et al., npj Computational Materials): a curated suite of 13 materials property prediction tasks with fixed train-test splits, a common evaluation protocol, and an automated reference algorithm called Automatminer to set a baseline nobody had an excuse to fall below.

The design choices mattered more than the tasks themselves. The splits were fixed, so nobody could shop for a lucky one. The protocol was automated, so results were reproducible. The leaderboard was public, so claims could be checked by anyone, including skeptics like me.

Matbench covered the “homework” version of the problem: predict a property for a known material. It standardized how the field graded itself, and papers that ignored it started to look evasive. That is exactly what a benchmark is supposed to do.

## 2023: Matbench Discovery Tests the Real Job

Homework is one thing. The real job of materials AI is discovery: sorting through thousands of candidate compositions and structures to find the few that are actually stable and worth a closer look.

In 2023, Janosh Riebesell and colleagues raised the bar with Matbench Discovery (arXiv:2308.14920). Instead of asking models to predict properties of materials we already know, it asks the question a discovery program actually asks: here is a set of unseen candidate crystals, rank them by stability. Which ones sit on the convex hull, meaning they are thermodynamically stable, and which ones will decompose into something else?

This is a much harder exam, and a much more honest one. A model can have excellent average error on known materials and still be a poor discovery tool, because discovery is about ranking the unfamiliar, not interpolating the familiar.

The result is a live, public leaderboard where the new generation of universal interatomic potentials, models like M3GNet, CHGNet, and the MACE family I wrote about in The Death of the Lookup Table, face the same test under the same rules. For the first time, “which model should I actually use for screening?” has an answer that does not depend on whose marketing you read.

## Why This Matters More Than Any Single Model

Here is my perspective, from the mechanical engineering side of the fence.

Benchmarks are trust infrastructure. Nobody remembers the ASME V&V standards with excitement, but they are the reason a simulation result can survive a design review. Matbench and Matbench Discovery play the same role for materials AI. They convert a model from an anecdote into a measurement.

They change what “state of the art” means. Before, it meant “best on my test.” Now it means “best on the test we all agreed to take.” That single shift does more for credibility than any architecture paper, because it makes progress cumulative. Each new model has to beat real numbers, not straw men.

They tell you what to ask before you trust a model. Which leaderboard is it on? Which version of the benchmark? What does it do well and where does it sit in the pack? A model whose authors avoid the shared exam is telling you something.

They set the stage for what comes next. The reason the field could move to foundation models, one potential trained across the entire periodic table, is that we finally had a way to know whether such a thing actually worked. The scoreboard came first. The headline models came after. That ordering is not a coincidence, and it is the subject of the next essay in this series.

## One Caveat, Because There Is Always a Caveat

Leaderboards are necessary but not sufficient. A benchmark is a frozen snapshot of a distribution, and fields learn to overfit their benchmarks the way students learn to overfit past exams. A top leaderboard ranking is evidence a model deserves your attention. It is not evidence the model is right for your alloy, your service conditions, your failure modes. That still takes validation against your own data and, when the stakes are high, physical testing.

Which is, of course, exactly how mechanical engineers have treated simulation all along. Materials AI is not inventing a new discipline here. It is finally adopting an old one. And that is what growing up looks like.

### 🔗 References

- Dunn, A., Wang, Q., Ganose, A., Dopp, D., Jain, A. Benchmarking materials property prediction methods: the Matbench test set and Automatminer reference algorithm. npj Computational Materials (2020). https://www.nature.com/articles/s41524-020-00406-3
- Riebesell, J. et al. Matbench Discovery: A framework to evaluate machine learning crystal stability predictions. arXiv:2308.14920. https://arxiv.org/abs/2308.14920
- Matbench leaderboard: https://matbench.materialsproject.org/
- Matbench Discovery leaderboard: https://matbench-discovery.materialsproject.org/

This essay is part of an ongoing series tracing machine learning in materials science and mechanical engineering from its beginnings to today. Previous: [From Guessing to Knowing](https://aaburakhia.github.io/ML4MS/2026/01/04/history-of-materials-ai/). Next: the foundation model era.
