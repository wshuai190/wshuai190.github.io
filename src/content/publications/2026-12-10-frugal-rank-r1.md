---
title: "Frugal Rank-R1: Low-Compute Self-Distillation for Reasoning-Based Re-Ranking"
collection: publications
permalink: /publication/2026-12-10-frugal-rank-r1
date: 2026-12-10
page_type: "Short"
venue: 'Accepted ECIR 2027 (Short Paper)'
citation: 'Zheng Yao, Shuai Wang and Guido Zuccon. 2026. Frugal Rank-R1: Low-Compute Self-Distillation for Reasoning-Based Re-Ranking. Accepted to ECIR 2027 (Short Paper).'
topic: 'retrieval'
---
## Abstract
Reasoning-based re-rankers such as Rank-R1 achieve strong ranking effectiveness through reinforcement learning (RL), but at substantial training cost. We investigate whether effective relevance reasoning can be learned with much less compute. An analysis of Rank-R1 rationales reveals recurring reasoning errors in query interpretation, passage assessment, and comparison of competing candidates. We use these observations to design an instructed reasoning prompt and train Frugal Rank-R1 through error-informed self-distillation on 2,000 queries. Frugal Rank-R1 requires only 0.26–0.97 H100 GPU-hours for rationale generation and fine-tuning, compared to 288–480 H100 GPU-hours for the reported Rank-R1 training runs. Improvements are not limited to training efficiency: on BRIGHT, Frugal Rank-R1 improves mean nDCG@10 over Rank-R1 across all three backbone sizes, while achieving competitive ranking effectiveness on TREC DL at 7B and 14B. It also reduces flagged reasoning errors, particularly at 14B, and produces more comprehensive rationales that make incorrect passage selections easier to diagnose. Our work suggests that error-informed self-distillation can provide a much cheaper alternative to RL for reasoning-based re-ranking while improving reasoning inspectability.
