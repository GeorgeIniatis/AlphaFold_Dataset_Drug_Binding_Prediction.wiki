## What Are Proteins & AlphaFold Breakthrough
Proteins are large complex molecules that are essential to every biological process in every living thing. They help with digestion, blood-circulation, muscle movement, provide structures, and defend our bodies from diseases. They are made from a combination of amino acids and the interactions between these chains of amino acids make the protein fold. Each amino acids sequence usually maps 1-to-1 to a 3D structure and that 3D structure defines what the protein does and how it works. If a protein is misfolded it can lead to diseases such as Alzheimer's and Parkinson's. There are 10^300 ways to fold a protein given its amino acids sequence, an almost impossible to solve problem known as the "Protein Folding Problem", a problem that scientists around the world have been trying to solve for the past 50 years, a problem that natures solves in milliseconds inside our own bodies daily effortlessly, and is also known as the Levinthal’s paradox. 

We are aware of 200 million proteins and the number keeps increasing but we only know the exact 3D shape of a very small minority of these, roughly 170,000. Manually mapping these proteins using state of the art methods such as X-Ray crystalography (X-Ray crystalography costs 120,000 and takes 1 year), and nuclear magnetic resonance is costly (How costly?), time-consuming (How time-consuming?), and rely on extensive trial and error, making them extremely inefficient. Naturally scientists around the world wanted to create a system that would be able to predict a protein's 3D structure just by its amino acids makeup. This is what DeepMind solved through the creation of an AI system called AlphaFold trained on the known sequences and structures of the manually mapped out proteins. AlphaFold achieved a median global distance test (GDT) score of 92.4 at CASP14, the global competition about the prediction of correct proteins structures by using its amino acids makeup, essentially achieving similiar performance, if not better in some cases, to that of a researcher painstaking manually mapping out a protein. AlphaFold was recognised as the solution to the challenge set out by CASP (**Could be removed**).

This breakthrough allowed DeepMind to release protein structure predictions for almost all of proteins known to science. An astonishing accomplishment that can potentially help us understand diseases faster and more efficiently and develop better drugs to fight them, create enzymes to breakdown industrial waste in the oceans and even capture carbon from the earth's athmosphere.

**Section about protein drug binding could go here**

### References
* [DeepMind solves protein folding | AlphaFold 2](https://www.youtube.com/watch?v=W7wJDJ56c88&ab_channel=LexFridman)
* [Protein folding explained](https://www.youtube.com/watch?v=KpedmJdrTpY&ab_channel=DeepMind)
* [AlphaFold: a solution to a 50-year-old grand challenge in biology](https://www.deepmind.com/blog/alphafold-a-solution-to-a-50-year-old-grand-challenge-in-biology)

## Drug Binding
Given that both proteins and drugs are chemically active molecules in the bloodstream it would make sense that they would interact in some way. That interaction usually takes the form of an every changing, benign and reversible binding where both molecules move through the bloodstream interlocked together. The vast majority of drugs administered take this into account and make use of this process. A protein bound drug is usually too big to pass through a biological membrane and therefore only the drug that is unbound, that is free and usually in equilibrium with the bound drug, can pass through and produce the desided pharmacological effect. Consequently, the degree of how much a drug binds to a protein can enhance or diminish the drug's effectiveness and performance and as a rule of thumb drugs that are minimally protein bound tend to penetrate tissue better and are excreted much faster from the body rather than those that are highly bound. In constrast, drugs that are highly protein bound, usually meaning that the protein binding is so impactful that you have to pay attention to it, tend to last much longer as the protein acts as a drug 'depot' that slowly releases the drug into the bloodstream, again keeping the bound and free drug in equilibrium.

Sudden changes in protein binding, usually caused when multiple drugs are being used together or in quick succession of one another and one of the drugs is more highly bound that the others, that instantaneously change the level of free drug concentration in one's bloodstream is frequently reported as a cause of adverse drug reactions. (**Is this needed?**)

### Influencing Factors of Protein Binding to Use
* The more lipophilic, the ability to dissolve in fats, the higher protein binding we can usually expect, although this is not the case for all drugs.
* Protein binding sites can attract specific drug families.
* Generally speaking transports proteins have a higher possibility of binding not only drugs but also other molecules.

### Influencing Factors of Protein Binding to Mention
* ph Level
* Protein Level
* Number of available protein binding sites: There are a finite number of proteins and corresponding binding sites. If a lot of drugs are competing for these sites then the ones more highly bound will displace those that are less so. As mentioned this can be dangerous, rapidly increase the amount of free drug in the bloodstream.
* Temperature

### References
* [Protein binding: what does it mean?](https://pubmed.ncbi.nlm.nih.gov/2669380/)
* [Protein binding of drugs](https://derangedphysiology.com/main/cicm-primary-exam/required-reading/pharmacokinetics/Chapter%20334/protein-binding-drugs)
* [Drug Protein Binding](https://www.sciencedirect.com/topics/pharmacology-toxicology-and-pharmaceutical-science/protein-binding)

## Project Introduction & Objectives

To simplify the problem we have decided to treat it as binary, a drug can bind itself to a protein or not, even though as mentioned the reality is much more complicated and nuanced than that, as anything dealing with the human body. A drug can be highly bound to a particular protein and less so to another but in the context of this project we would still consider the drug to binding to both proteins. This was chosen to simplify the problem we would be trying to solve as we felt trying to predict how much a drug binds to a particular protein would add uneccesary complexity that would be unproductive for the project. This however, could be the subject of future work that could build upon the findings of this project if deemed successful.

This project aims to use all the predicted proteins' structures inside the human body to try an create a system that can predict whether a particular protein and a drug bind together or not.

**Why is the ability to predict whether a particular protein and a drug bind together important?**

**Why is a system neeed? Is manual verification expensive,time-consuming and inneficient?**

## Nature Of The Problem

Multiple past QSAR studies discussing drug binding focussed on the deactivation of just a single protein that they deemed important enough and oftentimes they would not even take into account the protein's information, purely focus on the drug molecules and their descriptors. However, this is not what we aimed to do in this study. Our aim was to create a general protein-drug binding prediction approach, meaning testing multiple proteins against many different drugs, which meant taking into account the protein information to make our predictions.

We need to find common patterns between proteins that bind to the same drug

## Central Dogma of Molecular Biology

Cells synthesise proteins by using DNA segments. These DNA segments that encode a particular protein are called genes. Genes are then converted into mRNA through a process called transcription and finally into a protein by a process called translation.

Obviously this is an oversimplication of the whole process but nevertheless still a good overview to make things clearer.

DNA copies itself. This is called replication
DNA -> mRNA transcription
RNA -> Protein translation

DNA -> mRNA -> Proteins

## [Jumper et al. (Highly accurate protein structure prediction with AlphaFold)](https://www.nature.com/articles/s41586-021-03819-2)

Proteins are essential to all living beings and understanding their structure can help us understand their function. Even though roughly 100,000 of these proteins have been painstakingly mapped out around the world, they represent just but a small fraction of the billions of known protein sequences known to science. These manual methods are expensive, time-consuming and require state of the art equipment making them extremenly inefficient. An accurate computational approach was needed to overcome these problems. This approach would involve a system that could predict a protein's 3D structure just by looking at its amino acids sequence, a challenge known as the "Protein Folding Problem" that had been an open research question for the past 50 years.

DeepMind's AlphaFold AI system provided the first highly accurate and novel computational solution to this problem. It should be mentioned that when we talk about AlphaFold here we mean the latest version of the system, AlphaFold2. This was demonstrated at the 14th Critical Assessment of protein Structure Prediction (CASP14), where AlphaFold not only outperformed all the other entries in the competition but also achieved accuracy similar to that of experimental methods. CASP is organised every two years and uses recently discovered protein 3D structures as a blind test for the prediction system submitted. It serves as the gold-standard assessment for the prediction accuracy of protein structures.

Discussing AlphaFold in detail is out of the scope of this project but we should mention that it is an incredibly complex state of the art system that directly predicts the 3D coordinates of all heavy atoms for a given protein just by using its amino acids sequence. We will not pretent that we understand completely how it works under the hood, but, what we call appreciate is its achievement and significance to the scientific community and the world as a whole. 

## [Tunyasuvunakool et al. (Highly accurate protein structure prediction for the human proteome)](https://www.nature.com/articles/s41586-021-03828-1)

The mapping out of previously unknown human protein structure can provide us with extremely useful information, allowing science to not only better understand biological processes but also create better targeted, and therefore more effective, interventions. However, after decades of work only 35% of the total number of human proteins have been mapped out, and of that fraction many of them are incomplete, covering only a fragment of the amino acids sequence. This is due to the fact that the experimental mapping out process is very time consuming and includes multiple hurdles that must be overcome, requiring sufficient purified and high quality quantities of the specific protein as well as highly specialised and expensive equipment.

AlphaFold managed to increase that percentage to 98.5%, covering almost the entire human proteome, and includes a confidence score with 58% of the residues, of which 36% of all of them have a very high score, and 58% have a generally correct score. The confidence score called predicted local distance difference test (pLDDT) on a scale of 0 to 100, with 90 being the high accuracy cut off point and 70 being the generally correct cut off point. pLDDT estimates how closely the prediction given by AlphaFold match with that of the experimentally mapped out protein structure based on the local distance difference test Ca. Parts of the human proteome without a confidence score indicate areas of future research, however a fraction of them will be actual failures where an experimentally mapped out protein structure does exist but AlphaFold does not make a comparison using it.

## [Lo et al. (Machine learning in chemoinformatics and drug discovery)](https://www.sciencedirect.com/science/article/pii/S1359644617304695)

Chemoinformatics is a well established discipline, embracing chemistry and computer science as its name suggests, focused on the extraction, processing and extrapolation of useful data from chemical structures.

With the rapid rise of big data worldwide and in every field of science machine learning has become an invaluable and rapidly evolving tool to computer-aided drug discovery contrary to physical mathematical models like quantum chemistry or molecular dynamics simulations. Machine learning models are much more efficient and easily scalable to bigger datasets and they use pattern recognition algorithms to discover mathematical relationships between observed small molecules and extrapolate them to predict physical, chemical and biological properties of novel compounds.

For example we might wish to optimise the chemical structure of a novel drug to improve its biological responses or binding affinity. Fifty years ago this problem would require multiple expensive, labor-internsive and time-consuming cycles of medicinal chemistry synthesis and analysis, but today machine learning techniques could be used to accurately predict, in silico, how specific chemical modifications to the drug could influence its biological behaviour, and then physical experiments could confirm its findings.

### Chemical Descriptors

Chemical descriptors are numerical features extracted from chemical structures that can be 1D, 2D, 3D and 4D

One-dimensional descriptors although very simple to compute or extract do not contain a lot of contextual information on their own. They describe aggregate information such as atom counts, bond counts, fragment counts and molecular weight. As you can imagine multiple chemical structures can both have the same value for a common discriptor making the usage of just a single 1D descriptor close to meaningless. Therefore, they are usually expressed as feature vectors of multiple 1D descriptors or usually used together with descriptors of higher dimensionality.

Two-dimensional descriptors are the most common type found in literature and include molecular profiles, topological indices and 2D autocorrelation descriptors. What differentiates them from 1D descriptors and makes them more useful is something called graph invariance, meaning that descriptor values are not affected by the renumbering of graph nodes.
Commonly used software tools that compute them: Mal, DRAGON

Three-dimensional descriptors extract chemical features and information from 3D coordinate representations and are considered to be the most sensitive to chemical structural differences. They include autocorrelation descriptors, quantum-chemical descriptors, substituent constants and surface:volume descriptors and they are useful in identifying distinct chemical scaffolds with similar binding activies, also known as 'scaffold hops'. However, one of their key limitations is the computational complexity of structure alignments added when performing QSAR analysis.

Four-dimensional descriptors are an extension of 3D descriptors with the additions that at the same time they consider multiple structural confrontations.

### QSAR Modelling Process

The general QSAR supervised modelling process includes the following modular steps:
1. Extract chemical descriptors from chemical structures and label them
2. Perform feature selection to figure out the ones holding the most predictive power and reduce the dimensionality of the feature vector making the training of your models faster
3. Split your dataset into a training and a testing test. These are usually sensitivity, specificity, recall, accuracy and precision. For unbalanced datasets it is usually better to use something like AUC
4. Decide what metrics you are going to use to evaluate the performance of your model
5. Use the selected descriptors and metrics to train and cross-validate your ML model on the training set
6. Test your model's predictive power on the holdout test set
7. Test your model against dummy models. Make sure that your model is better than choosing randomly 
8. Try to make your model more interpretable. How does it reach its decisions? Are the decisions making sense?

**Paper provides really good descriptors of ML models and supervised and unsupervised processes**

## [Shar et al. (Pred-binding: large-scale protein–ligand binding affinity prediction)](https://www.tandfonline.com/doi/full/10.3109/14756366.2016.1144594)

Drug target interactions (DTIs) play a very important role in drug discovery and pharmacology, but currently the experimental determination of these interactions with methods such as fluorescence assays, is limited due to funding and the difficulty of purifying proteins. Unwanted or unexpected DTIs could cause severe side effects, therefore, the creation of a system that can confidently predict whether a drug and a protein bind together, and how much, could be crucial for medicinal chemistry and drug development.

### Models & Outcome
This study trained two in silico machine learning (ML) models, one based on a support vector machine (SVM), and the other on random forest (RF), using 1589 drug molecular descriptors and 1080 protein sequence descriptors of 9948 ligand-protein pairs to predict DTIs quantified by Ki values.

SVM achieved an R2 score of 0.6079 on the test set and the RF a score of 0.6267

### Important Features
* 2D autocorrelations, topological charge indices and 3D-MoRSE descriptors of compounds
* Autocorrelation descriptors, amphilic pseudi-amino acid composition of proteins were found to be the most important for Ki predictions

### Different Approaches
Computational approaches for DTI prediction are divided into two categories, ligand-based and receptor-based approaches. Ligand-based methods are the most widely used and include QSAR and similarity search-based approaches. Receptor-based approach such as reverse docking try to predict the preferred conformation and binding stregnth of a compound to a protein pocket. They are used when the 3D structure of a protein is mapped and large quantities of data are present. However, such methods are not accurate if the 3D structure of a protein is unknown, but this could be overcome with predicted 3D protein structures.

A drug's ability to affect a protein target is related to the drug-target affinity, called Ki value, and is determined by the drug and protein structures. The Ki value is the inhibition constant for a drug to bind to a particular protein under certain experimental conditions. For example, drug binding to a receptor with high Ki would imply low binding affinity and vice versa.

### Datasets

* The ligand and target dataset with known binding affinity was collected from Psychoactive Drug Screening Program Ki Database [(Link)](https://pdsp.unc.edu/databases/kidb.php)
* Some drugs and proteins were removed when descriptors could not be extracted from them
* Repeating Ki values over 70, such as 1000nM and 10000nM that potentially represent censored data, were removed.70 was chosen as the threshold to keep as much data as possible while at the same time removing as much of the censored data.
* The dataset consisted of 9948 ligand-target Ki pairs. 2003 ligands and 209 targets were without redundancy in this dataset and were used as the benchmark

### Descriptors Calculation

Ligand structures were collected from PubChem, DrugBank and ChemSpider databases
Protein sequences were collected from the UniProt database

The drug molecular descriptors were calculated by [DRAGON](http://www.talete.mi.it/products/dragon_description.htm)

The protein sequence descriptors were calculated by [PROFEAT](https://bidd.group/html/prof/manual/manual.htm) **Seems to be inactive**

**All descriptors were prescaled to the range of -1 to 1 while the Ki data were transformed to log2(Ki) for modelling**

**Figure 1 summarises the process**

### Model Validation & Performance Comparison
* Cross-Validation of 5 to optimise parameters
* Training and holdout test set used
* R2 and MSE scores were calculated
* The models were compared using something called an F-test. If an F-test score >0.05 then the difference is not significant and the performance of the two models compared is very similar

### Classification vs Regression

The accuracy of classifiers will be influenced by the threshold used to separate the two classes. For different proteins the definition of a successful binding might vary. Regression models can address these problems.

The quality of any model depends heavily on the representation of the object features, features selection and the application of statistical approaches

### Model Interpretability

SVM generates block box models that do not have the ability to explain, in an understandable manner, the process of how an output was reached.
RF on the other hand provides the relative importance of each feature which can be useful in guiding the computer-aided drug design and assessing drug potential prior to synthesis

## [Wang et al. (Incorporating chemical sub-structures and protein evolutionary information for inferring drug-target interactions)](https://www.nature.com/articles/s41598-020-62891-2#Sec14)

DTIs identification is time-consuming and expensive making it critical to develop in silico models that can supplement the biological experiments.

Position-Speficic Scoring Matrix (PSSM) was used to convert the protein sequence into numerical descriptors containing biological evolutionary information and then the Discrete Cosine Transform (DCT) algorithm was used to extract the hidden features and integrate them with the chemical sub-structures descriptors, fingerprints extracted from PubChem. These features were then passed into a Rotation Forest (RF) model.

"In this method, the frequency of amino acid occurrences at different positions in multiple sequence comparisons is counted, and the conservative regions related to sequence evolution are found according to their probability distribution. Thus, similar parts between different sequences are found to infer their structural and functional similarities. The descriptors extracted by this method can not only reflect the position information of amino acids in the sequence, but also reflect the effects of mutations in amino acid sites during sequence evolution. Specifically, we firstly transform the protein sequence into numerical matrix that carries the information of biological evolution. Secondly, using Discrete Cosine Transform algorithm to extract its feature and combined with the corresponding chemical sub-structures as the feature vector"

The molecular fingerprints of chemical sub-structures can effectively capture the molecular information of drugs. Each molecular sub-structure was mapped to a fingerprint and into a corresponding boolean vector.  If a molecule contains a molecular sub-structure a value of 1 is assigned to the corresponding bit in the vector or a 0 otherwise. Even though this method splits the molecule into individual fragments, it still retains the entire structure of the drug molecule. The drug fingerprints used in this study were derived from PubChem and contain 881 molecular sub-structures, making the drug molecular descriptor used in this study a 881-dimensional vector.

**Figure 1 clearly shows the process**

### Datasets

Used the data of [Yamanishi et al.](https://academic.oup.com/bioinformatics/article/24/13/i232/231871?login=false) [(Actual data)](http://web.kuicr.kyoto-u.ac.jp/supp/yoshi/drugtarget/)

This data was divided into four datasets including Enzymes, Ion Channels, GPCRs and Nuclear Receptors. The Enzymes dataset contains 445 drugs, 664 target proteins, and experimentally verified 2926 pairs of DTIs; The Ion Channels dataset contains 210 drugs, 204 target proteins, and experimentally verified 1476 pairs of DTIs; The GPCRs dataset contains 223 drugs, 95 target proteins, and experimentally verified 635 pairs of DTIs; The Nuclear Receptors dataset contains 54 drugs, 26 target proteins, and experimentally verified 90 pairs of DTIs

5-Fold Cross Validation was used

Accuracy, Sensitivity, Precision and MCC were used as metrics

**Table 2 shows the CV results**

### Comparison With Other Models

Evaluated the model by comparing it to other state of the art models using the same datasets.

Performed hypothesis testing with the null hypothesis being that there is no significant difference between the proposed model an the comparison ones. The returned p-value was 0.044 leading to the rejection of the null hypothesis.

**Table 5 shows the results**

### Case Studies

8/10 top drug-target paris with the highest prediction scores were confirmed by the SuperTarget dataset.
These results indicate that the proposed model can effectively predict the relationship between drugs and targets, providing reliable candidates for biological experiments

**Table 6 shows the results**

## [Xiao et al. (protr/ProtrWeb: R package and web server for generating various numerical representation schemes of protein sequences)](https://pubmed.ncbi.nlm.nih.gov/25619996/)

Structural and physiochemical descriptors calculated from amino acids sequences are widely used in protein-related machine learning research approaches such as the prediction of structural and functional classes and protein-protein interactions. The type of descriptors chosen, the numerical representation that encodes the amino acids sequence, is a critical step and can significantly affect the predictive performance of the models a study is trying to train.

Past web servers and stand-alone programs like PROFEAT and PseAAC trying to calculate these descriptors were often limited in the number of descriptors they were providing, not flexibile and difficult to integrate into the machine learning pipeline.

Protr on the other hand is a thorough package, written in R, that generates various numerical representations of proteins and peptides from amino acid sequences, calculating 8 descriptor groups composed of 22 types of commonly used descriptors that include roughly 22700 descriptor values. The package also allows users to create custom descriptors, calculate similarity scores between pairs of proteins and containso helper functions like loading amino acid sequences from FASTA and PDF files, batch downloading from UniProt, amino acid type sanity check and a few others.

It also provides a user-friendly webpage for people without any programming knowledge, allowing them to calculate the most common descriptors for an amino acids sequence and save them to a CSV file.

**Table 1 shows all the descriptors calculated by Protr **

## [Ong et al. (Efficacy of different protein descriptors in predicting protein functional families)](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-8-300#Tab1)

Six individual descriptor-sets and four combination sets were evaluated

No overwhelmingly favourable choice certain trends were found. The combination-sets tend to give slightly but consistently higher MCC values and thus overall best performance.

Concluded that the currently used descriptor-sets are generally useful and combinations of them, using standard feature selection procedures, may offer enhanced predictive performance.

### Datasets

They were obtained from SwissProt, except for TC8.A which was acquired from the Transport Classification Database (TCDB)

**Table 1 shows all the descriptors tested**

## [Jiang et al. (Drug–target affinity prediction using graph neural network and contact maps)](https://pubs.rsc.org/en/content/articlelanding/2020/ra/d0ra02297g)

Drug-Target Affinity (DTA) predictions, an important step of virtual screening, can quickly provide information about the binding strength of target proteins to drugs, and the introduction of highly accurate deep learning models could speed up drug development and reduce resource consumption. Virtual screening is a common strategy used in computer-aided design and can be split up into structure-based, for proteins with well known structures and site information, and sequence-based, for proteins without any structural information, which is the focus of this paper. 

The complicated structure of proteins and molecules make the creation of accurate representations, the features that will be passed into a ML or DL model, one of the hardest parts of the process. This is an active area of research in it of itself in computer-aided medicine.

The latest sequence-based virtual screening prediciton models are based on DL

DTA prediction can be treated as a binary or a regression problem which trains a model that tries to predict the dissociation constant (Kd), or the inhibition constant (Ki), or the 50% inhibitory concentration (IC50)

Examples of binary models: NRLMF, KronRLS-MKL, SELF-BLM

Examples of regression models: DeepDTA (Created 2 benchmark datasets), WideDTA (An improved version of DeepDTA)

Graph Neural Networks (GNN) have been widely used in various reseach fields to solve different problems. A graph made of nodes and edges, irrespective of its size, is passed as the input to the GNN, providing a flexible format to extract in-depth information.

Proteins contain a large number of atoms making the structure of a graph constructed with the atoms as the nodes very large and the cost of training very high. If the protein residues are used as the graph nodes then the constructed graph would be a long chain linked by peptide bonds, which cannot be regarded as a graph for calculation

### Methods

This paper used the structural infromation of molecules and proteins, creating two different graphs, that were then fed into a Graph Neural Network to obtain their representations. A method called DGraphDTA was then used to concanetate them and make DTA predictions.
The protein graph was constructed by predicting the protein's contact map from its sequence, using a method called Pconsc4. The contact map is a 2D representation, usually a matrix, of a protein's 3D structure and can be passed directly to a GNN as it is an adjacency matrix.

More formally the contact map of a protein sequence with lenth L is a matrix M with L rows and L columns where each element Mij indicates whether the correpsonding residue pair, residue i and residue j, are in contact or not, i.e have a euclidean distance less than a set threshold.

After getting the adjacency matrix of the protein the node features were extracted for further processing. Since the graph was constructed with the residue as the node, the features should be selected around it. All of these properties are shown in **Table 3** 

PSSM seems to be important (Look at **Fig 8**)

Position-Specific Scoring Matrix (PSSM). also known as Position Weight Matrix (PSW) and Position-Specific Weight Matrix (PSWM), is a common representation of motifs, patterns in biological sequences, and therefore proteins. Motifs are represented as a vector of values, often probabilites although different representations can also be found, for every possible residue at each specific position of the sequence.

References for PSSM defintion
* [Encyclopedia of Bioinformatics and Computational Biology](https://www.sciencedirect.com/referencework/9780128114322/encyclopedia-of-bioinformatics-and-computational-biology)
* This paper

**Fig 1 clearly shows the architecture**

**Fig 4 clearly shows the protein processing**

### Model Architecture

3 GCN Layers (Experiments for best model architecture at **Table 5 & 6**)
1 Mean Pooling Layer (Experiment at **Fig 7**)
2 FC Layers

After the convolution of multiple GNN layers the representation of both molecule and protein are effectively extracted. The overall features of the molecule-protein pair are obtained and the final prediction is carried out through 2 FC Layers

**Fig 5**

The protein contact map obtained by the structure prediction method can extract the information of each residue, which is mainly reflected in the relative position and interaction of residue pairs. These interactions can fully describe the spatial structure of proteins through the vectors obtained by GNN

**Table 4 Hyperparameters**

### Datasets

* Davis with Kd values
* KIBA with a combination of Ki,Id and IC50 
**Table 1**

**Performance comparison Tables 8,9,10**

The method proposed by this study has strong robustness and generalisability



## [Torng and Altman (3D deep convolutional neural networks for amino acid environment similarity analysis)](https://link.springer.com/article/10.1186/s12859-017-1702-0)

### Summary

The performance of computational methods used to predict the function of a protein given its structure depends, as expected, on the methods used to represent that structure. Currently most methods rely on manually selected features based on expert knowledge about protein structure, however, these are generic and not optimised for the specific task at hand.

This paper presents a framework that used 3D convolutional neural networks (3DCNN) which automatically extracts task-specific features from the raw atom distribution, driven by supervised labels that define the classification goal. As a pilot study it made use of this framework to analyse local protein microenvironments surrounding the 20 amino acids, and predict the amino acids most compatible with environments within a protein structure. 

The proposed framework achieved a two-fold accuracy increase compared to models that use manually selected features, suggesting that it is well suited for the analysis of protein microenvironments and potentially useful for other protein structural analyses.

### Background

Protein sites are microenvironments within a protein that have specific structural or functional roles and are defined by their 3D locations and local neighborhoods. A key to protein engineering is the understanding of how the arrangement of amino acids creates structural and functional characteristics within protein sites. The determination of the role of each individual amino acid can help modify protein functions, with methods such as site-directed mutagenesis that alter the functional properties of a targeted protein, without the need for experimental mutation analysis which are time-consuming and labour-intensive.

The increase in protein structural data now allows for data-driven approaches, however, an important aspect of these approaches is deciding how to efficiently represent protein structural information. A good representation that captures almost most of the important features will lead to a highly-predictive machine learning model while a poor one will most likely lead to a noisy distribution with no underlying patterns discovered by the model.

### Manually Selected Features

Features based on protein stability and chemical composition such as residue type, mobility, polarity and sequence conservation. These are useful in describing the neighborhood of catalytic residues.

The FEATURE program represents protein microenvironments using 80 physiochemical properties. The properties range from low-level type such as atom type or the presence of residues to higher-level features such as secondary structure, hydrophobicity and solven accessibility. 

Time-consuming

Labour-intensive

Not optimal

Each biological question depends on a different set of protein properties and no single set can encode all the critical information for all questions.
FEATURE calculates both discrete and continuous features  which can be challenging for ML algorithms

### Using DL-Extracted Features

Protein microenvrionments are represented as four atom channels in 20 A box around a central location within a protein microenvironment
The algorithm can discover arbitraty features that are most useful for solving the problem at hand.

**This process seems a bit too complicated for my project. Could be worth revisiting at a later stage.**

## [Gligorijević et al. (Structure-based protein function prediction using graph convolutional networks)](https://www.nature.com/articles/s41467-021-23303-9)

### Summary

Graph Convolutional Network called DeepFRI that predicts the function of proteins by using sequence features extracted by a protein language model and protein structures. It outperforms leading sequence-based CNN, scales to current sequence repositories, has de-noising abilities and its performance drops only slightly when experimental protein structures are replaced by protein models.

Its high performance was confirmed by annotating structures from the PDF and SWISS-MODEL.

The model has a two-stage architecture that uses as inputs the protein structure and a pre-trained amino acid sequence. 
The pre-trained amino acid sequence is derived from a task-agnostic language model. Such models have been shown in the past to increase classification performance in natural language processing and biological problems.

**Results & Methods sections for model info**

### 3D CNN vs GCN

3D CNNs used to extract features from protein structure demonstrated the usefulness of these features, the storing and processing of high resolution 3D structures is not memory efficient as most 3D space is empty. In contrast, GCNs, overcome these drawbacks by generalising convolutional operations on mow efficient graph-like molecular representations, having shown vast success to problems such as the prediction of biochemical activity of drugs and the prediction of interfaces between pairs of proteins.

### Model

The language model is used for extracting residue-level features from PDB sequences
The GCN models used deep architecture to propagate the residue-level features between residues and construct the final protein-level feature representation

The residue-level features constructed from sequences together with contact maps (Different thresholds were tested but they went with <10A) were used as the input to the GCN.

3 Layers of MultiGraphConv or GAT often resulted in the best performance

The GCN protein representation is obtained by concatenating features from all layers into a single feature matrix and is subsequently fed into two fully connected layers to produce the final protein function prediction.

This architecture leads to the main advantage of this method as it convolves features over residues that are distant in the primary sequence but close to each other in the 3D space without having to learn these functional relevant proximities from the data. Such an operation, implemented here using GCN leads to better protein feature representation and ultimately to more accurate function predictions.

**Fig 1 Shows the architecture**

### Discussion

Model described uses both amino acid sequences and contact map representation of 3D structures




### Other Notes
Some functional protein regions are disordered.

Agrees that manually-engineered features from text, amino acid sequence, biological networks, and protein structure are difficult to obtain for proteins with limited information.

Methods discussed applicable to unknown/new proteins with limited network data.
