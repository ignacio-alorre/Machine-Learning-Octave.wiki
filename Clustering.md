### Supervised Learning vs Unsupervised Learning

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl1.png" alt="CL1" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl2.png" alt="CL2" width="450"/>

We see in unpervised learning we have no labels. So what we can do is to cluster the dots in groups

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl3.png" alt="CL3" width="450"/>

### Applications:

**Market segmentation** where you may have a database of customers and want to group them into different marker segments so you can sell to them separately or serve your different market segments better. 

**Social network analysis**. To get information about who other people that you email the most frequently and who are the people that they email the most frequently and to find coherence in groups of people. 

**Data centers**. If you know which computers in the data center's cluster tend to work together, you can use that to reorganize your resources and how you layout the network and how you design your data center communications. 

**Galaxy formation**. To understand astronomical data. 

### K-Means Algorithm

Lets imagine that we want to group in two different cluster the following dataset.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl4.png" alt="CL4" width="450"/>

If I run the K Means clustering algorithm, the first step is to randomly initialize two points, called the cluster centroids. So the red and the blue crosses are the Cluster Centroids. There are only two, because I want to group the date into two clusters.

K Means is an iterative algorithm and it does two things. First a cluster assignment step, and second a move centroid step. 

**The first step (cluster assignment step)**

This is the loop of K means. It is going through each of the examples, each of the green dots, and depending on whether it's closer to the red cluster centroid or the blue cluster centroid, it is going to assign each of the data points to one of the two cluster centroids.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl5.png" alt="CL5" width="450"/>

**The second step (the move centroid step)**

What we are going to do is, to take the two cluster centroids, (the red cross and the blue cross), and we are going to move them to the average of the points colored the same colour. *Really* the mean of the location of all the red points, and we are going to move the red cluster centroid there. And the same things for the blue cluster centroid.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl6.png" alt="CL6" width="450"/>

Then we go back to another cluster assignment step, so we're again going to look at all of my unlabeled examples and depending on whether it's closer the red or the blue cluster centroid, I'm going to color them either red or blue. I'm going to assign each point to one of the two cluster centroids, like this. 

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl7.png" alt="CL7" width="450"/>

Now we are going to compute the new Centroid Average like before. And we will have this:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl8.png" alt="CL8" width="450"/>

We make another cluster assignment

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl9.png" alt="CL9" width="450"/>

And another average for the new Cluster Centroid.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl10.png" alt="CL10" width="450"/>

And now, we can see that even if we keep running further iterations of the algorithm, the cluster centroids will not change. So K-Means have already converged.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl11.png" alt="CL11" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl12.png" alt="CL12" width="450"/>

Here we have an example of how we work with the average

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl13.png" alt="CL13" width="450"/>

In case there is no points assigend to a cluster centroid, we just eliminate that centroid and you will have K-1 clusters. Another option, in case you need K clusters and can not eliminate any of them, what you can do is to randomly re-initialize that cluster centroid.

### K-means for non-separated clusters

Let's imagine our samples are organized like follows:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl14.png" alt="CL14" width="450"/>

We could try to cluster the samples liket this (some kind of market segmentation):

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl15.png" alt="CL15" width="450"/>

### Summary

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl16.png" alt="CL16" width="450"/>

Notes in Blue: Let think xi has been assigned to cluster 5. This means ci = 5.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl17.png" alt="CL17" width="450"/>

We try to minimize the index of clusters and the cluster centroid. 

**Random initialization**

Let's start with two cluster. K=2. We pick up K = 2 random examples to be our initial Centroids.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl18.png" alt="CL18" width="450"/>

In the upper example we were lucky and Centroids are far from each other, but in the example below both Centroids are very close. This can happen also when K = 3, where one cluster "collects" 2 groups, like in the examples below. Where we can see we reach a local optima not really good.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl19.png" alt="CL19" width="450"/>

In case we want to assure K-mean reach the global optima, like in the image below, we need to initialize K-mean several times

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl20.png" alt="CL20" width="450"/>

**Random Initialization**

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl21.png" alt="CL21" width="450"/>

You will have after this 100 different ways of clustering the date. So the next step would be

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl22.png" alt="CL22" width="450"/>

**Choosing the number of clusters**

What is the right value of K?

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl23.png" alt="CL23" width="450"/>

We can use the elbow method. Where we plot the Cost function depending on the number of clusters. An we can have results like in the image below. From that plot we can consider the Cost function almost doesn't vary from the 3 cluster onwards. The problem it is not always so easy to determine where the elbow is. For example in the plot of the right, it is harder to decide in which point we should consider that the amount of clusters is good enough.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl24.png" alt="CL24" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl25.png" alt="CL25" width="450"/>

This is an example applying to a market case, where a shop need to decide how many sizes for the T-shits they should choose. So the number of cluster can be decided depending on the purpose of the problem.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl26.png" alt="CL26" width="450"/>
