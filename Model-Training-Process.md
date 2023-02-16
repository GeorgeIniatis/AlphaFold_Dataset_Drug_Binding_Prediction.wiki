## DTIs Classification & Regression
* Created training and test sets for both classification and regression. Made sure that no drugs and proteins that appear in the test test also appeared in the training set. This led to the loss of a substantial number of DTIs but this process would better allow us to evaluate the trained models' real world predictive performance.
   * **Classification**: Training set size: 99705, Test set size: 816
   * **Regression**: Training set size: 10956, Test set size: 102
* Used RFECV on a sample of 10000 entries from the **classification** training set to reduce the features from **6474** to **388**.
* Used RFECV on a sample of 2000 entries from the **regression** training set to reduce the features from **6474** to **693**
* Baseline models with the selected drug descriptors and protein sequence descriptors. Optimised using [BayesSearchCV](https://scikit-optimize.github.io/stable/modules/generated/skopt.BayesSearchCV.html)
* Enhanced models with the selected drug descriptors and protein sequence descriptors and the protein structure embeddings. Optimised using [BayesSearchCV](https://scikit-optimize.github.io/stable/modules/generated/skopt.BayesSearchCV.html)
   * Structure embeddings could not be created for all proteins therefore the Training and Test sets size we slightly diminished
   * **Classification**: Training set size: 60202, Test set size: 497
   * **Regression**: Training set size: TBD, Test set size: TBD


## MFs Classification
* Decided to simplify problem from multi-label to one-class classification. The molecular function we will be trying to predict is "DNA Binding" as it is the most prevalent
* No training and test sets needed since this is a means to an end to get protein structural embeddings
* Set Size: **11034 (168 lost due to incorrect dimensions)**
* Used RFECV to reduce the features from **7757** to **144**.


## Training & Test Sets
- Given the nature of our dataset, many proteins can be associated with many drugs, we cannot do the traditional 80/20 split.
- What we chose to do is take a small subset of our dataset as our test set and remove any proteins and drugs associated with it from the training set. This has of course led to us not utilising some entries from the dataset but we are still left with a substantial amount of training and test data.
- We will use the same holdout test set to properly compare the performances of the baseline and enhanced models

## Models
- Classification:
   - Dummy Classifier
   - Logistic Regression
   - Linear Support Vector Classifier
   - K-Nearest Neighbour Classifier
   - Decision Tree Classifier
   - Random Forest Classifier
   - Stochastic Gradient Descent Classifier
- Regression:
   - Dummy Regressor
   - Linear Regression
   - Linear Support Vector Regression
   - K-Nearest Neighbour Regressor
   - Decision Tree Regressor
   - Random Forest Regressor
   - Stochastic Gradient Descent Regressor

## Metrics
- Will not rely on just one metric as it can lead to extremely wrong conclusions about the model's performance
- Classification Models
   - Sensitivity/Recall:
     - How many of the actual positives are labelled as positive by our model
     - tp / (tp/fn)
   - Precision: 
     - How many of positive predictions were actually true
     - tp / (tp/fp)
   - F1 Score:
     - Mean of precision and recall
     - Other versions that add more/less weight to precision or recall
   - Matthews correlation coefficient
   - Others that could be used:
     - ROC curce & AUC
     - PR curve (Better for class imbalance)
   - What do we care about most? False Positives or False Negatives?
- Regression Models
   - Negated Mean Absolute Error
   - R2 

## Evaluation
- Dummy models
- Test set for each experiment
- Permutation testing for model robustness (Not suitable for large datasets as in our case)
- Boostrap confidence intervals

## Common Practices
- Data will be scaled
- Some data exploration will be performed
- Cross validation will be used to find the best hyperparameters for our models
- Multiple metrics will be reported for each of our models
- The models will take the class imbalance into account
- The test sets will be stratified, preserving the class imbalance and will be used to reach appropriate conclusions