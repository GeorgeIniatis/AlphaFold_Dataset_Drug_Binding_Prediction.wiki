## Process
* Downloaded the human proteins from [AlphaFold](https://alphafold.ebi.ac.uk/download) (UP000005640) - **23391 Proteins**
* Retrieved all the protein accession numbers and sequences, and added them to the csv file
* Using these accession numbers [PubChem API Calls](https://pubchemdocs.ncbi.nlm.nih.gov/pug-rest) were made to retrieve the protein's name
* Removed those not found and any duplicates (Kept only F1 from AlphaFold). Left with **19966 Proteins**
* For each protein left [PubChem API Calls](https://pubchemdocs.ncbi.nlm.nih.gov/pug-rest) were used to retrieve their drug interactions. Max number of interactions per protein were set to 100
* Drug Target Interactions: **192630** , Unique Proteins: **3895**, Unique Drugs: **107145** (After removing DTIs with NaN Drug_CID)
* Extracted all drug descriptors from PubChem for each unique drug
* Extracted protein sequence embeddings from [UniProt](https://www.uniprot.org/help/embeddings) for each unique protein
* Extracted molecular function keywords using [UniProt API Calls](https://www.uniprot.org/help/programmatic_access) for each unique protein
* Extracted protein sequence descriptors using [Protr](https://cran.r-project.org/web/packages/protr/vignettes/protr.html) R library
* Extracted contact maps from protein 3D structures using this [nanoHUB tool](https://nanohub.org/resources/contactmaps) (Converted to numpy arrays)
* Extracted amino acids descriptors from protein sequences using [Peptides](https://www.rdocumentation.org/packages/Peptides/versions/2.4.4) R library (Converted to numpy arrays)
* Extracted protein PSSM using [Protr](https://cran.r-project.org/web/packages/protr/vignettes/protr.html) R library (Converted to numpy arrays)
* Extracted amino acid emebeddings from [UniProt](https://www.uniprot.org/help/embeddings) (Converted to numpy array)
* Removed 27,725 entries for missing descriptors either drug or protein ones. Dataset site after removal: **164875**
   * Binding DTIs: **120764**
   * Non-Binding DTIs: **44111**
   * Class imbalance roughly 3:1
   * DTIs with Protein Molecular Functions: **150702**
* Drug Molecular Fingerprints converted to binary, prefix and padding removed, and each given a column
* Protein Molecular Functions one-hot encoding
* Protein Sequence UniProt embeddings each entry given a column
* Used PCA to reduce Tripeptide Descriptors from 8000 to 2625
* Optimised dataframe memory usage from 11.54Gbs to 5.46Gbs
* Used RFECV on a sample of 10000 entries from the training set to reduce the features from **6607** to **1045**. Only 1 molecular function was selected by feature selection and we decided to outright remove to reduce complexity. Therefore, we were left with **1044** features.
* PCA and TSNE plots 
* Baseline models with the selected drug descriptors and protein sequence descriptors. Optimised using [BayesSearchCV](https://scikit-optimize.github.io/stable/modules/generated/skopt.BayesSearchCV.html)

## Drug Descriptors Extracted

MolecularFormula | Molecular   formula.
-- | --
MolecularWeight | The molecular   weight is the sum of all atomic weights of the constituent atoms in a   compound, measured in g/mol. In the absence of explicit isotope labelling,   averaged natural abundance is assumed. If an atom bears an explicit isotope   label, 100% isotopic purity is assumed at this location.
XLogP | Computationally   generated octanol-water partition coefficient or distribution   coefficient. XLogP is used as a measure of hydrophilicity or   hydrophobicity of a molecule.
ExactMass | The mass of   the most likely isotopic composition for a single molecule, corresponding to   the most intense ion/molecule peak in a mass spectrum.
MonoisotopicMass | The mass of a   molecule, calculated using the mass of the most abundant isotope of each   element.
TPSA | Topological   polar surface area, computed by the algorithm described in the paper by   Ertl et al.
Complexity | The molecular   complexity rating of a compound, computed using the   Bertz/Hendrickson/Ihlenfeldt formula.
Charge | The total (or   net) charge of a molecule.
HBondDonorCount | Number of   hydrogen-bond donors in the structure.
HBondAcceptorCount | Number of   hydrogen-bond acceptors in the structure.
RotatableBondCount | Number of   rotatable bonds.
HeavyAtomCount | Number of   non-hydrogen atoms.
IsotopeAtomCount | Number of   atoms with enriched isotope(s)
AtomStereoCount | Total number   of atoms with tetrahedral (sp3) stereo [e.g., (R)- or (S)-configuration]
DefinedAtomStereoCount | Number of   atoms with defined tetrahedral (sp3) stereo.
UndefinedAtomStereoCount | Number of   atoms with undefined tetrahedral (sp3) stereo.
BondStereoCount | Total number   of bonds with planar (sp2) stereo [e.g., (E)- or (Z)-configuration].
DefinedBondStereoCount | Number of   atoms with defined planar (sp2) stereo.
UndefinedBondStereoCount | Number of   atoms with undefined planar (sp2) stereo.
CovalentUnitCount | Number of   covalently bound units.
Volume3D | Analytic   volume of the first diverse conformer (default conformer) for a compound.
XStericQuadrupole3D | The x   component of the quadrupole moment (Qx) of the first diverse conformer   (default conformer) for a compound.
YStericQuadrupole3D | The y   component of the quadrupole moment (Qy) of the first diverse conformer   (default conformer) for a compound.
ZStericQuadrupole3D | The z   component of the quadrupole moment (Qz) of the first diverse conformer   (default conformer) for a compound.
FeatureCount3D | Total number   of 3D features (the sum of FeatureAcceptorCount3D, FeatureDonorCount3D,   FeatureAnionCount3D, FeatureCationCount3D, FeatureRingCount3D and   FeatureHydrophobeCount3D)
FeatureAcceptorCount3D | Number of   hydrogen-bond acceptors of a conformer.
FeatureDonorCount3D | Number of   hydrogen-bond donors of a conformer.
FeatureAnionCount3D | Number of   anionic centers (at pH 7) of a conformer.
FeatureCationCount3D | Number of   cationic centers (at pH 7) of a conformer.
FeatureRingCount3D | Number of   rings of a conformer.
FeatureHydrophobeCount3D | Number of   hydrophobes of a conformer.
ConformerModelRMSD3D | Conformer   sampling RMSD in Å.
EffectiveRotorCount3D | Total number   of 3D features (the sum of FeatureAcceptorCount3D, FeatureDonorCount3D,   FeatureAnionCount3D, FeatureCationCount3D, FeatureRingCount3D and   FeatureHydrophobeCount3D)
ConformerCount3D | The number of   conformers in the conformer model for a compound.
Fingerprint2D | Base64-encoded   PubChem Substructure Fingerprint of a molecule.

## Protein Sequence Descriptors Extracted

Descriptor groups | Descriptor
-- | --
Amino acid composition | Amino acid composition
  | Dipeptide composition
  | Tripeptide composition
  | Normalized Moreau-Broto
Autocorrelation | Moran
  | Geary
  | Composition
CTD | Transition
  | Distribution
Conjoint Triad | Conjoint Triad
Quasi-sequence-order | Sequence-order-coupling number
  | Quasi-sequence-order descriptors
Pseudo-amino acid composition | Type I
  | Type II

## Problems Encountered
* Some proteins had binding information about hundreds/thousands of drugs that would cause us to run out of memory or the operation to be timed out when loading up the json file. 
   * Solved using a python library called [ijson](https://github.com/ICRAR/ijson) which iteratively parses through the json instead of loading everything into memory
   * Introduced a max_number_of_interactions per protein which was set arbitrarily at 100