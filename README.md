
# News Topic Classifier (A13)

A Natural Language Processing project that classifies newsgroup posts into four topics using Multinomial Naive Bayes, Logistic Regression, TF-IDF, and word count features.

**Course:** CS1763 – Natural Language Processing  
**University:** Al-Baha University  
**Instructor:** Dr. Mohammed Alliheedi

This project was developed and tested in Google Colab before being published on GitHub. This repository contains the final implementation and supporting project files.

## Project Overview

The objective of this project is to build and evaluate a text classification system that automatically identifies the topic of a given newsgroup post.

The project compares two classification algorithms and two feature extraction methods to determine which combination performs best, using Macro-F1 as the primary evaluation metric.

## Dataset

The project uses the [20 Newsgroups Dataset](https://qwone.com/~jason/20Newsgroups/) with its official by-date training and test split.

Four categories were selected:

| Category | Topic |
|---|---|
| `comp.graphics` | Computer Graphics |
| `rec.autos` | Automobiles |
| `sci.med` | Medicine |
| `sci.space` | Space |

### Dataset Size

| Split | Original | After Preprocessing |
|---|---:|---:|
| Training | 2,365 | 2,280 |
| Test | 1,575 | 1,575 |

All test samples were retained to preserve the official test split.

## Methodology

The project is organized into ten main steps:

1. Data loading and exploration.
2. Data cleaning and text preprocessing.
3. Majority-class baseline.
4. Multinomial Naive Bayes classification.
5. Logistic Regression classification.
6. Final model evaluation.
7. Confusion matrix and analysis of important words.
8. Automatic and manual error analysis.
9. Live prediction demo.
10. Save the trained model and preprocessing data for the interactive demo.

### Text Preprocessing

- Removal of headers, footers, and quoted replies.
- Removal of empty and duplicate training samples.
- Removal of exact training samples overlapping with the test set.
- Removal of repeated lines and signatures.
- Lowercase conversion.
- Email and URL removal.
- Tokenization using NLTK.
- Removal of stopwords, non-alphabetical tokens, and words shorter than three characters.

### Feature Extraction

- TF-IDF (Term Frequency–Inverse Document Frequency).
- Word Counts (Bag of Words).

### Model Training and Evaluation

- Majority-class baseline using DummyClassifier.
- Multinomial Naive Bayes.
- Logistic Regression.
- Stratified 5-fold cross-validation on the training set.
- Hyperparameter tuning using GridSearchCV.
- Fixed random seed: 42.
- Primary evaluation metric: Macro-F1.
- Additional metrics: Accuracy, Precision, and Recall.

The final model was selected based on cross-validation performance before final test evaluation.

## Results

| Model | CV Macro-F1 | Test Macro-F1 | Test Accuracy |
|---|---:|---:|---:|
| Majority-Class Baseline | 0.101 | 0.100 | 0.251 |
| **Naive Bayes + TF-IDF** | **0.896** | **0.870** | **0.870** |
| Naive Bayes + Word Counts | 0.885 | 0.855 | 0.855 |
| Logistic Regression + TF-IDF | 0.884 | 0.840 | 0.839 |
| Logistic Regression + Word Counts | 0.846 | 0.803 | 0.803 |

The best-performing model was **Multinomial Naive Bayes with TF-IDF**, achieving:

- Cross-validation Macro-F1: **89.6%**
- Test Macro-F1: **87.0%**
- Test Accuracy: **87.0%**
- Correct predictions: **1,370 out of 1,575**

TF-IDF achieved higher Macro-F1 scores than word counts for both classifiers in the reported experiments.

## Error Analysis

The selected model misclassified 205 test samples.

| Error Group | Number of Errors |
|---|---:|
| Empty after cleaning | 48 |
| Short posts | 42 |
| Close-call predictions | 41 |
| Remaining mistakes | 74 |
| **Total** | **205** |

Additionally, 30 misclassified samples were manually examined to identify possible reasons for incorrect predictions, including limited context, overlapping vocabulary, off-topic content, and word ambiguity.

## Repository Structure

```
News-Topic-Classifier/
│
├── NLP_Full_Project.ipynb
├── README.md
│
└── interactive_demo/
    ├── Interactive_Demo.ipynb
    ├── trained_model.joblib
    ├── preprocessing_data.joblib
    └── requirements.txt
```

| File | Description |
|---|---|
| `NLP_Full_Project.ipynb` | Complete project implementation, training, evaluation, and analysis. |
| `Interactive_Demo.ipynb` | Optional standalone Gradio interface. |
| `trained_model.joblib` | Saved TF-IDF and Multinomial Naive Bayes pipeline. |
| `preprocessing_data.joblib` | Saved stopwords and repeated-line filtering data. |
| `requirements.txt` | Tested library versions for the interactive demo. |

## How to Run the Main Project

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Aree-77/News-Topic-Classifier/blob/main/NLP_Full_Project.ipynb)

1. Open the main notebook using the Colab button above.
2. Connect to a Python runtime.
3. Select **Runtime → Run all**.
4. Follow the notebook sections to view the results, confusion matrix, error analysis, and prediction examples.

The dataset is downloaded automatically using scikit-learn. An internet connection is required for downloading the dataset and NLTK resources.

No manual dataset upload or GPU is required.

## Optional Interactive Demo

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Aree-77/News-Topic-Classifier/blob/main/interactive_demo/Interactive_Demo.ipynb)

An additional Gradio interface allows users to enter their own text and view the predicted topic and estimated probabilities for all four categories.

### How to Use

1. Open the interactive demo using the Colab button above.
2. Select **Runtime → Run all**.
3. Wait for the interface to appear.
4. Enter a text or select one of the provided examples.
5. Click **Classify Text**.

The demo automatically downloads the saved model and preprocessing data from GitHub. No retraining or manual file upload is required.

### Tested Environment

| Software | Version |
|---|---|
| Python | 3.13.18 |
| Scikit-learn | 1.6.1 |
| NLTK | 3.9.1 |
| Joblib | 1.6.0 |
| Gradio | 6.32.0 |

The demo notebook installs the required library versions automatically.

> **Important:** The interactive interface is an optional extension and is completely independent of the main project notebook. The main project can be executed and evaluated without Gradio. If the interactive interface is unavailable, the built-in prediction demo in Step 9 of the main notebook can still be used.

Gradio sharing links are temporary and depend on the active runtime and external service availability. Predicted probabilities should not be interpreted as guaranteed correctness. Avoid entering sensitive information into the shared interface.

Only load the provided Joblib files from a trusted version of this repository.

## Limitations

- The dataset contains historical newsgroup posts and covers only four topics.
- Text preprocessing may remove useful information, such as numbers and short technical terms.
- The test set includes 63 samples that became empty after preprocessing.
- The manually reviewed errors represent a selected subset of misclassified samples, and the suggested causes are not confirmed explanations of model behavior.

## Tools and Technologies

- Python
- Google Colab
- Jupyter Notebook
- Scikit-learn
- NLTK
- Pandas
- NumPy
- Matplotlib
- Joblib
- Gradio

## Team Members

- Arwa Saeed Alghamdi
- Razan Ayed Alghamdi

## AI Usage

ChatGPT (OpenAI) and Claude (Anthropic) were used to assist with understanding the dataset and methods, writing and reviewing parts of the code, improving explanations, and supporting error analysis. The team executed the notebook, reviewed the outputs, and analyzed the results.

## References

1. Bird, S., Klein, E., & Loper, E. (2009). [Natural Language Processing with Python](https://www.nltk.org/book/ch01.html#operating-on-every-element). O'Reilly Media.
2. Scikit-learn. [Classification of text documents using sparse features](https://scikit-learn.org/stable/auto_examples/text/plot_document_classification_20newsgroups.html).
3. Scikit-learn. [fetch_20newsgroups documentation](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_20newsgroups.html).
4. Rennie, J. [20 Newsgroups Dataset](https://qwone.com/~jason/20Newsgroups/).

---

Developed as part of the CS1763 Natural Language Processing course at Al-Baha University.
