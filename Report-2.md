* Read through more academic papers and the central dogma of molecular biology
   * Found a tool called **Protr **(Unfortunately an R library) that calculates lots of descriptors from protein sequences
   * Found a suitable approach to process protein 3D structures and get a representation. Utilises contact maps and individual residue features that are then fed into a Graph Convolutional Network
   * Found a Python library called **BioPython **that can calculate the protein contact map and position-specific scoring matrix
   * Found another R library called **aaDecriptors **that calculates 66 descriptors for each individual amino acid in a sequence) 
* Questions/Topics to discuss
   * Should I continue the Lit Review to try and find some pocket finder tools or move on to the dataset creation and revisit the pocket finding stuff at a later stage?
   * Dataset creation. Should we include other features like protein and drug jobs?
   * Position-specific scoring matrix (PSSM). This is something that could be added to the individual residue features according to one of the papers