# SURaM: Simultaneous Urban and Radio Mapping with Commodity Smartphones

<p align="center">
  <img src="assets/figs/suram_cover.png" width="100%" alt="SURaM: Simultaneous Urban and Radio Mapping with Commodity Smartphones">
</p>

<p align="center">
  <a href="#paper-and-citation"><img src="https://img.shields.io/badge/Paper-Submitted-0085CA?style=flat-square" alt="Paper submitted"></a>
  <a href="#release-plan"><img src="https://img.shields.io/badge/Code-Release%20planned-orange?style=flat-square" alt="Code release planned"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License"></a>
</p>

<p align="center">
  <strong>Haifeng Jia · Daqian Ding · Tianxin Wang · Jianing Huang · Xingyuan Ding ·<br>
  Jishan Ge · Yibo Pi · Cailian Chen · Mahesh Marina</strong>
</p>

<p align="center">
  Shanghai Jiao Tong University · The University of Hong Kong · University of Edinburgh
</p>

<p align="center">
  Official repository · <strong>Code release in preparation</strong>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#release-plan">Release Plan</a> ·
  <a href="#paper-and-citation">Paper &amp; Citation</a> ·
  <a href="#contact">Contact</a> ·
  <a href="#license">License</a>
</p>

## Overview

**SURaM** is a neural framework for simultaneous **3D urban mapping** and **cellular radio mapping** using GNSS and 5G signal-strength measurements from commodity smartphones. It reconstructs buildings and tree canopies while predicting radio coverage under both observed and unseen base station configurations.

The framework combines:

- **Hybrid environment modeling:** surface manifolds and volumetric density represent solid structures and penetrable regions such as foliage, alongside editable base stations.
- **Scalable differentiable rendering:** dynamic tiling supports reconstruction across large outdoor areas.
- **Joint GNSS and cellular inverse rendering:** shared geometry and frequency-aware material modeling combine complementary observations from both modalities.

The resulting urban and radio maps support downstream applications such as ray tracing and cellular network planning.

## Release Plan

This repository currently hosts the project overview and release plan. Source code, datasets, and pretrained checkpoints are not yet available. Planned release components are tracked below.

- [x] Publish the project README, cover, and MIT License.
- [ ] Release the core SURaM model, differentiable renderer, and joint GNSS/5G training pipeline.
- [ ] Document installation, dependencies, hardware requirements, and a minimal quick start.
- [ ] Document measurement formats, coordinate conventions, preprocessing, and scene preparation.
- [ ] Provide sample scenes and dataset access instructions.
- [ ] Release experiment configurations and pretrained checkpoints.
- [ ] Provide evaluation scripts for urban reconstruction, radio prediction, and relighting under unseen base station configurations.
- [ ] Add urban-map export, radio-map visualization, and cellular network planning examples.
- [ ] Add the public paper link and BibTeX citation.

Watch this repository for release updates.

## Paper and Citation

**SURaM: Simultaneous Urban and Radio Mapping with Commodity Smartphones**

The manuscript has been submitted to *IEEE Transactions on Mobile Computing*. A public paper link and BibTeX citation will be added when available.

## Contact

For questions about SURaM, please contact [Haifeng Jia](mailto:ethanjia@sjtu.edu.cn) or [Yibo Pi](mailto:yibo.pi@sjtu.edu.cn) (corresponding author).

## License

This repository is licensed under the [MIT License](LICENSE).
