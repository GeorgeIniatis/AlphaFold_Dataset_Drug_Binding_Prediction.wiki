## Meeting Minutes
This meeting mainly focussed on the discusion of concepts, ideas and some Q/A

* Agreed that the main problem we are currently facing is the conversion of the protein's 3D structure to something we can enter into a DL model. Protein contact maps could help us essentially convert the problem from 3D to 2D which could make things easier
* Discussed about the central dogma of molecular biology
* The project could be split up into 3 distinct experiments
   * Protein descriptors from its sequence
   * Protein descriptors from its sequence and its structure
   * Protein descriptors from its sequence and the specific binding site structures
* Discussed about multiple databases like PubChem and UniProt that could be used to create our dataset. We will likely face a large class imbalance since experiments are mainly done to find proteins and drugs that bind together and not the other way around.
* We should mention in the dissertation early on that our approach is many proteins to many drugs

Q: Should we aim at a DL system that incorporates both the protein embeddings and drug QSAR descriptors to make a binding prediction or a DL system that just supplies us protein embeddings that we can then use as feature vectors for more traditional Scikit-Learn ML algorithms?
* Both approaches would work but an end-to-end DL system could be more beneficial 

## Action Plan
* Continue with the literature review and making notes