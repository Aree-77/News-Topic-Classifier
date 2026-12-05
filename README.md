# News Topic Classifier (A13)

A Natural Language Processing project that classifies newsgroup posts into four topics using Multinomial Naive Bayes, Logistic Regression, TF-IDF, and word count features.

**Course:** CS1763 – Natural Language Processing  
**University:** Al-Baha University  
**Instructor:** Dr. Mohammed Alliheedi

The development and testing of this project have been done using Google Colab prior to publishing on Github where this repository can be found.

## Project Overview

The goal of this project is to develop and test a text classifier which can automatically classify the topic of a particular newsgroup message.

In this project, two different classification techniques and two different features extraction approaches have been compared in order to find out which combination works better based on the Macro-F1 score.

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

The project consists of ten key stages:

1. Loading and exploring the data.
2. Cleaning the data and preprocessing the texts.
3. Majority class baseline.
4. Multinomial Naive Bayes classification.
5. Logistic Regression classification.
6. Evaluation of the final model.
7. Confusion matrix and analyzing the most important words.
8. Automatic and manual error analysis.
9. Demo of predictions in real-time mode.
10. Saving the trained model and preprocessing data for demo purposes.

### Text Preprocessing

- Removal of headers, footers and quoted responses.
- Removal of empty and duplicate train examples.
- Removal of exact train examples that coincide with the test set.
- Removal of duplicated and signature lines.
- Conversion to lowercase.
- Removal of emails and URLs.
- Tokenization with NLTK.
- Removal of stopwords, non-alphabetical words and short (<3) words.

### Feature Extraction

- TF-IDF (Term Frequency–Inverse Document Frequency).
- Word Counts (Bag of Words).

### Model Training and Evaluation

- Dummy Classifier for the majority class.
- Multinomial Naïve Bayes.
- Logistic Regression.
- Stratified 5-fold cross-validation on the training data.
- Hyperparameter optimization with GridSearchCV.
- Set seed: 42.
- Main performance metric: Macro F1 score.
- Additional metrics: Accuracy, Precision, and Recall.

Selection of the final model was done based on its performance through cross-validation.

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

TF-IDF attained better Macro-F1 values than word counts in the case of both classifiers.

## Error Analysis

The selected model misclassified 205 test samples.

| Error Group | Number of Errors |
|---|---:|
| Empty after cleaning | 48 |
| Short posts | 42 |
| Close-call predictions | 41 |
| Remaining mistakes | 74 |
| **Total** | **205** |

Moreover, 30 examples of misclassification were manually reviewed to understand potential causes behind the inaccurate prediction such as lack of context, overlapping of vocabulary, irrelevant topics, and ambiguity of words.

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

The dataset is automatically downloaded using scikit-learn. Internet access will be required to download the dataset and NLTK data.

Neither dataset uploading nor GPU usage is required.

## Optional Interactive Demo

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Aree-77/News-Topic-Classifier/blob/main/interactive_demo/Interactive_Demo.ipynb)

Another feature of the Gradio interface enables the user to type their own text and see the classification topic and probability of all the four classes.

### How to Use

1. Open the interactive demo using the Colab button above.
2. Select **Runtime → Run all**.
3. Wait for the interface to appear.
4. Enter a text or select one of the provided examples.
5. Click **Classify Text**.

The demo automatically retrieves the saved model and pre-processing data from GitHub. Retraining and manual upload of files are not needed.

### Tested Environment

| Software | Version |
|---|---|
| Python | 3.13.18 |
| Scikit-learn | 1.6.1 |
| NLTK | 3.9.1 |
| Joblib | 1.6.0 |
| Gradio | 6.32.0 |

The demo notebook installs the required library versions automatically.

> **Important:** The interactive interface is an add-on component and is entirely separate from the main project notebook. This project can be run and graded without Gradio. Even in case the interactive interface is not available, the prediction demo available within step 9 of the main notebook will suffice.

The gradio sharing link is temporary and is dependent on the runtime and the availability of the external service, Predicted probabilities do not guarantee correct classifications. Be careful about entering any sensitive data into the interface.

Please only import the provided joblib files from this version of the repository.

## Limitations

• The dataset consists of historical newsgroup articles and involves only four categories.
• Text processing can result in loss of information, like numbers and abbreviations.
• 63 test samples became empty after preprocessing but were retained for evaluation.
• Errors that were analyzed by humans are just some examples of misclassified data, and the offered reasons are not necessarily true for the case.
•The list of repeated lines was created from the entire training set before cross-validation. This may cause some information leakage between folds, but its dose not impact the test set.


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

Developed as part of the CS1763 Natural
