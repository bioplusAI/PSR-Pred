# PSR-Pred

**Prediction and motif-level interpretation of phase-separating RNAs.**

PSR-Pred identifies RNAs associated with liquid–liquid phase separation (LLPS) and explains *why* a sequence is predicted the way it is. The repository holds two trained models, the datasets they were built on, and the notebooks that reproduce every motif analysis in the paper.

| | Model | Representation | Classifier |
|---|---|---|---|
| **Primary** | Word2Vec + Random Forest | 3-mer embeddings, 100-d | Random Forest, 5 negative subsets |
| **Secondary** | Fine-tuned Nucleotide Transformer | non-overlapping 6-mer tokens | `nucleotide-transformer-v2-50m-multi-species`, fine-tuned |

The secondary model is the one used for prediction and for all motif analyses.

---

## Contents

- [Installation](#installation)
- [Predicting your own sequences](#predicting-your-own-sequences)
- [Repository layout](#repository-layout)
- [Notebooks](#notebooks)
- [Datasets](#datasets)
- [Reproducibility notes](#reproducibility-notes)
- [Citation](#citation)

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/bioplusAI/PSR-Pred.git
cd PSR-Pred
```

### 2. Create the conda environment

```bash
conda env create -f Envirnoment/environment.yml
conda activate PSR
```

The environment is named `PSR` (not `PSR-Pred`).

### 3. Install the remaining packages

Five packages used by the notebooks are not yet in `environment.yml`:

```bash
conda install -c bioconda viennarna
pip install gensim joblib openpyxl captum
```

| Package | Needed by |
|---|---|
| `ViennaRNA` | all nine notebooks that fold RNA |
| `gensim` | `primary_model_training.ipynb` |
| `joblib` | `primary_model_training.ipynb` |
| `openpyxl` | both `motif_relocalization_distance_matched_*` notebooks |
| `captum` | `motif_identification.ipynb` |

### 4. Download the pre-trained Nucleotide Transformer

The notebooks load it straight from the Hugging Face hub, so no manual download is needed:

```
InstaDeepAI/nucleotide-transformer-v2-50m-multi-species
```

To work offline, download that repository and set `BASE_MODEL` to the local folder.

### 5. Download the fine-tuned weights

Download `pytorch_model.bin` from
<https://huggingface.co/bioplusAI/fine-tuned-nucleotide-transformer-for-phase-separating-rnas>
and place it at:

```
PSR-Pred/weights/pytorch_model.bin
```

Every motif notebook expects that exact path.

---

## Predicting your own sequences

1. Put your RNA sequences in FASTA format into `Input_sequences/input_sequences.txt`.
2. Open `Source_code/secondary_model_training.ipynb` and set the two paths near the top:

   ```python
   model_path      = r"<folder containing the Nucleotide Transformer>"
   checkpoint_path = r"<path to pytorch_model.bin>"
   ```

3. Launch Jupyter from the `Source_code/` folder and run all cells:

   ```bash
   cd Source_code
   jupyter notebook
   ```

Predictions are written to `Predictions/rna_predictions.csv`:

```csv
Sequence_ID,Prediction,Probability
1,Phase-separated RNA,0.9994
2,Phase-separated RNA,0.9975
```

> **Note** — despite its name, `secondary_model_training.ipynb` does not train anything. It is the prediction notebook for the fine-tuned model.

---

## Repository layout

```
PSR-Pred/
├── Dataset/               Training, test and secondary-analysis sequences
├── Envirnoment/           conda environment file
├── Input_sequences/       Your query sequences, FASTA
├── Predictions/           Output of the prediction notebook
├── Source_code/           All notebooks
├── models/                Released Random Forest models (primary)
├── weights/               Fine-tuned transformer weights (you create this)
└── Supplementary_Tables/  Created on first run by the motif notebooks
```

**Run every notebook from the `Source_code/` folder.** All paths inside them are relative to it (`../Dataset/`, `../weights/`, `../Supplementary_Tables/`).

---

## Notebooks

### Models

| Notebook | What it does | Outputs |
|---|---|---|
| `primary_model_training.ipynb` | Trains the Word2Vec + Random Forest primary models on the five negative subsets and checks each against the released model of the same seed | `models/retrained/` — `w2v_model.model`, `rf_model_seed_*.joblib`, `training_metrics.csv`, `reproducibility_check.csv` |
| `secondary_model_training.ipynb` | Predicts `Input_sequences/input_sequences.txt` with the fine-tuned transformer | `Predictions/rna_predictions.csv` |

### Motif identification

| Notebook | What it does | Outputs |
|---|---|---|
| `motif_identification.ipynb` | Scores 6-mers by integrated gradients over true-positive and true-negative test sequences, then tests enrichment with Fisher's exact test | Ranked motif tables |

This yields the two motif sets used throughout:

- **Phase motifs** (enriched in LLPS RNAs) — `CGAAAA`, `AATCAA`, `AATCGA`, `TCATCG`, `TCTTCG`
- **Non-phase motifs** (enriched in non-LLPS RNAs) — `CCAGGG`, `TGCAGG`, `CCCAGC`, `GTGCCC`, `GGGAAT`

### Motif replacement — does the motif matter?

Every copy of one motif set is overwritten by a motif from the other set, and the sequence is re-predicted.

| Notebook | Direction | Supplementary table |
|---|---|---|
| `motif_replacement_positive_to_negative.ipynb` | phase → non-phase, in LLPS RNAs | S6.1 – S6.5 |
| `motif_replacement_negative_to_positive.ipynb` | non-phase → phase, in non-LLPS RNAs | S7.1 – S7.5 |

### Motif relocation — does its structural context matter?

For sequences whose label flipped, each inserted copy is moved between stem and loop windows and the sequence is refolded.

| Notebook | Direction | Supplementary table |
|---|---|---|
| `motif_relocation_positive_to_negative.ipynb` | phase → non-phase, in LLPS RNAs | S8.1 – S8.5 |
| `motif_relocation_negative_to_positive.ipynb` | non-phase → phase, in non-LLPS RNAs | S8.6 – S8.10 |

### Controls — is the effect specific to these motifs?

Each enriched motif is replaced by 100 alternative 6-mers, one at a time.

| Notebook | Control | Supplementary table |
|---|---|---|
| `motif_replacement_random_phase_to_negative.ipynb` | phase motifs → 100 random non-LLPS 6-mers | S9.1 |
| `motif_replacement_negative_like_phase_motifs.ipynb` | phase motifs → 100 GC-rich non-phase-like 6-mers | S9.2 |
| `motif_replacement_random_nonphase_to_positive.ipynb` | non-phase motifs → 100 random LLPS 6-mers | S9.3 |

### Distance-matched relocalization

A stricter version of the relocation test. **TEST** moves a copy to the opposite structural class; **NULL** moves it the same distance within its own class. Both perturb and refold the sequence, so the class effect is **TEST − NULL**, with the refolding and "something moved" confounds removed.

| Notebook | Arm | Outputs |
|---|---|---|
| `motif_relocalization_distance_matched_positive.ipynb` | LLPS | `Relocalization_positive_arm_{moves,per_copy}.csv`, `.xlsx` |
| `motif_relocalization_distance_matched_negative.ipynb` | non-LLPS | `Relocalization_negative_arm_{moves,per_copy}.csv`, `.xlsx` |

Everything below the arm-configuration block is identical in the two notebooks.

---

## Datasets

### Primary model

| File | Records | Role |
|---|---|---|
| `primary_train_pos.fasta` | 388 | Positive training set |
| `primary_train_neg_seed_{50,150,250,350,450}.fasta` | 388 each | Five independently sampled negative training subsets |
| `primary_test_pos.fasta` | 103 | Independent positive test set |
| `primary_test_neg.fasta` | 103 | Independent negative test set |

### Secondary model and motif analyses

| File | Records | Role |
|---|---|---|
| `positive_secondary_dataset.txt` | 12,367 | LLPS-associated RNAs |
| `negative_secondary_dataset.txt` | 12,367 | Non-LLPS RNAs |

Headers in these two files carry **both** identifiers — the original accession and the record name used in this repository:

```
>RPS_149428(p1394)
>ENST00000436283(n1640)
```

Code that selects sequences by accession should match the part before the parenthesis:

```python
records = [r for r in SeqIO.parse(fasta, "fasta")
           if r.id.split("(")[0] in TARGET_IDS]
```

---

## Reproducibility notes

- **Seeds.** Every notebook fixes `random`, `numpy` and `torch` seeds to 42. The notebooks that sample target windows depend on the order of those draws, so changing the sequence order changes which windows are chosen.
- **Primary models.** The five released Random Forests in `models/` were confirmed to reproduce exactly — identical tree structure and identical predicted probabilities — under **scikit-learn 1.7.1**. `environment.yml` currently pins 1.4.2; if your retrained models differ, check the scikit-learn version first.
- **Word2Vec corpus order.** The embedding depends on the order in which sequences enter the corpus. `primary_model_training.ipynb` keeps that order fixed; do not reorder it.
- **GPU.** A GPU is strongly recommended for every transformer notebook. The control and relocation notebooks call RNAfold thousands of times and take hours on CPU.
- **Output folder.** `Supplementary_Tables/` is created automatically on first run.

---

## Citation

If you use PSR-Pred, please cite the accompanying paper.

> *Citation details to be added on publication.*

---

## Contact

Questions and issues: <https://github.com/bioplusAI/PSR-Pred/issues>
