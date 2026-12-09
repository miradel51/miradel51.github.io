---
title: "Seeing Is Not Always Believing: Verified Selective Visual Conditioning for Multimodal Translation"
collection: 
permalink: /publication/2026_aaai_vvt
excerpt: ''
date: 2026-12-01
author: Zhexin Li, <b>Mieradilijiang Maimaiti</b>*, Jiaxin Wang, Yi Chen, Yu Pei, and Wushour Silamu
conference: In The 41st Annual AAAI Conference on Artificial Intelligence <b>AAAI (2027)</b> (*=corresponding author)
venue: 'Montréal, Canada'
paperurl: 'https://openreview.net/forum?id=LeaxcbZGq0&referrer=%5BAuthor%20Console%5D(%2Fgroup%3Fid%3DAAAI.org%2F2027%2FConference%2FAuthors%23your-submissions)'
citation: '<br>
@inproceedings{zhexin_aaai27,<br>
  title     = {Seeing Is Not Always Believing: Verified Selective Visual Conditioning for Multimodal Translation},<br>
  author    = {Zhexin Li, Mieradilijiang Maimaiti, Jiaxin Wang, Yi Chen, Yu Pei, and Wushour Silamu},<br>
  year      = {2027},<br>
  booktitle = {{AAAI 2027}},<br>
  pages     = {},<br>
  doi       = {},<br>
  issn      = {2159-5399},<br>
}'

---
<h2><strong>Abstract</strong></h2>
Multimodal machine translation (MMT) incorporates images as complementary context to support translation. 
However, current MMT approaches typically condition target generation directly on the entire image, even when visual context is unnecessary or unreliable. 
These approaches face two key limitations: they do not determine when visual evidence should influence translation, and they may allow irrelevant or unreliable visual content to affect generation. 
To this end, we propose Visual-Claim Verification-guided Translation (VVT), a framework that determines when verified visual evidence should influence translation and what evidence to transfer. 
VVT first extracts visual claims grounded in the source sentence, then verifies each claim against the corresponding image, and finally converts only image-supported claims into compact textual evidence for translation. 
When VVT extracts no candidate claim, or none is verified as supported, it falls back to source-only translation. To learn this selective behavior, VVT jointly optimizes source-only translation, evidence-conditioned translation, and same-image counterfactual claim verification. 
Experiments on M3-AmbigCaps, WMT Visual Genome, and Multi30K across 13 translation directions show that VVT consistently outperforms text-only and whole-image multimodal baselines and significantly outperforms strong prior MMT systems across multiple evaluation metrics. 
Further analyses show that VVT filters unsupported evidence, responds to mismatched images, remains robust under visual perturbations, and relies more on visual input during verification.

\[[PDF](https://openreview.net/forum?id=LeaxcbZGq0&referrer=%5BAuthor%20Console%5D(%2Fgroup%3Fid%3DAAAI.org%2F2027%2FConference%2FAuthors%23your-submissions))\] \[[Code](https://github.com/lizhexin0118/VVT)\]
