Some machine learning problems are just too big to run on one machine, sometimes  you may have so much data that you just don't ever want to run all that data through a single computer, no matter what algorithm you would use on that computer. Normally we will use Map-reduce in the case of m=400.000.000 examples, but to simply the notation here we will use just 400.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mr1.png" alt="MR1" width="450"/>

Then we combine the four tempj and we divide them between 400 (for this example)

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mr2.png" alt="MR2" width="450"/>

To know if you can apply Map-Reduce to a machine learning algorithm, the first thing you need to take into account is if this learning algorithm can be expressed as computing sums of functions over the training set.

E.g for advanced optimization, with logistic regression, need:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mr3.png" alt="MR3" width="450"/>

So with this formula in mind, in case we want to compute the training in 10 different machines, we will compute the sumation from i=1 to m/10 in the first machine and so on. 

Another option, you can have multiple cores in the same machine. And send the training sets to different cores inside the same machine. With this approach you don’t need to care about network latency.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mr4.png" alt="MR4" width="450"/>

Suppose you apply map-reduce method to train a neural network on then machines. In each iteration, what will each of the machines will do?

Compute forward propagation and back propagation on 1/10 of the data to compute the derivative with respect to that 1/10 of the data.

**Summary of things to take into account with map-reduce:**

  * When using map-reduce with gradient descent, we usually use a single machine that accumulates the gradients from each of the map-reduce machines, in order to compute the parameter update for that iteration.
  * Because of network latency and other overhead associated with map-reduce, if we run map-reduce using N computers, we might get less than an N-fold speedup compared to using 1 computer.
  * If you have only 1 computer with 1 computing core, then map-reduce is unlikely to help. 

