### Problem Formulation

We have the following samples, so we need to find the line to project the data to have one dimensional data.

img

We can see the length of the blue segment is rather small. So what PCA tries is to find a Red Line onto which to project the data, that minimizes the sum of squares of this blue segments (the projection error).

img

### PCA is not Linear Regression

We can see in the left plot (Linear Regression) we try to predict y based on the value of x1. We draw the blue lines vertically. However in the PCA, the blue lines are the orthogonal distance to the red line.

img

### Data Preprocessing

img

### What does PCA need to compute?

We need to compute the vectors u1, u2… and also the values for z1, z2…

img

img

Sigma will be the covariance matrix, which will be a nxn matrix.
Svd: Singular Value Decomposition. This function is equivalent to eig(), but more numerically stable.

The output of the function svd are three matrices: U, S and V.

	-U Matrix, will be a nxn matrix which will content the u1, u2… vectors. In case we want to reduce the data from n-dimensions to k-dimensions, we need to pick just the k first vectors (columns) of the U matrix.

img

Now to get the vector z, the other element we need to compute.

img

### 
Principal Component Analysis (PCA) algorithm summary

