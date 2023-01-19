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

## Output System
- Enter human protein accession and drug cid and model (Or just our best one?)
- Protein sequence and structure embeddings would need to be pre-calculated. Would need a csv with these pre-calculated values
- Drug descriptors could be extracted on the spot however what if a particular descriptor is missing
- System predicts if the two bind and returns a confidence score if possible
- Should become clearer as the project matures
