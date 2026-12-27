# PitchIQ · Kickstarter funding prediction

Can a title and short pitch predict whether a campaign reaches its funding goal? Using **120,778 completed US campaigns** across three time windows, this project compares text alone with text plus proposed campaign details.

## Results on January–September 2019 launches

The expanded logistic regression correctly classified **9,759 of 12,334 campaigns**. It reached **79.12% accuracy** and **85.14% F1** for successful campaigns. Predicting success for everyone gave 71.51% accuracy.

| Model | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Always predict success | 71.51% | 71.51% | 100.00% | 83.39% |
| TF-IDF logistic regression | 76.47% | 83.15% | 84.15% | 83.65% |
| Logistic regression with campaign details | 75.51% | 84.11% | 81.07% | 82.56% |
| Keras text neural network | 76.08% | 82.45% | 84.55% | 83.49% |
| **Expanded logistic regression** | **79.12%** | **86.68%** | **83.66%** | **85.14%** |

## Two experiments

1. [Original comparison](PitchIQ.ipynb) compares two logistic regressions and a small neural network. Adding the goal, category and duration helped on validation but reduced test accuracy by 0.96 percentage points. The neural network was within 0.4 points of text-only logistic regression.
2. [Expanded model](PitchIQ_Accuracy.ipynb) adds subcategory, goal bands, preparation time, text characteristics and creator history from prior calendar years. It also compares regularization and decision cutoffs on validation. Accuracy rose by 2.65 percentage points over text-only logistic regression.

**Evaluation limit.** The second experiment followed inspection of the original test results and reused the same period. Treat the improvement as exploratory until confirmed on a fresh period. Precision and recall use success as the positive label.

![Expanded model results](accuracy_reports/confusion.png)

## Original experiment design

1. Keep completed US projects with USD goals. Remove duplicates and obvious outcome phrases. No pledged amounts, backers, campaign progress or staff selections enter the models.
2. Train on 95,803 projects ending before 2018. Validate on 12,641 launched and completed in 2018. Test on 12,334 projects launched between January and September 2019 and completed before the snapshot. Campaigns crossing training or validation boundaries are excluded.
3. **Text LR** learns from TF-IDF word unigrams and bigrams. **Combined LR** also reads the log goal, one-hot category and duration. **Text NN** uses trainable word embeddings, average pooling, a 16-unit hidden layer and sigmoid output. **Majority** always predicts the most frequent training label.
4. Pick regularization and epoch by validation accuracy. Keep a fixed 0.5 decision threshold. Compare every model on the same later campaigns.

## What the training data shows

Campaigns asking for up to $1,000 succeeded in 65.8% of cases. For goals above $50,000 the rate was 22.0%. This is an association across different projects. It does not show what would happen if a creator lowered a particular goal.

![Training success by category and goal](reports/campaigns.png)

## How to run on Windows

Open the **PitchIQ** folder in VS Code with the Python and Jupyter extensions. You can inspect the saved outputs without installing packages. To reproduce the analysis, use 64-bit Python 3.12 in a clean environment. Run these commands in the folder containing the notebook.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Open either notebook, select the .venv interpreter as the notebook kernel, and click **Run All**. The first cell caches the original archive. Allow time for download and training. See [data instructions](data/README.md) for the manual fallback. Rerunning overwrites the generated reports. The final code cell in PitchIQ.ipynb accepts your own title, blurb, category, USD goal and duration in days.

The saved run used Python 3.12 and TensorFlow CPU 2.20 on Linux. The requirements use the TensorFlow 2.20 package for Windows. Random seed 42 is set for Keras. Small numerical differences can occur across platforms.

## Data and scope

[Web Robots](https://webrobots.io/kickstarter-datasets/) published the [12 December 2019 Kickstarter CSV snapshot](https://s3.amazonaws.com/weruns/forfun/Kickstarter/Kickstarter_2019-12-12T03_20_05_306Z.zip). The US/USD restriction keeps goals comparable. The binary task excludes live, suspended and cancelled projects. The sample includes creative projects and businesses. Success means reaching a Kickstarter goal, not securing venture capital or becoming profitable.

The snapshot may include edits made after launch. The analysis filters common outcome phrases, duplicate IDs and repeated normalized pitches. It cannot recover original text or exclude all repeat creators. Later campaigns and countries outside the sample may behave differently.

## Project files

![Original comparison](reports/results.png)

- [Expanded model scores](accuracy_reports/metrics.csv) and [validation trials](accuracy_reports/validation.csv) cover the second experiment.
- [Executed notebook](PitchIQ.ipynb) includes the full workflow and a fictional example.
- [Cleaning audit](reports/cleaning.csv) and [date splits](reports/splits.csv) account for the rows used.
- [Validation trials](reports/validation.csv), [test scores](reports/test_metrics.csv) and [confusion matrix](reports/confusion.csv) record evaluation details.
- [Six reference notebooks](REFERENCES.md) document model design choices and leakage risks.
