## Process

* Downloaded the human proteins from [AlphaFold](https://alphafold.ebi.ac.uk/download) (UP000005640) - **23391 Proteins**
* Kept only F1 from AlphaFold. Left with **19966 Proteins**
* Retrieved all the protein accession numbers and sequences
* Extracted protein sequence embeddings from [UniProt](https://www.uniprot.org/help/embeddings) for each protein
* Extracted molecular function keywords using [UniProt API Calls](https://www.uniprot.org/help/programmatic_access) for each protein. . Dataset size: **11222 Proteins**
* Extracted amino acid embeddings from [UniProt](https://www.uniprot.org/help/embeddings) (Converted to numpy array)
* Extracted protein sequence descriptors using [Protr](https://cran.r-project.org/web/packages/protr/vignettes/protr.html) R library
* Extracted protein PSSM using [Protr](https://cran.r-project.org/web/packages/protr/vignettes/protr.html) R library (Converted to numpy arrays)
* Extracted contact maps from protein 3D structures using this [nanoHUB tool](https://nanohub.org/resources/contactmaps) (Converted to numpy arrays). These were then used to create our structural embeddings
* Extracted amino acids descriptors from protein sequences using [Peptides](https://www.rdocumentation.org/packages/Peptides/versions/2.4.4) R library (Converted to numpy arrays)
* One-hot encoded all those molecular functions
* Protein Sequence UniProt embeddings each entry given a column
* Used PCA to reduce Tripeptide Descriptors from **8000** to **4813**
* Removed **20** entries for missing protein sequence descriptors. Dataset size after removal: **11202 Proteins**
* Decided to simplify problem from multi-label to one-class classification. The molecular function we would be trying to predict would be "DNA Binding" as it was the most prevalent
* Used [RFECV](https://scikit-learn.org/stable/modules/generated/sklearn.feature_selection.RFECV.html) to reduce the protein sequence descriptors from **7757** to **144**.
               
                