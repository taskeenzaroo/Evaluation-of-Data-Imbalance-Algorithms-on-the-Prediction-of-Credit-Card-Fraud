\# Evaluation of Data Imbalance Algorithms on Credit Card Fraud Prediction



A reproduction of the paper \*"Evaluation of Data Imbalance Algorithms on the Prediction of Credit Card Fraud"\* (Otoo et al., International Journal of Intelligent Information Technologies, 17(4), DOI: 10.4018/IJIIT.289967).



The project compares five resampling techniques with three classifiers on the Kaggle \[Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) dataset (284,807 transactions, 492 fraudulent, 0.172%).



| Category | Technique |

|---|---|

| Undersampling | One-Sided Selection (OSS), Neighbourhood Cleaning Rule (NCR) |

| Oversampling | SMOTE |

| Hybrid | SMOTE + Tomek Links (SMT), SMOTE + Edited Nearest Neighbours (SME) |



Classifiers: Logistic Regression (LR), Gaussian Naive Bayes (NB), K-Nearest Neighbours (KNN, k=3).

Metrics (fraud class): precision, recall, F1 and PR AUC. Accuracy is not used because it is about 99.8% for any model on this data.



\## Method



1\. \*\*Split:\*\* 70% / 30% train-test, then the 70% is split again 70% / 30% into train and validation (stratified, `random\_state=42`).



&#x20;  | Set | Rows | Genuine | Fraud |

&#x20;  |---|---|---|---|

&#x20;  | Train | 139,554 | 139,313 | 241 |

&#x20;  | Validation | 59,810 | 59,707 | 103 |

&#x20;  | Test | 85,443 | 85,295 | 148 |



2\. \*\*Scaling:\*\* `Time` and `Amount` are standardised. V1-V28 are already PCA outputs. The scaler is fitted on the training set only.

3\. \*\*Resampling:\*\* applied to the training set only. Validation and test stay imbalanced.



&#x20;  | Technique | Genuine | Fraud |

&#x20;  |---|---|---|

&#x20;  | OSS | 134,302 | 241 |

&#x20;  | NCR | 139,161 | 241 |

&#x20;  | SMOTE | 139,313 | 139,313 |

&#x20;  | SMOTE + Tomek | 139,313 | 139,313 (identical to SMOTE: no Tomek links removed) |

&#x20;  | SMOTE + ENN | 139,069 | 139,313 |



4\. \*\*Models:\*\* all 15 combinations (5 resamplers x 3 classifiers) trained and scored on the validation set, as in the paper.

5\. \*\*Tuning:\*\* random search for KNN's `n\_neighbors` (1 to 16, 10 iterations, 3-fold CV, scored with PR AUC) on the NCR data, as in the paper.

6\. \*\*Test set:\*\* the tuned KNN + NCR model is scored on the test set, as in the paper.



Extras beyond the paper are marked as such below.



\## Results



\### All 15 models, validation set



| Resampling | Model | Precision | Recall | F1 | PR AUC |

|---|---|---|---|---|---|

| OSS | LR | 0.889 | 0.699 | 0.783 | 0.792 |

| OSS | NB | 0.064 | 0.845 | 0.119 | 0.454 |

| OSS | KNN | 0.935 | 0.835 | 0.882 | 0.896 |

| NCR | LR | 0.864 | 0.738 | 0.796 | 0.794 |

| NCR | NB | 0.063 | 0.845 | 0.118 | 0.453 |

| NCR | KNN | 0.889 | 0.854 | 0.871 | 0.861 |

| SMOTE | LR | 0.062 | 0.942 | 0.117 | 0.810 |

| SMOTE | NB | 0.060 | 0.874 | 0.113 | 0.455 |

| SMOTE | KNN | 0.571 | 0.864 | 0.687 | 0.775 |

| SMT | LR | 0.062 | 0.942 | 0.117 | 0.810 |

| SMT | NB | 0.060 | 0.874 | 0.113 | 0.455 |

| SMT | KNN | 0.571 | 0.864 | 0.687 | 0.775 |

| SME | LR | 0.059 | 0.932 | 0.110 | 0.810 |

| SME | NB | 0.061 | 0.883 | 0.113 | 0.454 |

| SME | KNN | 0.511 | 0.874 | 0.645 | 0.740 |



\### Hyperparameter tuning (KNN + NCR)



Random search selected \*\*k = 10\*\* (CV PR AUC 0.789). The top values were nearly tied (k=6: 0.788, k=9: 0.788, k=3: 0.783). Only k=1 (0.730) was clearly worse.



| Model | Set | Precision | Recall | F1 | PR AUC |

|---|---|---|---|---|---|

| KNN k=3 (baseline) | Validation | 0.889 | 0.854 | 0.871 | 0.861 |

| KNN k=10 (tuned) | Validation | 0.875 | 0.816 | 0.844 | 0.838 |

| KNN k=10 (tuned) | Test | 0.843 | 0.723 | 0.778 | 0.808 |



Tuning did not improve on the default k=3 on the validation set.



\*\*Extension (not in the paper):\*\* the same search on the OSS data selected k=3 (CV PR AUC 0.743), the same as the default, so tuning changed nothing there (test: precision 0.904, recall 0.764, F1 0.828, PR AUC 0.856).



\### Extra (not in the paper): all 15 models on the test set



The paper reports test results only for the tuned KNN. These are included to check whether the validation patterns hold on held-out data.



| Resampling | Model | Precision | Recall | F1 | PR AUC |

|---|---|---|---|---|---|

| OSS | LR | 0.864 | 0.642 | 0.736 | 0.706 |

| OSS | NB | 0.062 | 0.804 | 0.115 | 0.412 |

| OSS | KNN | 0.904 | 0.764 | 0.828 | 0.856 |

| NCR | LR | 0.856 | 0.682 | 0.759 | 0.714 |

| NCR | NB | 0.061 | 0.804 | 0.113 | 0.404 |

| NCR | KNN | 0.873 | 0.791 | 0.830 | 0.833 |

| SMOTE | LR | 0.058 | 0.865 | 0.108 | 0.755 |

| SMOTE | NB | 0.058 | 0.831 | 0.109 | 0.422 |

| SMOTE | KNN | 0.587 | 0.845 | 0.693 | 0.773 |

| SMT | LR | 0.058 | 0.865 | 0.108 | 0.755 |

| SMT | NB | 0.058 | 0.831 | 0.109 | 0.422 |

| SMT | KNN | 0.587 | 0.845 | 0.693 | 0.773 |

| SME | LR | 0.054 | 0.865 | 0.103 | 0.759 |

| SME | NB | 0.058 | 0.831 | 0.108 | 0.425 |

| SME | KNN | 0.470 | 0.845 | 0.604 | 0.700 |



\## Findings

\- \*\*KNN is the best classifier and Naive Bayes the worst\*\*, as in the paper. NB reaches high recall but precision of about 0.06 with every resampler.

\- \*\*KNN + OSS had the highest validation scores (F1 0.882), with KNN + NCR close behind (F1 0.871)

\- \*\*Balancing with SMOTE-based methods raises recall but collapses precision.\*\* LR precision falls from about 0.86-0.89 (OSS, NCR) to about 0.06, and KNN precision from about 0.89-0.93 to 0.51-0.57. The pattern holds on both validation and test.

\- \*\*For KNN, OSS and NCR clearly beat SMOTE and the hybrids\*\* (validation F1 about 0.87-0.88 vs 0.65-0.69). Because both retained almost all genuine rows here, this is better read as "KNN does best when the training data keeps its natural class balance".

\- \*\*SMOTE + Tomek Links removed nothing\*\*, so it is identical to SMOTE. SMOTE + ENN removed 244 genuine rows and scored lowest for KNN, as in the paper.

\- \*\*Tuning k did not help\*\*, which agrees with the paper's conclusion.



\## Best combination: where this reproduction differs from the paper



The paper concludes that \*\*KNN with NCR\*\* is the best combination. In this reproduction, \*\*KNN with OSS\*\* scored highest on the validation set, with KNN + NCR close behind:



| KNN (k=3) | Set | Precision | Recall | F1 | PR AUC |

|---|---|---|---|---|---|

| OSS | Validation | 0.935 | 0.835 | 0.882 | 0.896 |

| NCR | Validation | 0.889 | 0.854 | 0.871 | 0.861 |

| OSS | Test (extra) | 0.904 | 0.764 | 0.828 | 0.856 |

| NCR | Test (extra) | 0.873 | 0.791 | 0.830 | 0.833 |



The two are effectively tied: the validation F1 gap is 0.011, which is a few transactions out of 103 fraud cases, and on the test set their F1 is the same (0.83). OSS has the higher PR AUC on both sets, and NCR the slightly higher recall.



Why the ranking can differ from the paper:



\- The paper's OSS kept only 4,962 genuine rows, while mine kept about 134,000. My OSS set is therefore almost the same as the NCR set, so similar KNN scores are expected. The paper's OSS was a much smaller, more heavily undersampled set.

\- The retained OSS size changed by a few hundred rows between runs with the same seed, so the OSS result is not perfectly stable.

\- With only 103 (validation) and 148 (test) fraud cases, a one-or-two-point F1 difference cannot separate the two reliably.



The paper's NCR advantage was therefore \*\*not reproduced\*\*, but the main conclusion is: KNN with an undersampling method that keeps the natural class balance (OSS or NCR) beats SMOTE-based methods by a wide margin.





\## Comparison with the paper



| | Paper | This reproduction |

|---|---|---|

| OSS genuine rows | 4,962 | 134,302 |

| KNN + NCR, validation (F1 / PR AUC) | 0.825 / 0.810 | 0.871 / 0.861 |

| KNN + OSS, validation (F1 / PR AUC) | 0.808 / 0.804 | 0.882 / 0.896 |

| Best KNN combination | NCR | OSS and NCR are about tied (OSS slightly ahead) |

| NCR genuine rows removed | 187 | 152 |

| Tuned k | 2 (score 0.999, probably accuracy) | 10 (PR AUC) |

| Tuned KNN on test (P / R / F1) | 0.82 / 0.81 / 0.81 | 0.84 / 0.72 / 0.78 |



\### Differences and caveats



\- \*\*OSS:\*\* the paper reports 4,962 genuine rows after OSS. I could not reproduce that. My OSS retained about 134k, and the retained count changed by a few hundred between runs with the same seed. The paper does not give enough detail (scaling, OSS parameters, seed) to explain the gap. Because my OSS set is nearly the same as NCR, their KNN results are close, and the paper's small NCR advantage was not reproduced.

\- \*\*Evaluation sets:\*\* in the paper, Figures 7-21 use the validation set (support 59,712 + 98) and only the tuned KNN (Figure 22) uses the test set. The paper compares the tuned model on test with a baseline on validation, which is not like-for-like. Here the tuned and baseline models are both scored on validation.

\- \*\*Scaling:\*\* only Time and Amount are standardised ("some features" in the paper). The splits are stratified and seeded, while the paper's were not.

\- \*\*Tuning metric:\*\* PR AUC instead of the paper's apparent accuracy.

\- \*\*Duplicates:\*\* the dataset contains 1,081 exact duplicate rows. They were kept (the paper's reported split sizes imply none were removed), so KNN scores may be slightly optimistic if a test row has a copy in the training set.

\- \*\*Small numbers of fraud cases:\*\* validation has 103 fraud cases and test 148, so differences of a few points in F1 (about one or two transactions) are noise. Only the large gaps above are reliable.

\- \*\*Single split, single seed.\*\* Results are an observation from one experiment, not a general rule.

\- The paper's recall formula (Eqn 8) is written as TP / (TP + TN). The correct formula is TP / (TP + FN), which is what scikit-learn computes.



\## How to run



```bash

pip install -r requirements.txt

jupyter notebook credit\_card\_fraud\_imbalance.ipynb

```



The dataset is downloaded with `kagglehub` (a Kaggle account may be required) and is not stored in this repo.



All slow steps (splits, resampled datasets, tuning, result tables) are saved to a local `saved/` folder and to CSV files. The `RERUN` flag at the top of the notebook controls this:



\- `RERUN = False` (default): load saved files when they exist, and compute only what is missing.

\- `RERUN = True`: recompute everything. This takes several hours (two random searches of about 80 minutes each, plus SMOTE hybrids and KNN predictions on about 280k rows).



Result files: `results.csv` (15 models, validation), `final\_tuning\_comparison.csv` (KNN + NCR, k=3 vs tuned), `final\_tuning\_oss.csv` (OSS extension), `test\_results.csv` and `val\_vs\_test.csv` (extra, all models on test).



\## Reference



Otoo, G., Appati, J. K., Yaokumah, W., Soli, M. A. T., Nwolley, S. J., \& Ludu, J. Y. \*Evaluation of Data Imbalance Algorithms on the Prediction of Credit Card Fraud.\* International Journal of Intelligent Information Technologies, 17(4). DOI: 10.4018/IJIIT.289967

