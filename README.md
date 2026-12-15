#  ESMFold2 Adaptation for Protein Complex Prediction through Inter-Chain Pair Representation Refinement

## Overview

This repository contains the implementation and experimental resources for the research study:

**"ESMFold2 Adaptation for Protein Complex Prediction through Inter-Chain Pair Representation Refinement."**

The study investigates the feasibility of refining inter-chain pair representations within a pretrained ESMFold2.1 model using a lightweight, parameter-efficient adaptation module called **PairBiasAdapter**.

The proposed approach introduces trainable, chain-aware residual corrections to the model's pair representation while keeping the pretrained ESMFold2.1 backbone frozen. The adapter is trained using experimentally derived inter-chain contact and distance supervision, without directly optimizing the diffusion-based structure-generation loss.

The adapted pair representation is subsequently passed through the original ESMFold2.1 structure-generation pathway.

The primary objective is to investigate whether auxiliary-supervised refinement of inter-chain representations can influence protein complex structure predictions without modifying the pretrained backbone.

## Key Features

- **Frozen ESMFold2.1 backbone:** All pretrained backbone parameters remain unchanged during adapter training.
- **Lightweight PairBiasAdapter:** A residual bottleneck module designed to refine inter-chain pair representations.
- **Chain-aware adaptation:** Updates are restricted to inter-chain residue pairs.
- **Symmetric pair refinement:** Pairwise updates preserve symmetry across residue-pair positions.
- **Auxiliary supervision:** Training uses contact classification, soft-contact prediction, and inter-chain distance regression.
- **Parameter efficiency:** Only 17,698 parameters are trainable, including the adapter and auxiliary prediction heads.
- **Identity-adapter control:** An identity control is included to distinguish the effects of adapter insertion from those of adapter training.
- **Matched-seed evaluation:** Baseline, trained-adapter, and identity-control configurations are evaluated using five shared random seeds.
- **Cluster-level statistical analysis:** Paired comparisons use sequence-cluster groups as independent statistical units.

## Model Architecture

### ESMFold2.1 Backbone

The framework uses the pretrained ESMFold2.1 model obtained from the Biohub Hugging Face repository:

https://huggingface.co/biohub/ESMFold2.1

The backbone contains **236,217,629 parameters** and remains frozen throughout training.

The PairBiasAdapter is integrated into the pair-representation pathway at the `parcae_coda` stage.

The pair representation has 256 channels in the implemented configuration.

### PairBiasAdapter

The adapter applies a residual bottleneck transformation to the pair representation:

1. Layer normalization.
2. Linear projection from 256 to 32 dimensions.
3. GELU activation.
4. Linear projection from 32 back to 256 dimensions.
5. Symmetrization across residue-pair axes.
6. Restriction of updates to inter-chain residue pairs.

The final projection is zero-initialized, ensuring that the adapter initially preserves the original pair representation.

The parameter counts are:

| Component | Trainable parameters |
|---|---:|
| PairBiasAdapter core | 17,184 |
| Auxiliary prediction heads | 514 |
| **Total** | **17,698** |

The auxiliary prediction heads are used during training and are excluded from inference.

## Training Objectives

The PairBiasAdapter is trained using three auxiliary objectives derived from experimentally resolved protein complex structures.

### 1. Binary Contact Classification

Predicts whether an inter-chain residue pair forms a contact.

- Positive contacts: Cα–Cα distance ≤ 8 Å.
- Negative contacts: Cα–Cα distance ≥ 12 Å.
- Intermediate-distance pairs are excluded from binary contact labels.

Binary contact classification uses a binary cross-entropy objective.

### 2. Soft-Contact Prediction

Predicts continuous soft-contact targets derived from native inter-chain Cα distances using a sigmoid transformation.

The soft-contact objective uses Smooth L1 loss.

### 3. Inter-Chain Distance Regression

Predicts non-negative inter-chain Cα–Cα distances.

Distances are normalized by 20 Å, and the objective uses Smooth L1 loss.

**Important:** These objectives supervise the adapter's auxiliary prediction heads rather than the final diffusion-generated coordinates. The training procedure does not directly optimize the diffusion-based structure-generation loss.

## Dataset Preparation

Protein complex structures were obtained from the Research Collaboratory for Structural Bioinformatics Protein Data Bank (RCSB PDB).

The preprocessing pipeline includes:

- Selection of complexes containing at least two protein chains.
- Extraction and validation of protein-chain sequences and structural coordinates.
- Sequence-to-structure chain correspondence using global pairwise alignment.
- Identification of interface regions using native inter-chain Cα distances.
- Interface-centered cropping.
- Restriction to complexes containing no more than 200 polymer residues.
- Generation of binary contact, soft-contact, and distance supervision targets.
- Sequence clustering using MMseqs2 to reduce sequence-level data leakage.

### Dataset Splits

The final datasets used in the reported experiments are:

| Dataset | Number of complexes |
|---|---:|
| Training | 870 |
| Validation | 146 |
| External test | 66 |
| **Total** | **1,082** |

The external-test candidates were screened against the development data using sequence clustering at 30% sequence identity and 80% sequence coverage. Complexes sharing sequence clusters with the development pool were excluded from the external-test set.

The external-test set contains 66 complexes after this screening procedure.

The training, validation, and external-test identifiers are provided in the repository to support reproducibility.

## Experimental Configurations

Three configurations are compared:

1. **Baseline ESMFold2.1:** The original pretrained model without a trained adapter.
2. **Trained PairBiasAdapter:** The frozen ESMFold2.1 backbone with the trained adapter.
3. **Identity-Adapter Control:** A control configuration that preserves the original pair representation.

All configurations use the same five random seeds:

```text
42
2026
2027
2028
2029
```

For each complex and configuration, the experimental setup uses:

- Five matched random seeds.
- One diffusion sample per seed.
- Three recycling iterations.
- 50 diffusion-sampling steps.

Protein chains are supplied separately, without artificial sequence linkers or experimental interaction restraints.

## Training and Evaluation

The adapter is trained for up to three epochs using AdamW optimization.

The pretrained ESMFold2.1 backbone remains frozen, and each complex is processed individually.

Validation is performed without gradient updates, and model selection is based on validation loss.

### Confidence Metrics

The following model-derived confidence measures are evaluated:

- pLDDT
- pTM
- ipTM

### Structural Evaluation Metrics

Predicted structures are evaluated against experimental reference structures using:

- **DockQ:** Overall protein–protein docking quality.
- **FNAT:** Fraction of native contacts.
- **iRMSD:** Interface root-mean-square deviation.
- **LRMSD:** Ligand root-mean-square deviation.

DockQ quality categories are defined as follows:

| Category | DockQ |
|---|---|
| Incorrect | DockQ < 0.23 |
| Acceptable | 0.23 ≤ DockQ < 0.49 |
| Medium | 0.49 ≤ DockQ < 0.80 |
| High | DockQ ≥ 0.80 |

### Direct Structural Comparison

Baseline and trained-adapter predictions are additionally compared using:

- Global Cα RMSD.
- Interface Cα RMSD.
- Inter-chain contact Jaccard similarity.

These measurements characterize structural differences between predictions and are not interpreted independently as evidence of improved agreement with experimental structures.

### Statistical Analysis

The primary statistical comparison uses paired DockQ differences between the trained adapter and baseline.

The analysis includes:

- Averaging predictions across the five matched seeds for each complex.
- Aggregation at the sequence-cluster level.
- 10,000 cluster-level bootstrap resamples.
- 95% bootstrap confidence intervals.
- Two-sided Wilcoxon signed-rank testing.
- DockQ quality-tier transition analysis.

Sequence-cluster groups, rather than individual repeated predictions, are treated as the independent statistical units.

## Main Findings

The experiments demonstrate that the PairBiasAdapter can be integrated and trained within the frozen ESMFold2.1 framework using auxiliary inter-chain supervision.

On the external-test set, the cluster-level mean paired DockQ difference between the trained adapter and baseline was:

```text
Mean paired ΔDockQ: +0.00129
95% Bootstrap CI:  -0.00074 to 0.00346
Wilcoxon p-value:   0.0580
```

The confidence interval includes zero, and the observed difference was not statistically significant at the 0.05 level.

The identity-control comparison also showed a numerical difference from the baseline comparable in magnitude to the trained adapter's descriptive difference.

Therefore, the results should be interpreted as a **feasibility study with a null result regarding statistically reliable improvement in structural prediction accuracy**. They do not establish that adapter training improves protein complex prediction performance.

## Repository Structure

The following structure is intended for organizing the released research materials:

```text
ESMFold2-PairBiasAdapter/
│
├── README.md
│
├── code/
│   ├── data_preprocessing/
│   ├── model/
│   ├── training/
│   ├── inference/
│   └── evaluation/
│
├── checkpoints/
│   └── pairbias_adapter/
│
├── data/
│   └── splits/
│       ├── train_ids.txt
│       ├── validation_ids.txt
│       └── test_ids.txt
│
├── results/
│   ├── training/
│   ├── validation/
│   └── external_test/
│
├── configs/
│
├── requirements.txt
│
└── LICENSE
```

The directory names above describe the recommended organization. They should be adjusted to match the actual files uploaded to this repository.

## Installation

Clone the repository:

```bash
git clone [GITHUB_REPOSITORY_URL]
cd ESMFold2-PairBiasAdapter
```

Create and activate a Python environment:

```bash
python -m venv .venv
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

The exact dependency versions and hardware requirements should be specified in `requirements.txt` and the accompanying environment documentation.

The pretrained ESMFold2.1 checkpoint must be obtained from its official repository, subject to its access and license conditions:

https://huggingface.co/biohub/ESMFold2.1

## Reproducibility

To reproduce the reported experiments, the following resources are required:

1. The released training, validation, and external-test identifier lists.
2. The preprocessing and chain-mapping implementation.
3. The PairBiasAdapter model implementation.
4. The trained PairBiasAdapter checkpoint.
5. The ESMFold2.1 pretrained checkpoint and its specified revision.
6. The training and inference configurations.
7. The evaluation scripts used to calculate confidence and structural metrics.

The ESMFold2.1 checkpoint revision specified in the study is:

```text
8f063b19d1884c0d6ab5906426b0a4134892bafb
```

The random seeds used in the matched-seed evaluation are:

```text
[42, 2026, 2027, 2028, 2029]
```

For reproducibility, the released scripts and configurations should preserve the preprocessing criteria, model settings, dataset partitions, and evaluation procedures described in the paper.

## Code and Data Availability

The source code, trained PairBiasAdapter checkpoint, and dataset split identifiers are intended to be made available through this repository.

The repository will contain:

- Model adaptation and training code.
- Inference and evaluation scripts.
- The trained PairBiasAdapter checkpoint.
- Training, validation, and external-test identifier lists.
- Configuration files and instructions for reproducing the experiments.

Experimental PDB structures are identified through their corresponding accession identifiers. Users should obtain the original structural files from the RCSB PDB and comply with the applicable data-use conditions.

**Repository URL:** [INSERT PUBLIC GITHUB REPOSITORY URL]

## Limitations

This study has several limitations:

- Evaluation was restricted to protein complexes containing no more than 200 residues.
- Only one pretrained backbone was investigated.
- Training relied on auxiliary contact and distance objectives rather than direct optimization of the diffusion-based structural loss.
- Training was limited to three epochs.
- One diffusion sample was generated per seed and configuration, so within-complex diffusion-sampling variability was not independently quantified.
- Component-wise architectural ablations and comparisons with alternative adaptation strategies were not performed.
- The observed DockQ differences were small and not statistically significant.

Consequently, the results establish the feasibility of the proposed adaptation procedure but do not demonstrate a statistically reliable improvement in protein complex structure prediction.

## Citation

If you use this repository in your research, please cite the associated research paper:

```text
[INSERT FINAL PUBLICATION CITATION]
```

## Acknowledgements

This research uses the pretrained ESMFold2.1 model provided by Biohub and experimentally determined protein structures available through the Research Collaboratory for Structural Bioinformatics Protein Data Bank (RCSB PDB).

Please refer to the original model and data resources when using their respective materials.

## License

[INSERT THE LICENSE SELECTED FOR THIS REPOSITORY]

The license of this repository does not supersede the licenses or terms of use associated with the pretrained ESMFold2.1 model, external datasets, or third-party resources.
