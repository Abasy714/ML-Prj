# Dataset

NHANES 1988–2018 harmonized data from Kaggle: https://www.kaggle.com/datasets/nguyenvy/nhanes-19882018

The full download is about 6 GB (about 0.9 GB zipped) and most files are over GitHub's 100 MB file limit, so only the three small dictionary files are kept in this repo.

## Setup

1. Download the dataset from the Kaggle link above (Download button, or `kaggle datasets download -d nguyenvy/nhanes-19882018`).
2. Unzip it into `Dataset/archive/`, next to the dictionary files already here.

Notebook 1 reads these files from `Dataset/archive/`:

- `chemicals_clean.csv`
- `demographics_clean.csv`
- `dietary_clean.csv`
- `medications_clean.csv`
- `questionnaire_clean.csv`
- `response_clean.csv`
- `dictionary_nhanes.csv` (included)

The `.gitignore` keeps the raw files out of git, so you can unzip them here safely.
