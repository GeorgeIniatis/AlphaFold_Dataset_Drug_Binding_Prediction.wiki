## Meeting Minutes
- DTIs NN Validation Loss Not Decreasing
   - Try out a model with just the drug and protein descriptors
   - Simplify model as much as possible and work from there
   - Try out BinaryCrossEntropyLoss
   - Could try two different models, one with the drug and protein descriptors and another with the contact maps and bring them together
- Protein Structure Embeddings
   - Plot PCA with just the protein descriptors to see any similarity or difference
   - Two distinct 'families' are visible. Pick a couple of examples and compare them with UniProt

## Action Plan
- Simplify DTIs NN and try out different strategies to improve performance
- Work on the enhanced Scikit-Learn models