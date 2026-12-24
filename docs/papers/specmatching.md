---
layout: page
title: "SpecMatching: Towards Real-Time Decoding of TeraQuop Regime Surface Codes"
permalink: /papers/specmatching.html
citation_title: "SpecMatching: Towards Real-Time Decoding of TeraQuop Regime Surface Codes"
citation_authors:
  - "Shirgure, Sumeet"
  - "Zhu, Yanzhang"
  - "Wu, Di"
  - "Niu, Siyuan"
citation_date: "2026/11/15"
citation_pdf_url: "https://sumeetshirgure.github.io/assets/pdfs/papers/specmatching.pdf"
---

**Authors:** Sumeet Shirgure, Yanzhang Zhu, Di Wu, Siyuan Niu (University of Central Florida)  
**Date:** November 15, 2026  
**Download:** [Full Paper (PDF)](https://sumeetshirgure.github.io/assets/pdfs/papers/specmatching.pdf) | [GitHub Repository](https://github.com/sumeetshirgure/specmatching)

### Abstract
Decoding the syndrome data generated during quantum error correction is essential to fault-tolerant quantum computing (FTQC). The leading candidate for fast and large-scale FTQC relies on superconducting qubits in a surface code, which produce syndromes every microsecond. Decoding must therefore run in real time with high throughput and low latency. The Minimum Weight Perfect Matching (MWPM) decoder is widely used for the surface code because of its accuracy. However, existing MWPM implementations do not meet the real-time requirements at the large distances necessary for billions of logical operations. We present SpecMatching, a speculative parallel MWPM design that accelerates decoding while maintaining exactness of matching. It decodes on a highly sparse speculated graph, which is rapidly built by a dedicated streaming preprocessor. It then solves MWPM on this graph in parallel, via divide-and-conquer and load balancing techniques.

Our architecture targets per round latency of less than a microsecond for distances up to $d=31$ using a configuration of just 9 standard CPU cores and specialized streaming hardware for preprocessing, which significantly reduces the compute requirements compared with prior implementations. These estimates are obtained using simulated component latencies. We also demonstrate how our speculative framework can extend to decoding during lattice surgery while preserving exactness. With respect to the PyMatching (v2) baseline, we report a potential latency improvement of 2.0× at distance $d=25$, and 2.5× at $d=31$, under a circuit-level noise rate of $$p=10^{-3}$$.

