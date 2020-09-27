```python
essHIC.ess(indir,norm,chromo,res,masked=[])
```

The **ess** class provides methods to compare each couple of HiC maps in the dataset and compute the *essential distance* matrix.

---

## **Parameters:**

<dl>
<dt>indir: string</dt>
<dd>path to the directory that contains all experiments.</dd>
<dt>norm: string</dt>
<dd>normalization of the HiC matrices to compare.</dd>
<dt>chromo: integer</dt>
<dd>number of the chromosome to compare</dd>
<dt>res: string</dt>
<dd>resolution of the HiC matrices to compare.<dd>
</dl>

## **Attributes:**

<dl>
<dt>input_path: string</dt>
<dd>path of the directory containing the experiments.</dd>
<dt>norm: string</dt>
<dd>normalization of the HiC matrices to compare.</dd>
<dt>chromo: integer</dt>
<dd>chromosome of the HiC matrices to compare.</dd>
<dt>res: string</dt>
<dd>resolution of the HiC matrices to compare.</dd>
<dt>filelist: list of strings</dt>
<dd>list of paths of the matrices to compare.</dd>
<dt>nmatrix: integer</dt>
<dd>number of matrices to compare.</dd>
<dt>max_nvec: integer</dt>
<dd>number of eigenspaces to compute for each HiC matrix</dd>
<dt>eig: dictionary of numpy ndarray</dt>
<dd>dictionary of the eigenvalues of each experiment. The keys are the names of the experiments</dd>
<dt>eigv: dictionary of numpy ndarray</dt>
<dd>dictionary of the eigenvectors of each experiment. The keys are the names of the experiments</dd>
<dt>banned: dictionary of numpy ndarray</dt>
<dd>dictionary of the indices of the empty columns of each experiment. The keys are the names of the experiments</dd>
<dt>significant: dictionary of numpy ndarray</dt>
<dd>of the significant eigenspaces for each experiment. The keys are the names of the experiments.</dd>
<dt>
</dl>

---

<br>

## **Methods**

method | function
-------|----------
**get_spectra**| computes spectra of all experiments.
**get_pseudo_spectra**| computes spectra of all experiments and pseudo-replicate experiments.
**test_random**| tests which eigenvectors are not significant.
**get_essential_distance**| computes the essential distance matrix.

---

```python
__init__(indir,norm,chromo,res,masked=[])
```
initialize self.

---

## **get_spectra**

```python
get_spectra(self,nvec)
```

computes the spectrum of each experiment, up to *nvec* eigenspaces.

### **Parameters:**
<dl>
<dt>nvec: integer</dt>
<dd>number of eigenvectors and eigenvalues to compute for each experiment.</dd> 
</dl>

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **get_pseudo_spectra**

```python
get_pseudo_spectra(self,nvec,npseudo=-1,from_norm='nrm')
```
computes the spectra of the experiments and of pseudo-replicates obtained from them up to *nvec* eigenspaces. It also writes a pseudo metadata file.

### **Parameters:**
<dl>
<dt>nvec: integer</dt>
<dd>number of eigenvectors and eigenvalues to compute for each experiment.</dd>
<dt>npseudo: integer, default=-1</dt>
<dd>number of pseudo-replicates to create. If negative, computes pseudo-replicates until each cell type as the same number of experiments in the dataset.</dd>
<dt>from_norm: string, default='nrm'</dt>
<dd>normalization from which to sample the pseudo replicates.</dd>
</dl>

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **test_random**

```python
test_random(self,pvalue=1)
```
computes which eigenspaces are significant, according to the given p-value.

### **Parameters:**
<dl>
<dt>pvalue: float, default=1</dt>
<dd>p-value below which eigenspaces are significant.</dd> 
</dl>

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **get_essential_distance**

```python
get_essential_distance(self,output,nvec=-1,spectrum='flat')
```
computes and writes a essential distance matrix which contains the distances between all couples of HiC maps in the dataset. 

### **Parameters:**
<dl>
<dt>output: string</dt>
<dd>path of the output file where the essential distance matrix is written.</dd>
<dt>nvec: {'test',integer}, default=-1</dt>
<dd>number of eigenspaces to use to compute the essential distance matrix. If negative, it uses all eigenspaces computed. if test, only uses significant eigenspaces.</dd>
<dt>spectrum: {'flat','norm','none',float}, default=1.:
<dd>normalization of the eigenvalue. See the <b>hic</b> class for more information about the normalizations.</dd>
</dl>

### **Returns:**
<dl>
<dt>none</dt>
</dl>