# Implementation review

These are six independent reference notebooks reviewed for design decisions. Scores below are their saved outputs, not reproductions or comparable benchmarks. The data snapshots, filtering and splits differ. PitchIQ uses original code and the Web Robots source linked in data/README.md.

## [rishabhRsinghvi/CrowdFunding-Campaign-Success-Prediction](https://github.com/rishabhRsinghvi/CrowdFunding-Campaign-Success-Prediction/blob/bb226e44453498e308248871c0a0c230b7a4634a/Modeling.ipynb)

The cleaned campaign model drops backer counts and USD pledged. Its logistic regression reports 72.1% accuracy on a stratified random test split. PitchIQ uses later launches for testing.

## [srishtis/Kaggle-Kickstarter-Project-Status-Prediction](https://github.com/srishtis/Kaggle-Kickstarter-Project-Status-Prediction/blob/a1a459416cc348510efcef3dd1bca0bfe814dd12/kernel.ipynb)

The 2018 Kickstarter CSV notebook derives duration from launch and deadline and compares classifiers using test accuracy. PitchIQ also uses duration, keeping fractional days.

## [griffinhundley/kickstarter_success](https://github.com/griffinhundley/kickstarter_success/blob/e0b7dc293321cfdf909c753a20bfeba0e70ef2f0/notebooks/final_notebook.ipynb)

The merged Kickstarter export includes repeated projects. This notebook examines duplicate blurbs and launch dates, separates live projects and evaluates several models. PitchIQ deduplicates IDs and normalized pitches.

## [TokyoExpress/kickstarter-analysis](https://github.com/TokyoExpress/kickstarter-analysis/blob/c7a242bd0c4ff53e6593b7c8d06a9e466830b801/ML.ipynb)

The notebook tests launch information, duration and USD goals. Its all-success comparison reports 76.55% accuracy on its sample, showing why even a simple baseline matters.

## [rileypredum/Kickstarter-Campaign-Success-Prediction](https://github.com/rileypredum/Kickstarter-Campaign-Success-Prediction/blob/34697666892bd5739806587a2646e6bffde1b6d2/kickstarter.ipynb)

The reduced table includes pledged funds, backer counts and spotlight status. Its classification reports include very high scores. Those inputs are unavailable at launch.

## [IstiakFahim/kickstarter-analytics-pyspark](https://github.com/IstiakFahim/kickstarter-analytics-pyspark/blob/3d8f06eb8794145ce81eb38b17415b280f91580e/kickstarter.ipynb)

The feature list contains completion percentage, money pledged and backers. A reported random forest accuracy above 99% therefore answers a different question from a launch-time forecast.

