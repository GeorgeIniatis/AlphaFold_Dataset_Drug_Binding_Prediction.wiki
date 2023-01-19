## DTIs
* Created training and test sets for both classification and regression. Made sure that no drugs and proteins that appear in the test test also appeared in the training set. This led to the loss of a substantial number of DTIs but this process would better allow us to evaluate the trained models' real world predictive performance.
   * **Classification**: Training set size: 99705, Test set size: 816
   * **Regression**: Training set size: 10956, Test set size: 102
* Used RFECV on a sample of 10000 entries from the **classification** training set to reduce the features from **6474** to **388**.
* Used RFECV on a sample of 2000 entries from the **regression** training set to reduce the features from **6474** to **TBD**
* Baseline models with the selected drug descriptors and protein sequence descriptors. Optimised using [BayesSearchCV](https://scikit-optimize.github.io/stable/modules/generated/skopt.BayesSearchCV.html)


## MFs