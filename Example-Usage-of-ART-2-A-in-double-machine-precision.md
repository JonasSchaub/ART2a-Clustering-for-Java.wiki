## Example Usage of ART 2-A clustering in double machine precision 
To illustrate the library, an example of using clustering with double machine precision is presented below.
<br></br>
ART stands for adaptive resonance theory and represents a family of neural models. ART -2A is a special form of ART that enables rapid convergence in clustering.  ART is able to adapt to changing environments. For clustering, this means that after each assignment of an input to a cluster, the model adapts the cluster to the new input. 
<br></br>
// Import bit fingerprints from text file to store them in a data matrix.
<br></br>
<code>double[][] tmpImportDoubleDataMatrix = FileUtil.importDoubleDataMatrixFromTextFile("\\path\\to\\Bit_Fingerprints.txt", ',');
// Initialisation of an ART 2-A clustering in double machine precision. During initialisation, a data matrix, the number of maximum epochs and the vigilance parameter are passed.
 Art2aFDoubleClustering tmpDoubleArt2aClustering = new Art2aDoubleClustering(tmpImportDoubleDataMatrix, 10, 0.5f)
// start clustering process. A Boolean is passed as a parameter, for the export of clustering results additionally in text files. For true = export //False= no export.
IArt2aClusteringResult tmpStartClustering = tmpDoubleArt2aClustering.getClusterResult(false);
// Printing some clustering results
System.out.printl("Vigilance parameter: "+ tmpStartClustering.getVigilanceParameter());
System.out.println("Number of detected clusters: " + tmpStartClustering.getNumberOfDetectedClusters());
System.out.println("Number of epochs: " + tmpStartClustering.getNumberOfEpochs()); </code>

Output:
<br></br>
Vigilance parameter: 0.5
<br></br>
Number of detected clusters: 6
<br></br>
Number of epochs: 2