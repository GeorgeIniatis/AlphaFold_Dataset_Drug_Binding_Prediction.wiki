## Meeting Minutes
This meeting mainly focussed on Q/A

- Q: Very high test set performance. Could this be due to data contamination?
   - Shuffle drugs if > 100 when retrieving them from PubChem
   - Resplit the training and test sets so the test set contains unseen proteins and drugs
   - Create a PCA plot of the two classes. Should be some overlap

- Q: Check robustness without refitting
   - Boostrap confidence intervals

- Q: Cross Validation for NN
   - Yes. Validation loss can be used for early stopping to prevent overfitting
   - Tools like Tensorboard could be useful

- Q: Streamlit app at the end of the project
   - If possible
   - Could be difficult with the size of the trained models

- Q: Interim report expectations
   - Introduction
   - Lit review
   - What has been done
   - What will be done

## Action Plan
- Work on the interim report
- Implement things discussed in this meeting