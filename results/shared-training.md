# Shared Training Data — Author-Aligned Peer Comparison (169/169 Cells)

Within each property, all models share the identical public training pool, validation split, static benchmark inputs, and strict temporal & material isolation test cohort (**463 evaluation states across 143 distinct materials and 43 sources**). All 11 specialized peer models (42 model–property combinations, 3 independent repeats each) have been aligned to author-recommended architectures, optimizers, and hyperparameter schedules.

Values report **mean ± SD RMSE** in native units across 3 independent repeats. **Bold** marks the lowest mean RMSE overall in each column; **★** marks the lowest mean RMSE among specialized peer and traditional ML baselines. `n` denotes evaluation states and `m` denotes distinct materials.

> Visual summary: [Best-Score Matrix (EN)](../figures/fig1_strict_ood_comparison_matrix.png) · [Vector PDF (EN)](../figures/fig1_strict_ood_comparison_matrix.pdf) · [中文矩阵图 (ZH)](../figures/fig1_strict_ood_comparison_matrix_zh.png)

## Polymers

| Model | Glass transition (K)<br>n=59, m=58 | Melting temperature (K)<br>n=6, m=4 | Experimental density (g/cm³)<br>n=15, m=15 | Experimental refractive index<br>n=13, m=13 |
| --- | ---: | ---: | ---: | ---: |
| Training-set mean | 90.92 | 108.1 | 0.6793 | 0.2285 |
| Random forest | 46.09 ± 0.4669 | **23.23 ± 0.8659** ★ | 0.6187 ± 0.0004206 | 0.1797 ± 0.00102 |
| XGBoost | 50.46 ± 0 | 41.85 ± 0 | 0.5816 ± 0 | 0.1571 ± 0 |
| polyBERT | 38.49 ± 2.801 ★ | 70.86 ± 9.668 | 0.4983 ± 0.01601 | 0.1518 ± 0.01286 |
| TransPolymer | 41.61 ± 3.562 | 77.20 ± 16.97 | 0.5308 ± 0.02481 | 0.1685 ± 0.005338 |
| MMPolymer | 39.49 ± 3.684 | 69.76 ± 6.676 | 0.5484 ± 0.02807 | 0.1171 ± 0.008545 |
| PerioGT | 38.62 ± 2.933 | 46.21 ± 5.009 | 0.421 ± 0.03897 ★ | 0.1344 ± 0.01463 |
| MolCLR | 47.91 ± 2.196 | 48.78 ± 5.452 | 0.5767 ± 0.005971 | 0.1147 ± 0.008663 ★ |
| Uni-Mol | 50.10 ± 2.993 | 48.98 ± 10.61 | 0.5415 ± 0.0152 | 0.1196 ± 0.006705 |
| Sol (no-example direct) | 31.37 ± 1.304 | 73.94 ± 3.958 | 0.162 ± 0.008366 | 0.03585 ± 0.00218 |
| Sol (full-context ICL) | **29.13 ± 2.260** | 62.86 ± 6.417 | 0.1532 ± 0.01312 | **0.0333 ± 0.0007646** |
| Sol (retrieval ICL) | 29.46 ± 1.404 | 57.63 ± 4.421 | 0.1435 ± 0.006689 | 0.03824 ± 0.00166 |
| GPT-6-Luna (full-context ICL) | 36.93 ± 0.4999 | 68.17 ± 10.65 | 0.298 ± 0.06017 | 0.05215 ± 0.005342 |
| DeepSeek V4 Pro (full-context ICL) | 48.08 ± 4.823 | 62.40 ± 27.40 | 0.177 ± 0.03027 | 0.07316 ± 0.005013 |
| GPT-5.2 (full-context ICL) | 48.52 ± 5.444 | 67.89 ± 11.45 | **0.1358 ± 0.02091** | 0.08012 ± 0.009918 |
| GPT-4.1 (full-context ICL) | 53.84 ± 3.086 | 51.15 ± 14.86 | 0.1635 ± 0.007746 | 0.1116 ± 0.01643 |

## Inorganic crystals

| Model | PBE band gap (eV)<br>n=9, m=9 | Bulk modulus (GPa)<br>n=7, m=7 | Shear modulus (GPa)<br>n=7, m=7 |
| --- | ---: | ---: | ---: |
| Training-set mean | 1.634 | 48.55 | 24.58 |
| Random forest | 1.735 ± 0.04787 | 51.60 ± 0.9877 | 19.29 ± 1.153 |
| XGBoost | 1.256 ± 0 ★ | 66.93 ± 0 | 20.96 ± 0 |
| CGCNN | 1.667 ± 0.2234 | 52.45 ± 21.78 | 15.36 ± 0.9497 |
| MEGNet | 1.468 ± 0.04765 | 20.52 ± 2.706 | 17.44 ± 0.9677 |
| ALIGNN | 1.426 ± 0.1788 | **13.52 ± 3.673** ★ | 17.06 ± 3.462 |
| Matformer | 1.308 ± 0.1638 | 38.13 ± 7.906 | **13.81 ± 3.610** ★ |
| DenseGNN / LOPE24 | 4.587 ± 0.5717 | 85.70 ± 22.06 | 40.58 ± 17.29 |
| Sol (no-example direct) | **0.02502 ± 0.01333** | 128.4 ± 17.97 | 78.71 ± 5.730 |
| Sol (full-context ICL) | 0.05304 ± 0.03051 | 331.5 ± 69.66 | 78.62 ± 6.120 |
| Sol (retrieval ICL) | 0.04021 ± 0.03883 | 149.3 ± 25.02 | 74.59 ± 11.01 |
| GPT-6-Luna (full-context ICL) | 1.035 ± 0.8187 | 14.04 ± 2.851 | 18.73 ± 2.317 |
| DeepSeek V4 Pro (full-context ICL) | 1.074 ± 0.1234 | 24.27 ± 4.578 | 14.95 ± 0.55 |
| GPT-5.2 (full-context ICL) | 2.086 ± 0.3296 | 27.16 ± 3.670 | 18.30 ± 1.794 |
| GPT-4.1 (full-context ICL) | 1.558 ± 0.1527 | 17.59 ± 3.729 | 15.16 ± 4.017 |

## Alloys

| Model | Yield strength (MPa)<br>n=137, m=39 | Ultimate tensile strength (MPa)<br>n=140, m=40 | Elongation (%)<br>n=29, m=21 | Vickers hardness (HV)<br>n=41, m=24 |
| --- | ---: | ---: | ---: | ---: |
| Training-set mean | 554.8 | 661.0 | 18.46 | 242.2 |
| Random forest | 587.5 ± 6.655 | 659.8 ± 8.360 | 24.94 ± 0.673 | 217.7 ± 1.367 |
| XGBoost | 611.3 ± 0 | 739.6 ± 0 | 24.84 ± 4.351e-15 | 240.3 ± 0 |
| CrabNet | 608.4 ± 35.39 | 606.3 ± 29.01 | 22.37 ± 2.472 ★ | 263.9 ± 12.10 |
| Roost | 533.6 ± 23.47 ★ | 543.4 ± 7.695 ★ | 30.68 ± 0.9594 | 201.9 ± 11.97 ★ |
| MODNet | 1087 ± 32.29 | 992.0 ± 170.8 | 37.27 ± 3.385 | 258.8 ± 58.27 |
| ICL-FM | 582.7 ± 7.360 | 630.8 ± 2.444 | 24.15 ± 0.7891 | 215.1 ± 1.712 |
| TabICL | 585.2 ± 12.75 | 631.2 ± 8.199 | 23.41 ± 0.3494 | 207.2 ± 1.466 |
| Sol (no-example direct) | 289.7 ± 8.214 | **373.1 ± 8.273** | 10.33 ± 0.4499 | 193.1 ± 6.267 |
| Sol (full-context ICL) | **288.7 ± 6.760** | 379.6 ± 4.628 | **9.393 ± 0.1572** | **173.5 ± 3.338** |
| Sol (retrieval ICL) | 306.9 ± 8.889 | 395.2 ± 6.155 | 9.639 ± 0.1004 | 189.9 ± 7.885 |
| GPT-6-Luna (full-context ICL) | 490.4 ± 12.88 | 594.7 ± 8.236 | 20.33 ± 2.033 | 232.8 ± 7.239 |
| DeepSeek V4 Pro (full-context ICL) | 334.2 ± 9.726 | 416.4 ± 10.44 | 20.96 ± 3.666 | 183.7 ± 6.900 |
| GPT-5.2 (full-context ICL) | 407.4 ± 19.22 | 434.8 ± 19.74 | 24.27 ± 2.493 | 186.1 ± 4.963 |
| GPT-4.1 (full-context ICL) | 514.0 ± 10.26 | 867.1 ± 41.50 | 21.76 ± 1.738 | 265.4 ± 15.77 |
