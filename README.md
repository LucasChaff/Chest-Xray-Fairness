# Fairness in chest X-ray classification

Université Paris-Saclay · Individual metadata study and collaborative image classification project

How does reweighing change the gap in positive prediction rates between age groups? Two experiments explore this question using different inputs and samples. Their accuracy scores are not directly comparable.

## 1. Predicting findings from metadata

[Metadata notebook](01_metadata.ipynb) · Logistic regression, scikit-learn and AIF360

The original input contained 54,140 records before cleaning. The analysis checks inconsistent ages, explores label frequencies and compares logistic regression with and without training weights.

| Historical run | Balanced accuracy | Disparate impact | Statistical parity difference |
|---|---:|---:|---:|
| Baseline | 58.04% | 0.4274 | −0.3026 |
| Reweighted | 58.07% | 1.0146 | +0.0040 |

The gap in positive prediction rates shrank from 30.26 to 0.40 percentage points in absolute terms. Balanced accuracy barely changed. The split was by row, so repeat examinations of one patient may cross partitions.

## 2. Learning from images

[Image notebook](02_images.ipynb) · [Validation metrics](results/validation.csv) · ResNet-18, PyTorch Lightning and AIF360

The team compared three sampling strategies on 3,927 training and 1,622 validation images. Age weighting yielded the highest balanced accuracy. Joint age and gender weighting yielded the smallest absolute statistical parity gap.

| Historical validation run | Balanced accuracy | Disparate impact | Statistical parity difference |
|---|---:|---:|---:|
| Uniform | 67.15% | 0.8093 | −0.0829 |
| Age | 68.44% | 0.8796 | −0.0633 |
| Age × gender | 68.06% | 0.8809 | −0.0450 |

Disparate impact compares positive prediction rates by ratio, with parity at 1. Statistical parity difference compares them by subtraction, with parity at 0. Neither measure establishes clinical usefulness.

## Interpreting the results

The tables summarize original notebook outputs. The original image experiment estimated weights before splitting, so validation labels influenced the weights. This edition estimates weights on training rows only, clarifies age boundaries and uses the verified class index for the positive score. The revised pipeline has not been retrained. The exploratory post-processing section fits and evaluates on validation data. A separate patient-level test set is needed for an independent evaluation.

## Running locally

Use a Python virtual environment, run `python -m pip install -r requirements.txt` and launch `jupyter lab` from the repository root. Run the notebooks independently, top to bottom. Dependencies are unpinned. The course training helper uses POSIX paths, so Linux is recommended.

- For the metadata study, place the original course CSV at `data/individual.csv`.
- For image training, place `metadata.csv` under `data/images/`. Include Image Index, Patient Age, Patient Gender, View Position, label and train_valid. Match image filenames to Image Index. Under each of `data/images/train/` and `data/images/valid/`, provide class folders named `malade/` and `sain/`.
- Use authorized data only. Images, row-level metadata, predictions and model checkpoints are excluded. Clear notebook outputs before committing.

The supplied course helper is [train_classifieur.py](train_classifieur.py). Check redistribution permission before sharing the helper publicly. This project is for coursework only.
