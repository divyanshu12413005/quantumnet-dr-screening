# IBM watsonx.ai re-run (7 December 2026)

Independent re-run of the same experiments on a different platform — IBM watsonx.ai
(CPU-only runtime, torch 2.6.0, PennyLane 0.45.1) instead of Kaggle GPU — to check
that the results reproduce.

## What is in this folder

| File | What it does |
|---|---|
| quantumnet-ibm-watsonx-v7.ipynb | Hybrid (4 qubits, 6 layers) vs matched classical control, 6 seeds, plus the 3x3 ablation (qubits x layers) |
| quantumnet-baselines-ibm-v2-resnet50.ipynb | End-to-end ResNet-50 baseline, seed 5 |
| quantumnet-baselines-ibm-v2-mobilenetv2.ipynb | End-to-end MobileNetV2 baseline, seed 5 |
| quantumnet-baselines-ibm-v3.ipynb | SimpleCNN baseline (from scratch), seed 5 |

## Result — the Kaggle numbers reproduce

| | Kaggle (main result) | IBM re-run |
|---|---|---|
| Hybrid, 6 seeds | 94.97% ± 0.39 | 94.94% ± 0.35 |
| Matched classical control, 6 seeds | 95.24% ± 0.34 | 95.24% ± 0.34 |
| Wilcoxon (hybrid vs control) | p = 0.47 | p = 0.34 |

Only one seed moved: hybrid seed 0, 95.45% -> 95.27% (exactly 1 of 550 test images).
The control was identical on all six seeds. Conclusion unchanged: no quantum advantage.

Ablation: only 2 of 9 cells moved (2x3: 93.88 -> 93.70; 4x6: 94.91 -> 94.85).

Baselines on IBM (seed 5 only): ResNet-50 93.82%, MobileNetV2 94.55%, SimpleCNN 87.64%
— close to the single-seed values in the paper, but only one seed each, so they do not
replace the paper's Table 1.

## Note on running these

The notebooks download APTOS 2019 inside IBM using a Kaggle API login typed into one
cell (YOUR_USERNAME / YOUR_KEY placeholders — no real credentials are stored in
these files). The runs were CPU-only, so a single ResNet-50 run took ~98 minutes.
