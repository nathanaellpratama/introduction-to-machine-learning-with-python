# Introduction to Machine Learning with Python

Reproduction and chapter-by-chapter summary of the book *Introduction to Machine Learning with Python: A Guide for Data Scientists* by Andreas C. Müller and Sarah Guido (O'Reilly, 2016). There is one notebook per chapter, each with runnable code, saved outputs, theory explanations and a chapter summary.

## Chapters

| # | Notebook | What it is about |
|---|---|---|
| 1 | [Introduction](01_introduction.ipynb) | Why machine learning, supervised vs. unsupervised learning, the Python tool stack, and a first classifier (k-NN on Iris) with a train/test split. |
| 2 | [Supervised Learning](02_supervised_learning.ipynb) | Overfitting and underfitting; k-NN, linear models, Naive Bayes, decision trees, random forests, gradient boosting, kernel SVMs and neural networks; uncertainty estimates. |
| 3 | [Unsupervised Learning and Preprocessing](03_unsupervised_learning.ipynb) | Scaling; PCA, NMF and t-SNE; k-means, agglomerative clustering and DBSCAN; how to evaluate clusters. |
| 4 | [Representing Data and Feature Engineering](04_representing_data_and_feature_engineering.ipynb) | One-hot encoding, binning, interactions and polynomials, log transforms, automatic feature selection and expert knowledge. |
| 5 | [Model Evaluation and Improvement](05_model_evaluation_and_improvement.ipynb) | Cross-validation, grid search, confusion matrix, precision, recall, F1, precision-recall and ROC curves, choosing a scoring metric. |
| 6 | [Algorithm Chains and Pipelines](06_algorithm_chains_and_pipelines.ipynb) | Combining preprocessing and models in a `Pipeline`, avoiding information leakage, searching over steps and models. |
| 7 | [Working with Text Data](07_working_with_text_data.ipynb) | Bag of words, stopwords, tf-idf, n-grams, stemming and lemmatization, and topic modelling with LDA on movie reviews. |
| 8 | [Wrapping Up](08_wrapping_up.ipynb) | Approaching a real problem, humans in the loop, production and A/B testing, writing your own estimator, further study. |

## Setup

Requires Python 3.13 (the versions in `requirements.txt` are the ones the outputs were produced with).

```bash
conda create -n ml-book python=3.13
conda activate ml-book
pip install -r requirements.txt
python -m spacy download en_core_web_sm
jupyter notebook
```

To draw decision trees and network diagrams, the [Graphviz](https://graphviz.org/download/) program must also be installed and on your `PATH`.

Run the notebooks from the repository folder. Chapters 3 and 7 take much longer than the others.

## Data

| Data | Used in | Source |
|---|---|---|
| Iris, breast cancer, digits | several | bundled with scikit-learn |
| adult, Citi Bike, RAM prices | 2, 4 | bundled with `mglearn` |
| Boston Housing | 2, 4, 6 | `data/boston_house_prices.csv`, taken from scikit-learn 1.1.3 |
| LFW faces | 3 | downloaded automatically by scikit-learn |
| IMDb reviews | 7 | downloaded automatically by the notebook |

Boston Housing was removed from scikit-learn because of an ethical problem with one of its features. It is used only to reproduce the book.

## Differences from the book

The book was written for scikit-learn 0.18. The code was updated for current libraries, for example `load_boston`, `get_feature_names_out`, `sparse_output`, `n_components` in LDA, 3-D plotting and the spaCy tokenizer. Some default settings changed too, so several scores differ from the printed ones; the explanations describe the results obtained here.

## Credits

Code examples come from the authors' repository [amueller/introduction_to_ml_with_python](https://github.com/amueller/introduction_to_ml_with_python), adapted as described above. Explanations are written in this repository's own words with the help of an AI assistant.
