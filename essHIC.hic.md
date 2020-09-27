```python
essHIC.hic(datafile,from_pairs=True)
```

The **hic** class provides a wrapper for an HiC matrix which also contains its metadata. It can also perform some operations on the matrix, such as normalization and cleaning, and compute its spectrum.

It relies on the name format adopted by **make_hic** and the metadata.txt and chromosomes.txt files it generates to automatically extract metadata about the matrix. 

---

## **Parameters:**

<dl>
<dt>datafile: string</dt>
  <dd>Name of the binary file which contains the hic matrix.</dd>
  
<dt>from_pairs: bool, default=True</dt>
  <dd>If *True*, it will read the matrix from a binary file containing the indexes of the bins and their value.</dd>
</dl>

## **Attributes:**

<dl>
<dt>matrix: numpy.ndarray</dt>
<dd>the HiC matrix.</dd>
<dt>indir: string</dt>
<dd>the root directory of the data, which should contain all metadata files.</dd>
<dt>refname: string</dt>
<dd>reference name of the experiment of the HiC matrix.</dd>
<dt>norm: string</dt>
<dd>kind of normalizationg applied to the matrix.<dd>
<dt>chromo: integer</dt>
<dd>number of the chromosome of the matrix.</dd>
<dt>res: string</dt>
<dd>resolution of the matrix.</dd>
<dt>length: integer</dt>
<dd>size of the matrix at the chosen resolution.</dd>
<dt>eig: numpy.ndarray</dt>
<dd>array of floats containing the computed eigenvalues of the matrix</dd>
<dt>eigv: numpy.ndarray</dt>
<dd>array of floats containing the normalized eigenvectors of the matrix.</dd>
</dl>

---

<br>

## **Methods**

method | function
-------|----------
**resize**| computes a lower resolution version of the matrix.
**decay_norm**| computes the decay normalization of the matrix.
**clean**| remove empty rows and columns from the matrix.
**vc_norm**| applies the vanilla coverage normalization to the matrix.
**vcsqrt_norm**| applies the square root vanilla coverage normalization to the matrix.
**pearson**| computes a matrix of the correlation coefficients between rows of the matrix.
**laplacian**| computes laplacian of the matrix.
**reduce**| computes the essential matrix.
**get_spectrum**| computes the spectrum of the matrix.
**norm_spectrum**| applies normalizations to the spectrum.
**print_matrix**| prints the matrix to a binary file.
**plot**| plots matrix.
**plot_chromosome**| plots chromosome cartoon.

---

```python
__init__(datafile,from_pairs=True)
```
initialize self.

---

## **resize**

```python
resize(self,res_factor)
```
computes a new matrix at a fraction of the original matrix resolution. Each bin of the new matrix contains the average of the *res_factor* x *res_factor* bins of the original matrix.

### **Parameters:**
<dl>
<dt>res_factor: integer</dt>
<dd>factor by which the resolution is decreased.</dd> 
</dl>

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **decay_norm**

```python
decay_norm(self)
```
computes the decay normalization (or observed vs expected normalization ) of the matrix.

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **clean**

```python
clean(self)
```
removes empty rows and columns from the matrix.

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **vc_norm**

```python
vc_norm(self,res_factor)
```
computes the vanilla coverage normalization of the matrix.

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **vcsqrt_norm**

```python
vcsqrt_norm(self,res_factor)
```
computes the square root vanilla coverage normalization of the matrix.

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **pearson**

```python
pearson(self)
```
computes the matrix of the correlations between the columns of the original HiC matrix, using the pearson correlation factor.

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **laplacian**

```python
laplacian(self)
```
computes the laplacian matrix from the original HiC matrix.

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **reduce**

```python
reduce(self,nvec=10,order='abs',norm=1.):
```
computes the essential matrix from the first *nvec* eigenspaces of the original HiC matrix. The new matrix is given by

<img src="https://render.githubusercontent.com/render/math?math=M_{i,j}^{RED} = \sum_{k} \bar{\lambda_k} v_{i}^{(k)} v_{j}^{(k)}">

where <img src="https://render.githubusercontent.com/render/math?math=\bar{\lambda_k} "> are the normalized eigenvalues of the original matrix.

### **Parameters:**
<dl>
<dt>nvec: integer</dt>
<dd>number of eigenspaces to use; negative to compute whole spectrum.</dd> 
<dt>order:{'abs','sgn'}, default='abs'</dt>
<dd>order of the eigenspaces. 'abs' orders them in decreasing order according to their eigenvalue absolute value, 'sgn' orders them in decreasing order according to their eigenvalue.</dd>
<dt>norm: {'flat','norm','none', float}, default=1.0</dt>
<dd>normalization to apply to the spectrum (see **norm_spectrum**).</dd>
</dl>

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **get_spectrum**

```python
get_spectrum(self,nvec=-1,order='abs')
```
computes the first *nvec* eigenvalues and eigenvector of the HiC matrix, according to the chosen ordering.

### **Parameters:**
<dl>
<dt>nvec: integer</dt>
<dd>number of eigenspaces to compute; negative to compute whole spectrum.</dd>
<dt>order:{'abs','sgn'}, default='abs'
<dd>order of the eigenspaces. 'abs' orders them in decreasing order according to their eigenvalue absolute value, 'sgn' orders them in decreasing order according to their eigenvalue.</dd>
</dl>

### **Returns:**
<dl>
<dt>eig: numpy.ndarray</dt>
<dd>array of the eigenvalues</dd>
<dt>eigv: numpy.ndarray</dt>
<dd>array of the eigenvectors</dd>
</dl>

---

## **norm_spectrum**

```python
norm_spectrum(self,norm=1.0)
```
applies normalization to the computed eigenvalues. There are various normalization modes.

1. *flat:* flattens the spectrum, the values of the eigenvalues become 

<img src="https://render.githubusercontent.com/render/math?math=\qquad\bar{\lambda_k} = \frac{\sign(\lambda_k)}{\sqrt{nvec}}">

2. *norm:* normalizes the computed eigenvalues so that the sum of their squares is 1. 

<img src="https://render.githubusercontent.com/render/math?math=\qquad\bar{\lambda_k} = \frac{\lambda_k}{\sqrt{\sum{\lambda_{k}^2}}}">

3. *none:* does not normalize the spectrum and preserves the original eigenvalues.

4. *float:* if the normalization mode is a number p, it normalizes the eigenvalues so that their <img src="https://render.githubusercontent.com/render/math?math=L^p"> norm is 1.

<img src="https://render.githubusercontent.com/render/math?math=\qquad\bar{\lambda_k} = \frac{\lambda_k}{\big(\sum{\lambda_{k}^p}\big)^{1/p}}">

### **Parameters:**
<dl>
<dt>norm: {'flat','norm','none',float}, default=1.0</dt>
<dd>normalization mode.</dd>
</dl>

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **print_matrix**

```python
print_matrix(self,save)
```
prints the matrix as a binary file containing the indices of non-zero bins and their values.

### **Parameters:**
<dl>
<dt>save: string</dt>
<dd>output file.</dd>
</dl>

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **plot**

```python
plot(self, vmax=2.5, vmin=0.0, cmap='Reds', plotkind='flat', cbar=False, triangle=False)
```
plots a heatmap matrix according to the specifications. There are several plotting modes:

1. *flat*: plots the heatmap of the matrix.
2. *log*: plots the heatmap of the LogNorm of the matrix (see *matplotlib* documentation)
3. *bilog*: plots the SymLogNorm of the matrix (see *matplotlib* documentation) 

### **Parameters:**
<dl>
<dt>vmax: float, default=2.5</dt>
<dd>maximum of the heatmap color range.</dd>
<dt>vmin: float, default=0.0</dt>
<dd>minimum of the heatmap color range.</dd>
<dt>cmap: string, default='Reds'</dt>
<dd>color map to use.</dd>
<dt>plotkind: string, default='flat'</dt>
<dd>plotting mode to use.</dd>
<dt>cbar: bool, default=False</dt>
<dd>if True, plots a color bar next to the heatmap.</dd>
<dt>triangle: bool, default=False</dt>
<dd>if True, only plots the lower triangular matrix.</dd>
</dl>

### **Returns:**
<dl>
<dt>none</dt>
</dl>

---

## **plot_chromosome**

```python
plot_chromosome(self,centromere='none',regions='none',bins='none',orientation='horizontal',ticks="none")
```
plots a cartoon of the chromosome next to or below the heatmap. It can be used to display one dimensional information about the genome side by side with the heatmap.

### **Parameters:**
<dl>
<dt>centromere: {'none','auto',float}, default='None'</dt>
<dd>if it is not 'none', it draws the centromere position on the cartoon. If 'auto' it uses human centromeres.</dd>
<dt>regions:{'none',list of dict}, default='none'</dt>
<dd>if not 'none' colors regions according to the color indicated by the dictionary. Each region dictionary in the list must contain the key 'bounds' corresponding to a list of two integers (the boundaries of the region), and the key 'color' which contains a color in the hex format.</dd>
<dt>bins:{'none',list of dict}, default='none'</dt>
<dd>if not 'none' colors each bin indicated according to the chosen color. Each bin dictionary in the list must contain the key 'bins' corresponding to a list of integers (the bins to color), and the key 'color' which contains a color in the hex format.</dd>
<dt>orientation:{'horizontal','vertical'}, default='horizontal'</dt>
<dd>whether the cartoon should be drown in the horizontal orientation or the vertical orientation.</dd>
<dt>ticks:{'none',integer}, default='none'
<dd>set ticks on the cartoon every *ticks* bins.</dd>
</dl>

### **Returns:**
<dl>
<dt>none</dt>
</dl>