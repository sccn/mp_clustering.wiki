Finding clusters with Affinity Product Method

After the pre-clustering step (above) is finished, you can cluster STUDY
components based on any combination of measures included in
pre-clustering. The final clustering is performed on the combined
pairwise distance matrix using [Affinity Propagation](http://www.psi.toronto.edu/affinitypropagation/) algorithm.

#### Computing clusters.

Invoke the MP clustering graphic interface by using menu item
<span style="color: brown">Study → Affinity Product clustering → Cluster Components</span> will open the following window.

[[https://github.com/sccn/mp_clustering/blob/master/mpt-gui1.png]]

Here you can specify the number of clusters and control the effect of
equiv. dipole distances in the clustering by setting the 'Relative
dipole weight' parameter. For example, by setting this value to 0.8, the
final dissimilarity matrix will consist of 80% distance dissimilarity
and 20% of other measures combined together.

Please note that the number of returned clusters may slightly (up to 5%)
differ from the number requested in the GUI. Also, currently only
clustering the parent cluster (containing all components) is supported.

An option for the Affinity Clustering algorithm can relegate 'outlier'
components to a separate cluster. Outlier components are defined as
components further than a specified number of standard deviations (3, by
default) from any of the cluster centroids. To turn on this option,
click the lower checkbox on the left. Identified outlier components will
be put into a designated Outliers cluster (Cluster 2).