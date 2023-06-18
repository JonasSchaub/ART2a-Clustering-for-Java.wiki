## Example Usage of ART 2-A clustering in single machine precision 
To illustrate the library, an example of using clustering with single machine precision is presented below.
<br></br>
ART stands for adaptive resonance theory and represents a family of neural models. ART -2A is a special form of ART that enables rapid convergence in clustering.  ART is able to adapt to changing environments. For clustering, this means that after each assignment of an input to a cluster, the model adapts the cluster to the new input. 
<br></br>
<code> float[][] tmpTestDataMatrix = FileUtil.importFloatDataMatrixFromTextFile(
&nbsp;&nbsp;&nbsp;&nbsp;"src/test/resources/de/unijena/cheminf/clustering/art2a/Bit_Fingerprints.txt", ',');
        ExecutorService tmpExecutorService = Executors.newFixedThreadPool(9); // number of tasks
        List<Art2aClusteringTask> tmpClusteringTask = new LinkedList<>();
        for (float tmpVigilanceParameter = 0.1f; tmpVigilanceParameter < 1.0f; tmpVigilanceParameter += 0.1f) {
&nbsp;&nbsp;&nbsp;&nbsp;Art2aClusteringTask tmpART2aFloatClusteringTask = new Art2aClusteringTask(tmpVigilanceParameter,
&nbsp;&nbsp;&nbsp;&nbsp;tmpTestDataMatrix, 100,true);
&nbsp;&nbsp;&nbsp;&nbsp;tmpClusteringTask.add(tmpART2aFloatClusteringTask);
        } 
List<Future<IArt2aClusteringResult>> tmpFuturesList;
tmpFuturesList = tmpExecutorService.invokeAll(tmpClusteringTask);
for (Future<IArt2aClusteringResult> tmpFuture : tmpFuturesList) {
&nbsp;&nbsp;&nbsp;&nbsp;IArt2aClusteringResult tmpClusteringResult =  tmpFuture.get();
&nbsp;&nbsp;&nbsp;&nbsp;System.out.println("Vigilance parameter: " + tmpClusteringResult.getVigilanceParameter());
&nbsp;&nbsp;&nbsp;&nbsp;System.out.println("Number of detected clusters: " + tmpClusteringResult.getNumberOfDetectedClusters());
&nbsp;&nbsp;&nbsp;&nbsp;System.out.println("Get cluster indices in cluster 0: " + tmpClusteringResult.getClusterIndices(2));
&nbsp;&nbsp;&nbsp;&nbsp;System.out.println("Get cluster representatives for cluster 0: " +tmpClusteringResult.getClusterRepresentatives(2));</code>

<br></br>
Output:
Vigilance parameter: 0.1
Number of detected clusters: 6
Get cluster indices in cluster 0: {4, 6, 7, 9}
Get cluster representatives for cluster 0: 9 
<br></br>
Vigilance parameter: 0.2
Number of detected clusters: 6
Get cluster indices in cluster 0: {4, 6, 7, 9}
Get cluster representatives for cluster 0: 9 
<br></br>
Vigilance parameter: 0.3
Number of detected clusters: 6
Get cluster indices in cluster 0: {4, 6, 7, 9}
Get cluster representatives for cluster 0: 9 
<br></br>
Vigilance parameter: 0.4
Number of detected clusters: 8
Get cluster indices in cluster 0: {6, 9}
Get cluster representatives for cluster 0: 9 
<br></br>
Vigilance parameter: 0.5
Number of detected clusters: 
Get cluster indices in cluster 0: {9}
Get cluster representatives for cluster 0: 9 
<br></br>
Vigilance parameter: 0.6
Number of detected clusters: 10
Get cluster indices in cluster 0: {9}
Get cluster representatives for cluster 0: 9 
<br></br>
Vigilance parameter: 0.7
Number of detected clusters: 10
Get cluster indices in cluster 0: {9}
Get cluster representatives for cluster 0: 9 
<br></br>
Vigilance parameter: 0.8
Number of detected clusters: 10
Get cluster indices in cluster 0: {9}
Get cluster representatives for cluster 0: 9 
<br></br>
Vigilance parameter: 0.9
Number of detected clusters: 10
Get cluster indices in cluster 0: {9}
Get cluster representatives for cluster 0: 9 
