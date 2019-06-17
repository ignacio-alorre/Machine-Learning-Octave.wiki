### Reconstruction from compressed representation

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa1.png" alt="PA1" width="600"/>

### How to choose K

Average squared projection error. It tries to minimize the squared distance between x and it's projection onto that lower dimensional surface: 

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa2.png" alt="PA2" width="350"/>

Total variation in the data. Average length (variation) squared of the training examples Xi. Basically it estimates how far are my training examples from the vector u, that is from being all zeros:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa3.png" alt="PA3" width="350"/> <br>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa4.png" alt="PA4" width="550"/>

### Choosing K

**1. One Inefficient way**

We will basically iterate over the following steps, starting with k = 1. In case me watch the last condition, we stay with k =1, in case we don't match it we continue increasing k =2, k=3… k= n, where n will be the minimum value of k which reatains the 99% of the variance.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa5.png" alt="PA5" width="550"/>

**2. A more efficient way**

When we compute svd, it will return the diagonal matrix S (nxn matrix) 

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa6.png" alt="PA6" width="550"/>

This S matrix has a relevant property, which will help us to figure out the best value of k. So for a given k, we can solve the equation on the right and then check if it less than 0.01

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa7.png" alt="PA7" width="550"/>

This is equivalent to calculate for what value of k we accomplish the following [note we need to calculate the denominator just once]:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa8.png" alt="PA8" width="550"/>

### Supervised Learning Speed Up

The first step is to extract the inputs. Then Apply PCA on this inputs to get the z vector, so we will have a new training set.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa9.png" alt="PA9" width="550"/>

Basically what PCA does is:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa10.png" alt="PA10" width="550"/>

### Applications of PCA

* Compression (choose k by % of variance retained)
  * Reduce Memory/Disk needed to store  data
  * Speed up learning Algorithm

* Visualization (we usually choose k = 2 or k = 3)

### Bad use of PCA: To prevent overfitting. Use regularization Instead!!

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa11.png" alt="PA11" width="550"/>

The reason is PCA throws away data without knowing the value of y, just taking into account the x, so you may throw away some valuable information.

### PCA is sometimes used where it shouldn't be 

Sometimes people define a system, and in the definition already define a step to run PCA. For example:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa12.png" alt="PA12" width="550"/>

However, the a better approach is:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/pa13.png" alt="PA13" width="550"/>