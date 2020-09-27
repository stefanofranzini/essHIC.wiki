```python
essHIC.dist(filename,metafile=None)
```

The **dist** class provides methods to analyze distance matrices. You can apply clustering and dimensional reduction techniques to the distance matrix, as well as assay the quality of the classifier by comparing distances between HiC experiments to their known labeling. 

---

## **Parameters:**

<dl>
<dt>filename: string</dt>
  <dd>path of the file containing the distance matrix.</dd>
<dt>metfile: string, default=None<dt>
  <dd>path of the metadata file containing cell type information and a list of the outliers to remove</dd>
</dl>

## **Attributes:**

<dl>
<dt>metafile: string</dt>
<dd>the metadata file containing the cell types of the HiC matrices and a list of outliers.</dd>
<dt>pseudo: numpy ndarray</dt>
<dd>which experiments are pseudo-replicates according to the metadata file.</dd>
<dt>col2lab: dictionary</dt>
<dd>dictionary which turns integer "color" numbers into the corresponding cell type label.</dd>
<dt>lab2col: dictionary</dt>
<dd>dictionary which turns cell type labels into the corresponding integer "color" number.</dd>
<dt>colors: numpy ndarray</dt>
<dd>list of the integer "color" numbers of the experiments, which encode their cell type.</dd>
<dt>mask: numpy ndarray</dt>
<dd>which experiments are being removed from the distance matrix according to the metadata file.</dd>
<dt>dist: numpy masked ndarray</dt>
<dd>masked array which contains the distances between all couples of experiments in the dataset. It masks the outliers according to the metadata file.</dd> 
<dt>mdist: numpy ndarray</dt>
<dd>array which contains distances between all couples of experiments except the outliers given by the metadata file.</dd>
<dt>mcol: numpy ndarray</dt>
<dd>list of the integer "color" numbers of the experiments, except the outliers.</dd>
<dt>mpsd: numpy ndarray</dt>
<dd>list of the pseudo-replicate experiments after removing outliers.</dd>
<dt>dlist: numpy ndarray</dt>
<dd>list of the distances at which the ROC curve has been computed.</dd>
<dt>roc: numpy ndarray</dt>
<dd>ROC curve values.</dd>
<dt>sim_map: numpy ndarray</dt>
<dd>affinity map computed from the distance matrix.</dd>
<dt>MDSrep: numpy ndarray</dt>
<dd>n-dimensional positions of the experiments according to multidimensional scaling embedding.</dt>
<dt>clusters: numpy ndarray</dt>
<dd>list of the clusters labels.</dd>
</dl>

---

<br>

## **Methods**

method | function
-------|----------
**print_dist**| prints the distance to a file.
**order**| orders experiments according to their cell type.
**get_cmap**| builds a matrix which is one when two experiments have the same cell-type and zero otherwise.
**get_roc_area**| returns the area under the ROC curve.
**get_roc**| computes the ROC curve.
**get_gauss_sim**| computes a affity matrix from the distances using a gaussian kernel.
**MDS** | computes the multidimensional scaling embedding of the distance matrix.
**spec_clustering** | computes clusters using spectral clustering.
**hier_clustering** | computes hierarchical clustering.
**get_dunn_score** | computes dunn score.
**get_quality_score**| computes the quality score.
**get_purity_score**| computes the purity score.
**plot** | plots the distance matrix.
**plot_masked**| plots the masked distance matrix.
**plot_squares**| plots colored squares over the distance matrix to point out experiments with the same cell-type.
**plot_similarity**| plots the affinity matrix.
**plot_roc**| plots ROC curve.
**show_hist**| plots and dispays a histogram of the distribution of the distances. Same cell type, different cell type, and pseudoreplicate experiments are colored differently.
**show_MDS**| plots and displays the MDS embedding of the matrix.
**show_clusters**| plots and displays a cartoon of the clusters.
**show_dendrogram**| plots and displays a dendrogram of the clusters.