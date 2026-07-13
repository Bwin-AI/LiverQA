# LiverQA-Demo

![Data Format](https://img.shields.io/badge/format-CSV-2f6f9f)
![Language](https://img.shields.io/badge/language-Chinese-b56576)
![Cases](https://img.shields.io/badge/cases-50-4f772d)

LiverQA-Demo is a compact collection of structured Chinese clinical records for liver disease research. Each case contains longitudinal narrative evidence, including the admission overview, chief complaint, medical history, physical examination, auxiliary examinations, and diagnosis labels. The dataset is intended for data inspection, pipeline testing, clinical text processing, multi-label classification, and reproducibility demonstrations.

## Repository Structure

```text
.
├── case_split.csv    # Structured clinical cases and diagnosis labels
└── README.md         # Dataset documentation
```

## Dataset Summary

| Item | Value |
|---|---:|
| Number of cases | 50 |
| Number of fields | 10 |
| Language | Chinese |
| File format | CSV (UTF-8) |
| Single-label cases | 26 |
| Multi-label cases | 24 |
| Disease categories | 7 |

The current release is a small demonstration set. It is suitable for understanding the data organization and testing code, but its size does not support independent clinical benchmarking or deployment.

## Data Schema

| Column | English description | Data type | Missing values |
|---|---|---|---:|
| `患者序号` | Case identifier | Integer | 0 |
| `入院情况` | Admission overview | Text | 0 |
| `主诉` | Chief complaint | Text | 0 |
| `现病史` | History of present illness | Text | 0 |
| `既往史` | Past medical history | Text | 0 |
| `个人史` | Personal and social history | Text | 0 |
| `家族史` | Family history | Text | 17 |
| `查体` | Physical examination | Text | 37 |
| `辅助检查` | Laboratory, imaging, and other auxiliary examinations | Text | 0 |
| `主诊断` | Liver disease diagnosis label or labels | Text | 0 |

Missing narrative fields are represented by empty cells. The case identifiers range from 1 to 50 and contain no duplicates.

## Label Distribution

| Diagnosis label | English name | Cases |
|---|---|---:|
| `脂肪肝` | Fatty liver disease | 17 |
| `肝囊肿` | Liver cyst | 15 |
| `药物性肝损伤` | Drug-induced liver injury | 11 |
| `自身免疫性肝炎` | Autoimmune hepatitis | 10 |
| `原发性肝癌` | Primary liver cancer | 8 |
| `酒精性肝病` | Alcohol-related liver disease | 8 |
| `肝血管瘤` | Hepatic hemangioma | 6 |

The frequencies in this table overlap because one case may contain multiple diagnoses. Multiple labels in `主诊断` are separated by a semicolon (`;`).

## Quick Start

Install pandas if it is not already available:

```bash
pip install pandas
```

Load the dataset:

```python
import pandas as pd

data = pd.read_csv("case_split.csv", encoding="utf-8")

print(data.shape)
print(data.columns.tolist())
print(data.head())
```

Parse the multi-label diagnoses:

```python
data["diagnosis_labels"] = (
    data["主诊断"]
    .fillna("")
    .str.split(r"\s*;\s*", regex=True)
)

print(data[["患者序号", "diagnosis_labels"]].head())
```

Combine the clinical evidence fields into a model input:

```python
evidence_columns = [
    "入院情况",
    "主诉",
    "现病史",
    "既往史",
    "个人史",
    "家族史",
    "查体",
    "辅助检查",
]

data["clinical_evidence"] = (
    data[evidence_columns]
    .fillna("")
    .agg(" ".join, axis=1)
    .str.strip()
)
```

## Potential Uses

- Clinical text preprocessing and structured evidence extraction
- Liver disease classification and multi-label prediction
- Prompt construction and evaluation for medical language models
- Evidence attribution and interpretable diagnostic reasoning
- Reproducibility checks for liver disease diagnosis pipelines

## Data Use and Privacy

The released records use masked patient identifiers. Users should conduct an independent privacy and ethical review before redistributing the data or combining it with external information. Attempts to identify individuals are prohibited. The dataset is provided for academic research and educational use and must not be used as a substitute for professional medical judgment, clinical diagnosis, or treatment decisions.

## Citation

If you use this dataset in academic work, please cite the associated paper or repository. Formal citation information will be added after publication.

## License

License information has not yet been specified. Please contact the repository owner before redistributing or using the dataset beyond research inspection and reproducibility testing.

## Contact

For questions, corrections, or access inquiries, please open an issue in this repository.
# LiverQA
