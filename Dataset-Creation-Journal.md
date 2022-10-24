## Process
* Downloaded the human proteins from [AlphaFold](https://alphafold.ebi.ac.uk/download) (UP000005640) - **23391 Proteins**
* Retrieved all the protein accession numbers and added them to the csv file
* Using these accession numbers [PubChem API Calls](https://pubchemdocs.ncbi.nlm.nih.gov/pug-rest) were made to retrieve the protein's name
* Removed those not found and any duplicates. Left with **19966 Proteins**
* For each protein left [PubChem API Calls](https://pubchemdocs.ncbi.nlm.nih.gov/pug-rest) were used to retrieve their drug interactions. Max number of interactions per protein was set to 100
* Drug Target Interactions: **192696** , Unique Proteins: **3893**, Unique Drugs: **107484**
* Extracted all drug descriptors from PubChem
* Extracted protein sequence embeddings from [UniProt](https://www.uniprot.org/help/embeddings)

## Problems Encountered
* Some proteins had binding information about hundreds/thousands of drugs that would cause us to run out of memory or the operation to be timed out when loading up the json file. 
   * Solved using a python library called [ijson](https://github.com/ICRAR/ijson) which iteratively parses through the json instead of loading everything into memory
   * Introduced a max_number_of_interactions per protein which was set arbitrarily at 100