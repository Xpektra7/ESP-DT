# ESP-DT

ESP-DT is a physics-based digital twin and simulated dataset for research on electrical submersible pump predictive maintenance. The release includes MATLAB code, CSV trajectories, audit reports and figures.

## Dataset

- 140 trajectories: 20 healthy and 120 degrading trajectories across six fault scenarios.
- 99,566 samples; 36 columns per trajectory.
- Trajectory-level split: 98 training, 21 validation and 21 test trajectories.
- Sampling interval: 0.1 hours, with a possible shorter final interval.

These are **simulated data**, not field measurements. The 45–90-hour degradation horizons are accelerated synthetic lifetimes and do not represent actual pump lifetimes. Remaining useful life is undefined for healthy trajectories.

## Contents

The unpacked [release folder](release_20261228_105753/) contains:

- [Trajectory CSVs](release_20261228_105753/data/trajectories/) and [partition assignments](release_20261228_105753/data/split.csv).
- [Data dictionary](release_20261228_105753/data/data_dictionary.csv) (column names and types; descriptions and units are not yet populated).
- [MATLAB code](release_20261228_105753/code/01_DigitalTwin/) and [generator notes](release_20261228_105753/code/01_DigitalTwin/README_v13.md).
- [Audit reports](release_20261228_105753/audit/) and [figures](release_20261228_105753/figures/DigitalTwin/).
- [Supplementary dataset article](supplementary/ESP-DT-article.pdf).

The original ZIP remains available in the repository. Keep trajectory partitions separate when evaluating models; do not use target labels or failure-time metadata as sensor features.

## Example trajectories

![Simulated flow, head, current and remaining useful life](release_20261228_105753/figures/DigitalTwin/DT_Fig_Example_Trajectories.png)

*Examples from the simulation. Remaining useful life is undefined for healthy trajectories.*

## Access and citation

The archived dataset is available on [Zenodo, version 1.0.0](https://doi.org/10.5281/zenodo.25717005). The record lists Creative Commons Attribution 4.0 International; consult the distributed files for any additional terms applicable to code or third-party material.

Olaleru, G. I., Jubril, A. M., Ayodele, K. P., & Temitayo, E. D. (2026). *ESP-DT: A physics-based digital twin and audited run-to-failure dataset of an electrical submersible pump* (v1.0.0) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25717005
