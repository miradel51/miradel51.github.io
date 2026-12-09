---
title: "Right Choice, Wrong Words: Calibrating Visual Decisions against Textual Priors"
collection: 
permalink: /publication/2026_aaai_mvel
excerpt: ''
date: 2026-12-01
author: Jiaxin Wang, <b>Mieradilijiang Maimaiti</b>*, Zhexin Li, and Wushour Silamu
conference: In The 41st Annual AAAI Conference on Artificial Intelligence <b>AAAI (2027)</b> (*=corresponding author)
venue: 'Montréal, Canada'
paperurl: 'https://openreview.net/forum?id=Cesxgg7f1P&referrer=%5BAuthor%20Console%5D(%2Fgroup%3Fid%3DAAAI.org%2F2027%2FConference%2FAuthors%23your-submissions)'
citation: '<br>
@inproceedings{jiaxin_aaai27,<br>
  title     = {Right Choice, Wrong Words: Calibrating Visual Decisions against Textual Priors},<br>
  author    = {Jiaxin Wang, Mieradilijiang Maimaiti, Zhexin Li, and Wushour Silamu},<br>
  year      = {2027},<br>
  booktitle = {{AAAI 2027}},<br>
  pages     = {},<br>
  doi       = {},<br>
  issn      = {2159-5399},<br>
}'

---
<h2><strong>Abstract</strong></h2>
Multimodal machine translation (MMT) models may prefer the image-consistent translation when comparing fixed candidates, yet generate a text-preferred interpretation without candidate support. 
On native CoMMuTE, across five off-the-shelf backbones, candidate-selection accuracy exceeds free-generation accuracy by 4.8--11.2 points, and 30.6--52.1\% of Rank-successful pairs still fail in FreeGen. 
We term this stable candidate-preference--generation dissociation the \emph{choice--generation mismatch}. To calibrate the candidate-preference side of this dissociation, 
we propose Margin-Adaptive Visual Evidence Learning (MVEL), a two-stage framework that calibrates image-conditioned target preferences against competing textual priors. 
Stage I performs image-conditioned translation fine-tuning. Stage II retains translation replay and introduces Visual Counterfactual Ranking, which enforces image-dependent preference reversals, and Prior-Conflict Override, which adapts the required margin to prior-conflict strength. 
Both calibration objectives use the same 124 Chinese-target paired ambiguity examples. Relative to matched Stage-I baselines, MVEL improves Rank by 8.1--17.8 percentage points, FreeGen by 6.4--9.7 points, and Joint Success by 6.6--11.0 points across five backbones on native CoMMuTE. 
Without UNPIE-specific training, tuning, or checkpoint selection, the same checkpoints improve Rank, FreeGen, and Joint Success by 4.8--8.2, 3.2--6.0, and 1.9--3.5 points, respectively, 
across three backbones on a 607-pair subset of German, French, and Korean visual puns; all nine gains remain significant after Holm correction ($p<0.001$). 
  Human evaluation further supports the CoMMuTE generation gains. However, Rank generally improves faster than FreeGen, and conditional realization among Rank-successful pairs does not improve consistently. MVEL therefore provides effective prior-adaptive visual preference calibration without closing the dissociation, leaving generative realization as a separate open challenge.

\[[PDF](https://openreview.net/forum?id=Cesxgg7f1P&referrer=%5BAuthor%20Console%5D(%2Fgroup%3Fid%3DAAAI.org%2F2027%2FConference%2FAuthors%23your-submissions))\] \[[Code](https://github.com/wangwangwangjiaxin/MVEL)\]
