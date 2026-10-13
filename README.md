<div align="center">

# 高分辨率地震目录与地震空区强震危险性分析

### High-Resolution Earthquake Catalog and Strong-Earthquake Hazard Analysis of Seismic Gaps

**ZHOU Yuxin** &nbsp;·&nbsp; Supervisor: **Prof. ZHANG Huai**

Department of Earth and Planetary Sciences, University of Chinese Academy of Sciences<br>
Doctor of Natural Science (Geodynamics) &nbsp;·&nbsp; January 2027

<br>

[![LaTeX](https://img.shields.io/badge/LaTeX-XeLaTeX-008080?style=flat-square&logo=latex&logoColor=white)](Thesis.tex)
[![Template](https://img.shields.io/badge/Template-ucasthesis-blue?style=flat-square)](https://github.com/mohuangrui/ucasthesis)
[![Language](https://img.shields.io/badge/Language-简体中文-c0392b?style=flat-square)](#thesis-structure)

<br>

**[📄 Read the thesis (PDF, 133 pages)](Thesis-Yuxin%20Zhou.pdf)**

</div>

<br>


---

## How to cite

The thesis builds on four papers. If any of them is useful to your work, please cite the paper rather than the thesis.

**TranSeis** (Chapter 3) — published
Zhou, Y., Zhang, H., Chen, S., Yuan, Z., Tan, C., Huang, F., Guo, Y., & Shi, Y. (2025). TranSeis: A high precision multitask seismic waveform detector. *Computers & Geosciences*, 196, 105867.
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.cageo.2025.105867-orange?style=flat-square)](https://doi.org/10.1016/j.cageo.2025.105867)

<details><summary>BibTeX</summary>

```bibtex
@article{zhou2025transeis,
  author  = {Zhou, Yuxin and Zhang, Huai and Chen, Shi and Yuan, Zheng and Tan, Chuanqi and Huang, Fei and Guo, Yicun and Shi, Yaolin},
  title   = {{TranSeis}: A high precision multitask seismic waveform detector},
  journal = {Computers \& Geosciences},
  volume  = {196},
  pages   = {105867},
  year    = {2025},
  doi     = {10.1016/j.cageo.2025.105867}
}
```
</details>

**Seismic-gap catalog and hazard** (Chapters 4 and 6) — preprint, revised manuscript in review
Zhou, Y., Zhang, H., Mousavi, S. M., Yin, G., He, P., Guo, Y., Yi, S., & Shi, Y. (2026). Juxtaposition of shallow reservoir-triggered seismicity and deep tectonic locking in the Qiaojia–Dongchuan seismic gap. *arXiv*, 2607.19606.
[![arXiv](https://img.shields.io/badge/arXiv-2607.19606-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.19606)

<details><summary>BibTeX</summary>

```bibtex
@article{zhou2026gap,
  author        = {Zhou, Yuxin and Zhang, Huai and Mousavi, S. Mostafa and Yin, Guangyao and He, Pei and Guo, Yicun and Yi, Shuang and Shi, Yaolin},
  title         = {Juxtaposition of shallow reservoir-triggered seismicity and deep tectonic locking in the {Qiaojia}--{Dongchuan} seismic gap},
  journal       = {arXiv preprint arXiv:2607.19606},
  year          = {2026},
  doi           = {10.48550/arXiv.2607.19606}
}
```
</details>

**b-value across mainland China** (Chapter 5) — preprint, in revision at *JGR: Solid Earth*
Zhou, Y., Zhang, H., & Mousavi, S. M. (2026). Spatiotemporal analysis for frequency–magnitude distribution of earthquakes across mainland China: Comparing classical and b-positive b-values across tectonic regimes. *arXiv*, 2609.20239.
[![arXiv](https://img.shields.io/badge/arXiv-2609.20239-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.20239)

<details><summary>BibTeX</summary>

```bibtex
@article{zhou2026bvalue,
  author  = {Zhou, Yuxin and Zhang, Huai and Mousavi, S. Mostafa},
  title   = {Spatiotemporal analysis for frequency--magnitude distribution of earthquakes across mainland {China}: Comparing classical and b-positive b-values across tectonic regimes},
  journal = {arXiv preprint arXiv:2609.20239},
  year    = {2026},
  doi     = {10.48550/arXiv.2609.20239}
}
```
</details>

**GraphRAG for earthquake catalogs** (Chapter 7) — published
Zhou, Y., Zhang, H., & Mousavi, S. M. (2026). Automatic knowledge graph construction and query for earthquake catalogs. *IEEE Access*.
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FACCESS.2026.3743834-orange?style=flat-square)](https://doi.org/10.1109/ACCESS.2026.3743834)
[![arXiv](https://img.shields.io/badge/arXiv-2607.24984-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.24984)

<details><summary>BibTeX</summary>

```bibtex
@article{zhou2026graphrag,
  author  = {Zhou, Yuxin and Zhang, Huai and Mousavi, S. Mostafa},
  title   = {Automatic knowledge graph construction and query for earthquake catalogs},
  journal = {IEEE Access},
  year    = {2026},
  doi     = {10.1109/ACCESS.2026.3743834}
}
```
</details>

---

## Abstract

This thesis builds a complete chain from raw seismic waveforms to strong-earthquake hazard assessment, with the **Qiaojia–Dongchuan seismic gap** (巧家–东川地震空区) on the Xiaojiang fault system as its focus.

- **TranSeis**, a multitask Transformer-based waveform detector, performs event detection and P/S phase picking in one pass. Trained on DiTing 1.0, it reaches 97.3 % P-wave and 87.5 % S-wave picking accuracy and generalizes to DiTing 2.0 and TXED.
- A **high-resolution earthquake catalog** for the gap is assembled with an ensemble of PhaseNet, EQTransformer and TranSeis, followed by GAMMA association and HypoInverse / HypoDD relocation. Over 200 days it recovers **5218 events** against 532 in the CENC network catalog and lowers the completeness magnitude from 1.8 to 1.29.
- A **nationwide b-value study** compares the classical and b-positive estimators across six tectonic sub-regions of mainland China using the CENC catalog from 1970 to 2024.
- **Hazard analysis** of the gap combines viscoelastic Coulomb stress loading from GNSS, rate-and-state triggering probability, a GNSS-constrained locking depth, and Boussinesq loading plus pore-pressure diffusion from the Baihetan reservoir. Shallow reservoir-triggered seismicity is shown to mask deep tectonic locking that has accumulated roughly 3 MPa since the 1733 earthquake.
- **GraphRAG** turns raw catalogs into a knowledge graph that can be queried in natural language, tested on the Qiaojia, Ridgecrest and Maduo sequences with Luding as a hold-out.

## Highlights

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Img/ts_arch.jpg" alt="TranSeis architecture"><br>
      <sub><b>Ch. 3 · TranSeis.</b> Encoder, RNN, BiLSTM, Transformer and local-attention blocks feed two decoders for event detection and P/S phase picking.</sub>
    </td>
    <td align="center" width="50%">
      <img src="Img/gap_fig2.jpg" alt="High-resolution catalog of the Qiaojia–Dongchuan gap"><br>
      <sub><b>Ch. 4 · High-resolution catalog.</b> 5218 events over 200 days against 532 in the network catalog, with magnitude–frequency statistics, depth sections and the reservoir-level time series.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Img/gap_fig3.jpg" alt="Relocated seismicity and the candidate asperity"><br>
      <sub><b>Ch. 4 · Hidden asperity.</b> Relocated hypocentres along the fault, cross sections through the candidate asperity, and 3-D views beneath the Baihetan reservoir.</sub>
    </td>
    <td align="center" width="50%">
      <img src="Img/bv_fig1.jpg" alt="Mainland China seismicity 1970–2024"><br>
      <sub><b>Ch. 5 · b-value across mainland China.</b> The CENC catalog from 1970 to 2024, the sub-regions analysed, and magnitude-type statistics.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Img/cee_fig5.jpg" alt="Coulomb stress rate and triggering probability"><br>
      <sub><b>Ch. 6 · Hazard.</b> Viscoelastic Coulomb stress loading rate, rate-and-state triggering probability, their correlation, and the spatial and temporal b-value.</sub>
    </td>
    <td align="center" width="50%">
      <img src="Img/readme/kg_pipeline.png" alt="GraphRAG pipeline and knowledge graph"><br>
      <sub><b>Ch. 7 · GraphRAG.</b> Fully automatic indexing of a raw catalog into a knowledge graph with Leiden communities, then global and local retrieval for natural-language queries.</sub>
    </td>
  </tr>
</table>

## Thesis structure

| Ch. | Title | File | Notes |
|:---:|-------|------|-------|
| 1 | 绪论 — Introduction | [`Tex/Chap_Intro.tex`](Tex/Chap_Intro.tex) | Background, state of the art, five scientific questions |
| 2 | 基础理论与方法 — Theory and methods | [`Tex/Chap_Background.tex`](Tex/Chap_Background.tex) | Phases, deep learning, CFS, rate-and-state, b-value estimators, KG / RAG |
| 3 | TranSeis：多任务地震波形预训练模型 | [`Tex/Chap_TranSeis.tex`](Tex/Chap_TranSeis.tex) | Published in *Computers & Geosciences* (2025) |
| 4 | 巧家–东川地震空区高精度地震目录构建 | [`Tex/Chap_Catalog.tex`](Tex/Chap_Catalog.tex) | 5218 events vs. 532 (CENC); preprint [arXiv:2607.19606](https://arxiv.org/abs/2607.19606) |
| 5 | 中国大陆 b 值时空演化与 b-positive 估计器评估 | [`Tex/Chap_Bvalue.tex`](Tex/Chap_Bvalue.tex) | In revision at *JGR: Solid Earth*; preprint [arXiv:2609.20239](https://arxiv.org/abs/2609.20239) |
| 6 | 巧家–东川地震空区强震危险性分析 | [`Tex/Chap_Hazard.tex`](Tex/Chap_Hazard.tex) | CFS 7–10 kPa/yr; triggering probability 0.51; preprint [arXiv:2607.19606](https://arxiv.org/abs/2607.19606) |
| 7 | 面向地震目录的知识图谱自动构建与自然语言查询 | [`Tex/Chap_GraphRAG.tex`](Tex/Chap_GraphRAG.tex) | Published in *IEEE Access* (2026) |
| 8 | 总结与展望 — Conclusions and outlook | [`Tex/Chap_Conclusion.tex`](Tex/Chap_Conclusion.tex) | Contributions, innovations, outlook |

**Appendices** ([`Tex/Appendix.tex`](Tex/Appendix.tex))

- **A** TranSeis hyperparameters and training logs
- **B** Qiaojia–Dongchuan catalog processing: 3-D velocity model, HypoDD, magnitude formula, b-value parameters
- **C** Supplementary b-value figures and sensitivity tables
- **D** GraphRAG configuration and seismology-oriented prompt modifications

## Repository layout

```
.
├── Thesis.tex              # root document: \documentclass[oneside]{Style/ucasthesis}
├── Tex/
│   ├── Frontinfo.tex       # cover metadata (title, author, advisor, degree, date)
│   ├── Frontmatter.tex     # 中英文摘要
│   ├── Prematter.tex       # symbol list
│   ├── Mainmatter.tex      # chapter inputs and per-chapter numbering
│   ├── Chap_*.tex          # the eight chapters
│   ├── Appendix.tex        # appendices A–D
│   └── Backmatter.tex      # acknowledgements, CV and publication list
├── Img/                    # figures: ts_* TranSeis · gap_* seismic gap · bv_* b-value · kg_* GraphRAG
│   └── readme/             # raster copies used only by this README
├── Biblio/
│   ├── ref.bib             # bibliography (136 entries)
│   └── gb*7714*            # GB/T 7714-2015 styles shipped with the template
├── Style/                  # ucasthesis class and artratex / artracom packages (template, keep pristine)
├── artratex.sh / .bat      # upstream build scripts
└── Thesis-Yuxin Zhou.pdf   # latest compiled snapshot
```


## Editing conventions

- **Content lives in** `Tex/`, `Img/` and `Biblio/ref.bib`. Everything under `Style/`, the GB/T 7714 style files in `Biblio/` and `Img/ucas_logo.pdf` are template territory and stay exactly as upstream ships them.
- The manuscript is written in **简体中文**. English appears only for technical terms and proper nouns such as TranSeis, DiTing and HypoDD.
- Every figure and table carries a bilingual `\bicaption{中文}{English}`. Multi-panel figures use `subfigure`, tables follow the three-line rule, and cross-references use `~\ref{}` / `~\eqref{}`.


## Acknowledgement

To those who walked before me and lit the way, and to the kind souls whose guidance and inspiration have been a gift along my journey. To my friends and my family, thank you for the patience and the laughter. To the best Yubei and the best me.

## License

The manuscript, figures and data tables are © ZHOU Yuxin, all rights reserved. Template files under `Style/` and `Biblio/` keep their original GPL v3 licence.

*Manuscript in preparation for the November 2026 defense.*
