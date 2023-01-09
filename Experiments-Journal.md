## Research Questions
- Can we just use AlphaFold protein sequences (Embeddings or Descriptors) and the drug QSAR descriptors to make predictions? How accurate is such a system?
- Can we convert AlphaFold protein structures to an embedding?
- Can we then use these embeddings in combination with the protein sequences and the drug QSAR descriptors to make predictions? How accurate is such a system?
- Can we find a pocket tool that works well with the AlphaFold proteins?
- Can we identity the pockets of AlphaFold proteins and use their 3D structures, either as part of a group or individually, to make predictions? How accurate is such a system?
- Is the trained system good enough? Can we try another method/process to improve it?
- Can we use the trained system to predict previously unknown proteins that can bind with a drug?

## Experiments
   - Baseline Models using the selected protein sequence and drug QSAR descriptors
   - Create 3D structure embeddings using protein contact maps, residue descriptors, PSSMs, and UniProt per residue embeddings
      - The embeddings will be calculated using a GNN that tried to predict a protein's functional family
   - Enhanced Models using the protein 3D structure embeddings in addition to the selected protein sequence and drug QSAR descriptors 
   - Enhanced Models using the protein 3D pockets embeddings in addition to the selected protein sequence and drug QSAR descriptors (TBD)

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

### DL Information
- For each example make a prediction (Forward pass)
- Measure the output error
- Go back through each layer to measure error contribution from each connection (Back propagation)
- Make a small change to weights in direction to reduce output error (Gradient descent)

### Embeddings Information
- The embedding layer is just a hidden layer with one unit per dimension
- Potentially hunders of dimensions. Usually square root of 4 possible values
- Once we have the embeddings we can use someting like PCA or t-SNE to create a nice graph


## Training & Test Sets
- Given the nature of our dataset, many proteins can be associated with many drugs, we cannot do the traditional 80/20 split.
- What we chose to do is take a small subset of our dataset as our test set and remove any proteins and drugs associated with it from the training set. This has of course led to us not utilising some entries from the dataset but we are still left with a substantial amount of training and test data.
- We will use the same holdout test set to properly compare the performances of the baseline and enhanced models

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
- Permutation testing for model robustness (Not suitable for large datasets as in our case)
- Boostrap confidence intervals

## Common Practices
- Data will be scaled
- Some data exploration will be performed
- Cross validation will be used to find the best hyperparameters for our models
- Multiple metrics will be reported for each of our models
- The models will take the class imbalance into account
- The testing sets will be stratified, preserving the class imbalance and will be used to reach appropriate conclusions (Is it?)

## Output System
- Enter human protein accession and drug cid and model (Or just our best one?)
- Protein sequence and structure embeddings would need to be pre-calculated. Would need a csv with these pre-calculated values
- Drug descriptors could be extracted on the spot however what if a particular descriptor is missing
- System predicts if the two bind and returns a confidence score if possible
- Should become clearer as the project matures
