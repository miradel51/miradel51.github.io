---
title: "PURE: Posterior-Preserving Uncertainty-Aware Routing with Evidential Selection and Verification for Multimodal RAG"
collection: 
permalink: /publication/2026_ipm_mRAG
excerpt: ''
date: 2026-11-29
author: Zihao Yin, <b>Mieradilijiang Maimaiti</b>, Yurong Qian, Tao Wang*
conference: In Information Processing and Management <b>(IPM, 2027)</b>  (*=corresponding author)
venue: ''
paperurl: 'https://www.sciencedirect.com/science/article/pii/S0306457326007685?dgcid=author'
citation: '<br>
@article{zihao_ipm2027,<br>
  title={PURE: Posterior-Preserving Uncertainty-Aware Routing with Evidential Selection and Verification for Multimodal RAG},<br>
  author={Zihao Yin, Mieradilijiang Maimaiti, Yurong Qian, Tao Wang},<br>
  journal = {Information Processing & Management},<br>
  volume = {64},<br>
  number = {3},<br>
  pages = {105378},<br>
  year = {2027},<br>
  issn = {0306-4573},<br>
  doi = {https://doi.org/10.1016/j.ipm.2026.105378},<br>
}'


---
<h2><strong>Abstract</strong></h2>
Retrieval-augmented generation (RAG) enhances large language models by integrating external knowledge, while multimodal RAG further extends this capability across heterogeneous evidence sources. However, effective multimodal RAG requires deciding which evidence paths should remain available before generation: hard routing may discard useful evidence, whereas ungated multi-path retrieval can introduce redundancy and conflict. We propose PURE, a posterior preserving uncertainty-aware routing framework that keeps plausible retrieval alternatives executable beyond the initial routing decision. PURE combines a variational information bottleneck (VIB)-regularized evidential router, a Dirichlet-concentration selector using an operational, nonBayesian action-preference surrogate with a fixed preference-budget penalty, and a matched method-blind large language model (LLM) verifier; posterior-derived signals guide candidate retention and deterministic non-LLM resolution but are not exposed to the verifier. We evaluate PURE on five in-domain and four out-of-domain benchmarks. The visual-evidence path is caption-mediated, using image titles and captions rather than raw pixels. In the primary T5-large end-to-end system comparison, PURE improves Natural Questions F1 from 49.46 to 57.64, HotpotQA F1 from 41.87 to 46.12, and WebQA ROUGE-L from 41.43 to 43.42 relative to the evaluated Hard nominal Top-2 configuration. Effects are heterogeneous: MMLU shows no statistically detectable difference, while SQuAD decreases significantly. On a separate frozen 900-query diagnostic, recorded candidate sets show nominal Top-2 OracleSet coverage of 58.78% for Hard versus 82.56% for PURE; single-route degeneration limits selector attribution. These results support treating routing uncertainty as a structured signal for controlling which evidence opportunities remain available downstream, rather than collapsing it prematurely into a single retrieval commitment.

\[[PDF](https://www.sciencedirect.com/science/article/pii/S0306457326007685?dgcid=author)\] \[[Code](https://github.com/ZihaoYin-China/PURE)\]
