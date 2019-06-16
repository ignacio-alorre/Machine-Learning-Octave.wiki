### Problem Formulation

We have the following samples, so we need to find the line to project the data to have one dimensional data.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pc1.png" alt="PC1" width="600"/>

We can see the length of the blue segment is rather small. So what PCA tries is to find a Red Line onto which to project the data, that minimizes the sum of squares of this blue segments (the projection error).

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pc2.png" alt="PC2" width="600"/>

### PCA is not Linear Regression

We can see in the left plot (Linear Regression) we try to predict y based on the value of x1. We draw the blue lines vertically. However in the PCA, the blue lines are the orthogonal distance to the red line.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pc3.png" alt="PC3" width="600"/>

### Data Preprocessing

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pc4.png" alt="PC4" width="600"/>

### What does PCA need to compute?

We need to compute the vectors u1, u2… and also the values for z1, z2…

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pc5.png" alt="PC5" width="600"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pc6.png" alt="PC6" width="600"/>

Sigma will be the covariance matrix, which will be a nxn matrix.
Svd: Singular Value Decomposition. This function is equivalent to eig(), but more numerically stable.

The output of the function svd are three matrices: U, S and V.

**Note:** U Matrix, will be a nxn matrix which will content the u1, u2… vectors. In case we want to reduce the data from n-dimensions to k-dimensions, we need to pick just the k first vectors (columns) of the U matrix.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pc7.png" alt="PC7" width="600"/>

Now to get the vector z, the other element we need to compute.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pc8.png" alt="PC8" width="600"/>

### 
Principal Component Analysis (PCA) algorithm summary

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pc9.png" alt="PC9" width="600"/>