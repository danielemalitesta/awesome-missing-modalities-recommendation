<div align="center">

# Awesome Missing Modalities in Recommendation

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/danielemalitesta/awesome-missing-modalities-recommendation)](https://github.com/danielemalitesta/awesome-missing-modalities-recommendation/commits)

**A curated list of papers on handling missing modalities in multimodal recommender systems.**

</div>

---

## 📖 Overview

Multimodal recommender systems (MRSs) use item content such as product images, descriptions, audio tracks, and videos to build better user and item representations. However, real-world multimodal data is often **incomplete**: an image may be corrupted or unavailable, a description missing or very noisy.

Existing solutions to handle missing modalities in recommendation fall into two families:

- **In-training approaches** handle missing modalities within the end-to-end training of a specific recommender, either by learning to generate the missing features or by making the model robust to their absence.
- **Pre-processing (model-agnostic) approaches** impute the missing features before training, from the available features of the same modality (*unimodal* imputation) or of other modalities (*cross-modal* imputation), so the completed features can feed **any** downstream recommender.

This list collects work from both families. If you know of approaches that fit neither, feel free to propose a new category.

---

## 🎉 News

- [2026.12]🎯[Update]: We release **Awesome Missing Modalities in Recommendation** with 12 papers. Contributions are welcome!

---

## 📝 Citation

If you find this repository useful, please consider citing our works on missing modalities in multimodal recommendation:

```bibtex
@article{DBLP:journals/tkde/MalitestaRPNM26,
  author       = {Daniele Malitesta and
                  Emanuele Rossi and
                  Claudio Pomo and
                  Tommaso Di Noia and
                  Fragkiskos D. Malliaros},
  title        = {Training-Free Graph-Based Imputation of Missing Modalities in Multimodal
                  Recommendation},
  journal      = {{IEEE} Trans. Knowl. Data Eng.},
  volume       = {38},
  number       = {5},
  pages        = {3250--3263},
  year         = {2026}
}

@inproceedings{DBLP:conf/cikm/MalitestaRPNM24,
  author       = {Daniele Malitesta and
                  Emanuele Rossi and
                  Claudio Pomo and
                  Tommaso Di Noia and
                  Fragkiskos D. Malliaros},
  title        = {Do We Really Need to Drop Items with Missing Modalities in Multimodal
                  Recommendation?},
  booktitle    = {{CIKM}},
  pages        = {3943--3948},
  publisher    = {{ACM}},
  year         = {2024}
}
```

---

## 🗂️ Contents

- [📖 Overview](#-overview)
- [🎉 News](#-news)
- [📝 Citation](#-citation)
- [📚 Papers](#-papers)
  - [🧠 In-Training Approaches](#-in-training-approaches)
  - [🧩 Pre-Processing (Model-Agnostic) Imputation](#-pre-processing-model-agnostic-imputation)
- [🤝 Contributing](#-contributing)
- [📬 Contact](#-contact)
- [📄 License](#-license)

---

## 📚 Papers

### 🧠 In-Training Approaches

Methods that handle missing modalities inside the training of a specific recommender model.

| # | Model | Paper | Venue | Year | Code |
|:-:|-------|-------|:-----:|:----:|:----:|
| 1 | **LRMM** | [LRMM: Learning to Recommend with Missing Modalities](https://aclanthology.org/D18-1373/) | EMNLP | 2018 | |
| 2 | **MVGAE** | [Multi-Modal Variational Graph Auto-Encoder for Recommendation Systems](https://doi.org/10.1109/TMM.2021.3111487) | IEEE TMM | 2022 | |
| 3 | **CI2MG** | [Contrastive Intra- and Inter-Modality Generation for Enhancing Incomplete Multimedia Recommendation](https://doi.org/10.1145/3581783.3612362) | ACM MM | 2023 | |
| 4 | **SiBraR** | [A Multimodal Single-Branch Embedding Network for Recommendation in Cold-Start and Missing Modality Scenarios](https://doi.org/10.1145/3640457.3688138) | RecSys | 2024 | [GitHub](https://github.com/hcai-mms/SiBraR---Single-Branch-Recommender) |
| 5 | **MILK** | [Multimodality Invariant Learning for Multimedia-Based New Item Recommendation](https://dl.acm.org/doi/10.1145/3626772.3658596) | SIGIR | 2024 | [GitHub](https://github.com/HaoyueBai98/MILK) |
| 6 | **MMGACL** | [Graph Attention Contrastive Learning with Missing Modality for Multimodal Recommendation](https://www.sciencedirect.com/science/article/pii/S0950705125000826) | KBS | 2025 | |
| 7 | **DGMRec** | [Disentangling and Generating Modalities for Recommendation in Missing Modality Scenarios](https://doi.org/10.1145/3726302.3729953) | SIGIR | 2025 | [GitHub](https://github.com/ptkjw1997/DGMRec) |
| 8 | **Single-Branch Networks** | [Single-Branch Network Architectures to Close the Modality Gap in Multimodal Recommendation](https://dl.acm.org/doi/10.1145/3769430) | ACM TORS | 2026 | [GitHub](https://github.com/hcai-mms/single-branch-networks) |
| 9 | **EFMRec** | [When Modalities Go Missing: Early Fusion for Multimodal Recommendation](https://doi.org/10.1145/3773966.3779385) | WSDM | 2026 | |
| 10 | **DGMRec** | [Towards Robust Real-World Multi-Modal Recommendation: Disentangling and Generating Missing Modalities](https://doi.org/10.1145/3872963) | ACM TORS | 2026 | [GitHub](https://github.com/ptkjw1997/DGMRec) |

### 🧩 Pre-Processing (Model-Agnostic) Imputation

Methods that impute missing features before training, so any multimodal recommender can use the completed features.

| # | Model | Paper | Venue | Year | Code |
|:-:|-------|-------|:-----:|:----:|:----:|
| 1 | **Graph-aware imputation** | [Do We Really Need to Drop Items with Missing Modalities in Multimodal Recommendation?](https://dl.acm.org/doi/10.1145/3627673.3679898) | CIKM | 2024 | [GitHub](https://github.com/sisinflab/Graph-Missing-Modalities) |
| 2 | **Training-free graph imputation** | [Training-Free Graph-Based Imputation of Missing Modalities in Multimodal Recommendation](https://ieeexplore.ieee.org/document/11420250) | IEEE TKDE | 2026 | [GitHub](https://github.com/danielemalitesta/Graph-Missing-Modalities-TKDE) |

*Papers are sorted by publication year. The tables are continuously updated with the latest research.*

---

## 🤝 Contributing

Know a paper that belongs here? Pull requests are welcome!

1. Fork this repository.
2. Add your entry to the right table, keeping it **sorted by year** (oldest first) and renumbering the `#` column.
3. Follow the existing format: `| # | **Model** | [Paper Title](link-to-paper) | Venue | Year | [GitHub](link-to-code) |`.
4. Add a line to the [🎉 News](#-news) section, e.g. `- [YYYY.MM]🎯[Update]: We have added MODEL (VENUE YEAR).`
5. Open a pull request with a short description of the work.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guidelines.

## 📬 Contact

Interested in collaborating on missing modalities in recommendation? Feel free to reach out to me by [email](mailto:d.malitesta@gmail.com).

- **Issues**: open an [issue](https://github.com/danielemalitesta/awesome-missing-modalities-recommendation/issues) to suggest papers or report broken links.

## 📄 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work. See [LICENSE](LICENSE).
