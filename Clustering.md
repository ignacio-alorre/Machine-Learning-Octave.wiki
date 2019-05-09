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

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl7.png" alt="CL7" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl8.png" alt="CL8" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl9.png" alt="CL9" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl10.png" alt="CL10" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl11.png" alt="CL11" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl12.png" alt="CL12" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl13.png" alt="CL13" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl14.png" alt="CL14" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl15.png" alt="CL15" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl16.png" alt="CL16" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl17.png" alt="CL17" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl18.png" alt="CL18" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl19.png" alt="CL19" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl20.png" alt="CL20" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl21.png" alt="CL21" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl22.png" alt="CL22" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl23.png" alt="CL23" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl24.png" alt="CL24" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl25.png" alt="CL25" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/Clustering/cl26.png" alt="CL26" width="450"/>
