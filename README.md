# CMP6202_BANKING77_23223427
# BANKING77 Support Query Classification

CMP6202 AI and Machine Learning coursework. This project classifies customer
support messages into 77 banking intents using the BANKING77 dataset.

## Files

- `CMP6202_BANKING77_23223427.ipynb` — complete notebook with data preparation,
  model training, evaluation and saved results.
- `train.csv` and `test.csv` — the official BANKING77 data splits.

## How to run

1. Download the `.ipynb` file from this repository.
2. Open Google Colab and select File → Upload notebook.
3. If rerunning the DistilRoBERTa section, select Runtime → Change runtime type
   and choose a GPU, such as a T4 if available.
4. Select Runtime → Run all. The notebook loads the official BANKING77 data,
   trains the models and displays the evaluation results.

## Results

DistilRoBERTa achieved **92.18% accuracy** and **0.9219 macro-F1** on the
official test set of 3,080 queries.

## Dataset attribution

BANKING77 was introduced by Casanueva et al. (2020) in
*Efficient Intent Detection with Dual Sentence Encoders*.

- [Original dataset files](https://github.com/PolyAI-LDN/task-specific-datasets/tree/master/banking_data)
- [Paper](https://arxiv.org/abs/2003.04807)
- [Dataset licence — CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
