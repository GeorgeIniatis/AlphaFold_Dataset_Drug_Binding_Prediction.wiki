## Experiment 1: Use the protein sequence and drug QSAR descriptors
- Category 1: Uniprot Sequence Embedding + Drug QSAR Descriptors
- Category 2: Protein Sequence Descriptors + Drug QSAR Descriptors

## Experiment 2: Use the protein sequence, the protein 3D structure and the drug QSAR descriptors
- Category 1: UniProt Sequence Embedding + Protein 3D Structure Embedding (Created with Contact Maps + UniProt per residue embeddings) + Drug QSAR Descriptors
- Category 2: Protein Sequence Descriptors + Protein 3D Structure Embedding (Created with Contact Maps + Per Sesidue descriptors + PSSMs) + Drug QSAR Descriptors

## Experiment 3: Use the protein sequence, the protein 3D pockets and the drug QSAR descriptors
- TBD

## Building the GCN
Things to consider:
- Layers and number of neurons
- Activation function
- Batch size and batch normalisation
- Max pooling
- Regularisation
- Dropout
- Optimisation function
- Loss function (Is this even needed?)

## Dataset
- 80/20 split between training and test sets
- For each experiment the same holdout test set will be used in order to properly compare the performance of the two different categories

## Models
- Classification:
   - Dummy Classifier
   - Logistic Regression
   - Support Vector Classifier
   - K-Nearest Neighbour Classifier
   - Random Forest Classifier
   - Decision Tree Classifier
   - Stochastic Gradient Descent Classifier
- Regression:
   - Dummy Regressor
   - Linear Regression
   - Support Vector Regression
   - K-Nearest Neighbour Regressor
   - Random Forest Regressor
   - Decision Tree Regressor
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
- Permutation testing for model robustness

## Common Practices
- Data will be scaled
- Some data exploration will be performed
- Cross validation will be used to find the best hyperparameters for our models
- Multiple metrics will be reported for each of our models
- The models will take the class imbalance into account
- The testing sets will be stratified, preserving the class imbalance and will be used to reach appropriate conclusions
