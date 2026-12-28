# Beyond Bullying: Emoji-Aware Multilingual Message-Level Classification

This repository contains the dataset and code for the paper:

> **Beyond Bullying: An Emoji-Aware Multilingual Message-Level Classification Framework for Cyberbullying, Friendly Teasing, and Neutral Content**
> Faheem Abbas, Ali Sufyan, Hussam Al Hammadi, Shiraz Afzal, Zeeshan Ahmad Arfeen, Zain Ul Abdeen, Aurangzaeb Khan
> *(manuscript under review)*

The study classifies single social-media messages in English and Roman Urdu–English (code-mixed) into three classes: **Cyberbullying**, **Friendly Teasing** and **Neutral**. Emojis are kept as features by converting them to text (demojization) instead of deleting them.

> ⚠ **Content warning:** the dataset contains offensive, abusive and harassing language.

---

## Repository contents

```
├── README.md
├── data/
│   └── cyberbullying_master_dataset.csv            # 50,000 labelled messages
└── notebooks/
    ├── cyberbullying_classification.ipynb          # full pipeline: preprocessing, 6 models, evaluation
    └── extra_experiments.ipynb                     # revision experiments (executed, with outputs)
```

| File | What it does |
|---|---|
| `cyberbullying_classification.ipynb` | Preprocessing with emoji demojization, the 70/15/15 stratified split (seed 42), TF-IDF and tokenisation, training and evaluation of Logistic Regression, DNN, CNN, BiLSTM with attention, a Custom Transformer encoder and mBERT, plus confusion matrices, ROC curves and 5-fold cross-validation for Logistic Regression. |
| `extra_experiments.ipynb` | Logistic Regression on the same fixed test split as the neural models, a five-seed repeat of the DNN, CNN, BiLSTM-Attn and Custom Transformer, and dataset composition statistics. Outputs are kept so that the reported numbers can be checked. |

---

## Dataset

`data/cyberbullying_master_dataset.csv`: 50,000 messages (49,999 remain after text cleaning).

| Column | Description |
|---|---|
| `id` | Row identifier |
| `comment` | Message text (original form, including emojis) |
| `label` | Numeric class: `0` = Neutral, `1` = Cyberbullying, `2` = Friendly Teasing |
| `category` | Class name: `neutral`, `bullying` (= Cyberbullying), `friendly_teasing` |
| `language` | `EN` or `Roman Urdu-English (Code-mixed)` |
| `has_emoji` | `True` if the message contains at least one emoji |
| `source` | Source dataset: `davidson`, `facebook` or `roman_urdu` |

### Class distribution

| Class | Items |
|---|---|
| Cyberbullying | 22,000 |
| Friendly Teasing | 14,000 |
| Neutral | 14,000 |
| **Total** | **50,000** |

### Composition by source

| Source (`source` value) | Language | Cyberbullying | Friendly Teasing | Neutral | Total |
|---|---|---|---|---|---|
| Davidson Hate Speech and Offensive Language dataset (`davidson`) | English (Twitter) | 4,427 | 2,304 | 642 | 7,373 |
| Roman Urdu Facebook Comments dataset (`facebook`) | Roman Urdu–English | 1,143 | 1,547 | 2,106 | 4,796 |
| Roman Urdu Labelled dataset and Roman Urdu Hate Speech YouTube Comments dataset (`roman_urdu`) | Roman Urdu–English | 16,430 | 10,149 | 11,252 | 37,831 |

The dataset has no exact duplicate comments. All items were re-annotated under the three-class taxonomy described in the paper. The labels of the original datasets were not used.

### Source datasets

The dataset is built from the following publicly available datasets. Please also cite the original datasets if you use these data.

- **Davidson Hate Speech and Offensive Language dataset:** Davidson T, Warmsley D, Macy M, Weber I (2017). *Automated hate speech detection and the problem of offensive language.* Proc. ICWSM 11(1):512–515. https://doi.org/10.1609/icwsm.v11i1.14955. Data: https://github.com/t-davidson/hate-speech-and-offensive-language
- **Roman Urdu Facebook Comments dataset**
- **Roman Urdu Labelled dataset**
- **Roman Urdu Hate Speech YouTube Comments dataset**

Full references are given in the paper.

---

## How to run

1. Open a notebook in [Google Colab](https://colab.research.google.com/): **File → Upload notebook**.
2. Select **Runtime → Change runtime type → T4 GPU**.
3. Select **Runtime → Run all**. When asked, upload `data/cyberbullying_master_dataset.csv`.

### Environment used in the paper

- Google Colab, NVIDIA T4 GPU (16 GB)
- Python 3, PyTorch, HuggingFace Transformers ≥ 4.44.0, huggingface_hub ≥ 0.24.0, tokenizers ≥ 0.19.0, scikit-learn, emoji
- Random seed 42 for NumPy, PyTorch and the data splits
- Split: 34,999 training / 7,500 validation / 7,500 test (stratified)

Exact scores can differ slightly between runs and hardware. A repeat of the seed-42 pipeline reproduced the reported weighted F1-scores to within 0.14 points.

---

## Results (held-out test set, 7,500 messages)

| Model | Weighted F1 (seed 42) | Weighted F1, 5 seeds (mean ± SD) | Macro-AUC (seed 42) |
|---|---|---|---|
| Logistic Regression (TF-IDF) | 95.82% | – | – |
| DNN | 93.84% | 93.70 ± 0.20 | 0.9789 |
| CNN | 95.51% | 95.73 ± 0.21 | 0.9959 |
| BiLSTM-Attn | 95.94% | 95.88 ± 0.21 | 0.9940 |
| Custom Transformer | 96.30% | 96.14 ± 0.10 | 0.9934 |
| mBERT (bert-base-multilingual-cased) | 96.60% | not repeated | 0.9977 |

The differences between the strongest models are small and should not be read as an established ranking. See Section 3.8 of the paper.

---

## Known limitations

74.7% of the messages end in a block of emojis, and this block alone predicts the class label with 99.96% accuracy among those messages. Models trained on the data as released can rely on this shortcut, so the reported scores may overestimate performance on real-world messages. We recommend also reporting results with the trailing emoji blocks removed.

---

## Ethics and intended use

The data were taken from datasets already released publicly by their original authors. No new data were collected from social-media platforms, and no users were contacted. User mentions and URLs are removed during preprocessing, and the dataset contains no user profile information.

Use the data **for research only**. Do not try to identify the authors of the messages, and do not use the dataset to target or harass individuals or groups.

## Licence

- **Dataset annotations:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The original texts remain subject to the licences and terms of their source datasets.
- **Code:** MIT License.

## Citation

If you use this dataset or code, please cite the paper:

```
Abbas F, Sufyan A, Al Hammadi H, Afzal S, Arfeen ZA, Ul Abdeen Z, Khan A.
Beyond Bullying: An Emoji-Aware Multilingual Message-Level Classification Framework
for Cyberbullying, Friendly Teasing, and Neutral Content. Manuscript under review.
```
