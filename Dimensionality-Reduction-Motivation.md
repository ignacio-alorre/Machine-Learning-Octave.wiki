Reduce data from 2D to 1D. Let's imagine x1 feature is the length of something in centimeters and x2 is the same length but in inches. Let's imagine we round to one decimal the values of x1 and x2 and plot it's relation, we will see we don't have a perfect straight line due to the approximation done in the rounding, but almost. The important thing is after ploting both features, we see they are strongly correlated.


<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/dr1.png" alt="DR1" width="450"/>

So to reduce from 2D to 1D, what we will do is to project these features over the average line. Like in the image below. With the projection, we will need just one number to define the location(x1,x2) of my training examples.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/dr2.png" alt="DR2" width="450"/>

In the following example we will reduce the features of our training dataset from 3 to 2. We Project the examples in a two dimensional place, which coordinates will be z1 and z2. 

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/dr3.png" alt="DR3" width="450"/>
