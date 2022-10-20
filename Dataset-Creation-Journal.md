## Process
* Downloaded the human proteins from [AlphaFold](https://alphafold.ebi.ac.uk/download) (UP000005640) **23391 Proteins**
* Retrieved all the protein accession numbers and added them to the csv file
* Using these accession number pubchem api calls were made to retrieve the protein's name
* Removed those not found and any duplicates. Left with **19966 Proteins**