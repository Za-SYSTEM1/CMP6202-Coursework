***Student Prediction Model***
# Predicting Student Dropout (CMP6202 Coursework)

A machine learning project that predicts whether a university student will drop out, so that the university can step in early with support.
This is a classification task: **1 = dropout**, **0 = graduated or still enrolled**.

## Dataset

*Predict Students' Dropout and Academic Success*: 4,424 students and 36 features from a Portuguese higher education institution.

- Kaggle: https://www.kaggle.com/datasets/ankanhore545/dropout-or-academic-success
- Original source: Realinho, V. et al. (2022) *Predicting student dropout and academic success*. Data, 7(11), 146. https://doi.org/10.3390/data7110146
- Licence: CC BY 4.0

## Repository structure

```
CMP6202-Coursework/
├── Data/
│   └── Raw/
│       └── Dropout_Academic Success - Sheet1.csv
├── Notebooks/
│   └── build.ipynb
└── README.md
```

The notebook loads the data from `../Data/Raw/` as its where the dataset is being kept.

## How to run

1. Clone the repository:
   ** git clone https://github.com/Za-SYSTEM1/CMP6202-Coursework.git **
   ** cd CMP6202-Coursework **
2. Install the libraries (Python is a must requirement):
3. Open "Notebooks/build.ipynb" in Colab, Vs code or any other suitable program
4. Run all Cells

   'random_state=42' is used throughout the notebooks so all results can reproduced

Notebook contents:

1. Setup: Loading and checking the data
2. Target and the 80/20 train-test split 
3. Exploratory data analysis
4. Pre-processing pipelines 
5. Comparison of 7 models against a baseline
6. Experiments
7. Hyperparameter tuning plus evaluation on seen data
8. Final evaluation on the test set
9. Explaining the results
