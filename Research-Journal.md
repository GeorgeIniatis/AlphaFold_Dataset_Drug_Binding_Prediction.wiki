## What Are Proteins & AlphaFold Breakthrough
Proteins are large complex molecules that are essential to every biological process in every living thing. They help the body move oxygen around the body, move our muscles and protect the body from disease. They are made from a combination of amino acids and the interactions between these chains of amino acids make the protein fold. Each amino acids sequence usually maps 1-to-1 to a 3D structure and that 3D structure defines what the protein does and how it works. If a protein is misfoled this can lead to diseases such as Alzheimer's and Parkinson's. There are 10^300 ways to fold a protein given its amino acids sequence, an almost impossible to solve problem known as the "Protein Folding Problem", a problem that scientists around the world have been trying to solve for the past 50 years, a problem that natures solves in milliseconds inside our own bodies daily effortlessly, also known as Levinthal’s paradox. 

We are aware of 200 million proteins and the number keeps increasing but we only know the exact 3D shape of a very small minority of these, roughly 170,000. Manually mapping these proteins using state of the art methods such as X-Ray crystalography (X-Ray crystalography costs 120,000 and takes 1 year), and nuclear magnetic resonance is costly (How costly?), time-consuming (How time-consuming?), and rely on extensive trial and error, making them extremely inefficient. Naturally scientists around the world wanted to create a system that would be able to predict a protein's 3D structure just by its amino acids makeup. This is what DeepMind solved through the creation of an AI system called AlphaFold trained on the known sequences and structures of the manually mapped out proteins. AlphaFold achieved a median global distance test (GDT) score of over 90 at CASP, the global competition about the predcition of correct proteins structures by using its amino acids makeup, essentially achieving similiar performance, if not better in some cases, to that of a researcher painstaking manually mapping out the proteins. AlphaFold was recognised as the solution to the challenge set out by CASP (**Could be removed**).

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

## [Jumper et al. (Highly accurate protein structure prediction with AlphaFold)](https://www.nature.com/articles/s41586-021-03819-2)

Discussing AlphaFold in detail is out of the scope of this project


<!--
### Summary

### Context

### Useful Information

### Contributions

### Related Work

### Methods

### Outcomes

### Conclusions
-->



