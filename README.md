<div align="center">

# 高分辨率地震目录与地震空区强震危险性分析

### High-Resolution Earthquake Catalog and Strong-Earthquake Hazard Analysis of Seismic Gaps

**ZHOU Yuxin** &nbsp;·&nbsp; Supervisor: **Prof. ZHANG Huai**

Department of Earth and Planetary Sciences, University of Chinese Academy of Sciences<br>
Doctor of Natural Science (Geodynamics) &nbsp;·&nbsp; January 2027

<br>

[![LaTeX](https://img.shields.io/badge/LaTeX-XeLaTeX-008080?style=flat-square&logo=latex&logoColor=white)](Thesis.tex)
[![Template](https://img.shields.io/badge/Template-ucasthesis-blue?style=flat-square)](https://github.com/mohuangrui/ucasthesis)
[![Bibliography](https://img.shields.io/badge/Bibliography-GB%2FT%207714--2015-6a5acd?style=flat-square)](Biblio/ref.bib)
[![Built on](https://img.shields.io/badge/Built%20on-Overleaf-47A141?style=flat-square&logo=overleaf&logoColor=white)](#building)
[![Language](https://img.shields.io/badge/Language-简体中文-c0392b?style=flat-square)](#thesis-structure)

<br>

**[📄 Read the thesis (PDF, 133 pages)](Thesis-Yuxin%20Zhou.pdf)**

</div>

<br>

<p align="center">
  <img src="Img/gap_fig1.jpg" width="88%" alt="Tectonic setting of the Qiaojia–Dongchuan seismic gap">
</p>
<p align="center"><sub>
Seismic gaps along the Xianshuihe–Xiaojiang fault system (a), the temporary and broadband network deployed around the Qiaojia–Dongchuan gap over the GNSS dilation-rate field (b), and the latitude–depth distribution of seismicity (c).
</sub></p>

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
| 4 | 巧家–东川地震空区高精度地震目录构建 | [`Tex/Chap_Catalog.tex`](Tex/Chap_Catalog.tex) | 5218 events vs. 532 (CENC); b = 0.86 ± 0.01 |
| 5 | 中国大陆 b 值时空演化与 b-positive 估计器评估 | [`Tex/Chap_Bvalue.tex`](Tex/Chap_Bvalue.tex) | In revision at *JGR: Solid Earth* |
| 6 | 巧家–东川地震空区强震危险性分析 | [`Tex/Chap_Hazard.tex`](Tex/Chap_Hazard.tex) | CFS 7–10 kPa/yr; triggering probability 0.51 |
| 7 | 面向地震目录的知识图谱自动构建与自然语言查询 | [`Tex/Chap_GraphRAG.tex`](Tex/Chap_GraphRAG.tex) | Published in *IEEE Access* (2026) |
| 8 | 总结与展望 — Conclusions and outlook | [`Tex/Chap_Conclusion.tex`](Tex/Chap_Conclusion.tex) | Contributions, innovations, outlook |

**Appendices** ([`Tex/Appendix.tex`](Tex/Appendix.tex))

- **A** TranSeis hyperparameters and training logs
- **B** Qiaojia–Dongchuan catalog processing: 3-D velocity model, HypoDD, magnitude formula, b-value parameters
- **C** Supplementary b-value figures and sensitivity tables
- **D** GraphRAG configuration and seismology-oriented prompt modifications

## Related publications

**Published**

- **Zhou, Y.**, Zhang, H., Chen, S., Yuan, Z., Tan, C., Huang, F., Guo, Y., Shi, Y. (2025). TranSeis: A high precision multitask seismic waveform detector. *Computers & Geosciences*, 196, 105867. [doi:10.1016/j.cageo.2025.105867](https://doi.org/10.1016/j.cageo.2025.105867)
- **Zhou, Y.**, Zhang, H., Mousavi, S. M. (2026). Automatic Knowledge Graph Construction and Query for Earthquake Catalogs. *IEEE Access*. [doi:10.1109/ACCESS.2026.3743834](https://doi.org/10.1109/ACCESS.2026.3743834)

**Under review**

- **Zhou, Y.**, Zhang, H., Mousavi, S. M., Yin, G., He, P., Guo, Y., Yi, S., Shi, Y. Shallow Reservoir-Triggered Seismicity Masks Deep Tectonic Locking in a Mature Seismic Gap. *(revised manuscript in review)*
- **Zhou, Y.**, Zhang, H., Mousavi, S. M. Spatiotemporal Analysis for Frequency–Magnitude Distribution of Earthquakes Across Mainland China: Comparing Classical b-value and b-positive Across Tectonic Regimes. *Journal of Geophysical Research: Solid Earth* *(in revision)*

**Patent application**

- Zhang, H., **Zhou, Y.**, Chen, S., Guo, Y., Yin, G. 一种基于深度学习的微弱震相识别方法 (A deep-learning method for weak seismic-phase recognition). Chinese invention patent, filed 10 July 2026.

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

## Building

The canonical build runs on **Overleaf** with XeLaTeX + bibtex and the Fandol CJK fonts. This repository is the Overleaf project itself, so every push to `master` is picked up there directly.

A local build uses the upstream script shipped with the template:

```sh
./artratex.sh xa Thesis
```

Local TeX installations typically fall back to the system Chinese fonts (for example Songti on macOS), which changes line breaking and pagination. Page numbers quoted from the Overleaf build will therefore not match a local build unless the Fandol fonts are installed.

## Editing conventions

- **Content lives in** `Tex/`, `Img/` and `Biblio/ref.bib`. Everything under `Style/`, the GB/T 7714 style files in `Biblio/` and `Img/ucas_logo.pdf` are template territory and stay exactly as upstream ships them.
- The manuscript is written in **简体中文**. English appears only for technical terms and proper nouns such as TranSeis, DiTing and HypoDD.
- Every figure and table carries a bilingual `\bicaption{中文}{English}`. Multi-panel figures use `subfigure`, tables follow the three-line rule, and cross-references use `~\ref{}` / `~\eqref{}`.
- Figures are added as PDF for vector plots and JPG at about 300 dpi for maps and rasters, with lowercase ASCII file names prefixed by their source paper.
- Overleaf and local git share one `master` branch. Pull with `git pull --rebase origin master` before editing locally so Overleaf-side changes are never overwritten.

## Credits

- Thesis template: [ucasthesis](https://github.com/mohuangrui/ucasthesis) by Huangrui Mo, released under the GNU GPL v3.
- This work was supported by the National Key R&D Program of China (2023YFC3007303), the NSFC Joint Fund (U2039207) and the NSFC Young Scientists Fund (42104054).

## License

The manuscript, figures and data tables are © ZHOU Yuxin, all rights reserved. Template files under `Style/` and `Biblio/` keep their original GPL v3 licence.

*Manuscript in preparation for the January 2027 defense.*
