---
title: "MPQ: A Message-Passing View of Post-Training Quantization"
collection: publications
permalink: /publications/mpq/
excerpt: 'A message-passing approach to post-training quantization for large language models.'
date: 2026-09-26
venue: 'NeurIPS 2026'
venueurl: 'https://neurips.cc'
paperurl: 'https://arxiv.org/pdf/2610.32127'
githuburl: 'https://github.com/poseidonchan/MPQ'
authors: 'Yanshuo Chen, Chenxi Liu, Reza Shirkavand, Heng Huang'
figure: '/images/cscr.png' 
highlight: false
---
Post-training quantization (PTQ) is a key technique for efficiently deploying large language models, as it compresses weights into low-bit representations without retraining. Existing PTQ solvers, including GPTQ, LDLQ, and block coordinate descent, commit each weight block to a single codeword before its neighbors are considered, leaving near-optimal alternatives unexplored. In this work, we cast row-wise PTQ as posterior inference over discrete codebooks, in which existing solvers correspond to a zero-temperature, hard-decision limit retaining only the top codeword per block. We propose Message-Passing Quantization (MPQ), which preserves soft posterior information across blocks during inference and commits to hard codewords only at the output stage. MPQ first uses vector approximate message passing to compute approximate blockwise posteriors, then refines a hard-decision initialization by exact block coordinate descent. Across 2-bit lattice and 3- and 4-bit scalar quantization on dense language models from Llama, Qwen, and Mistral families, MPQ improves perplexity and zero-shot accuracy over strong hard-decision baselines, and composes favorably with preprocessing techniques such as activation-aware scaling and incoherence processing.

