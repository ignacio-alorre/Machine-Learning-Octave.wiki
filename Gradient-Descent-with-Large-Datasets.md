We've already seen that one of the best ways to get a high performance machine learning system, is when you take a low-bias learning algorithm, and train that on a lot of data.

Now let's imagine we need to learn gradient descent with m= 10.000.000

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl1.png" alt="GDL1" width="450"/>

Suppose you are facing a supervised learning problem and have a very large dataset (m = 100,000,000). How can you tell if using all of the data is likely to perform much better than using a small subset of the data (say m = 1000)?

Plot a learning curve for a range of values of m and verify that the algorithm has high variance when m is small.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl2.png" alt="GDL2" width="450"/>

The plot on the left presents high variance. The Plot on the right presents high variance. If the plot on the left is the result fot 1000 examples, we can see that by increasing  our amount of samples we will not get better results, so it doesn't really make sense. However if we have a plot as on the left side we may consider that by increasing the number of samples we will be able to get better results.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl3.png" alt="GDL3" width="450"/>

### Linear Regression with gradient descent

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl4.png" alt="GDL4" width="450"/>

The problem is in case m is a large value, it is very expensive to computate batch gradient descent.

### Stochastic Gradient Descent

Now we are going to use as an alternative Stochastic Gradient Descent. With this approach what we will do is to randomly shuffle the dataset and then apply the gradient descent to just one single example of the dataset at a time. With this we will speed up the process a lot.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl5.png" alt="GDL5" width="450"/>

The problem of this algorithm is that it doesn't converge directly to the global minimum, but instead goes step by step approaching to the minimum (not always in the optimal direction) and at the end, end up wondering around the global minimum.

And the repeat loop, normally you need to take from 1 to 10 passes, depending on how large is your dataset. If it is large enough, maybe one single pass is enough to get a value close enough to the global minimum.

Mini-batch gradient descent

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl6.png" alt="GDL6" width="450"/>

Where b is the mini-batch size. It usually is a value between 2 and 100.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl7.png" alt="GDL7" width="450"/>

So in this case after looking at the first 10 examples we can start making progress in our cost function. We don't need to go thorugh the all 1000.

Mini-batch gradient descent will out-perform SGD if used with vectorization.

### Stochastic Gradient Descent Convergence

Checking for convergence

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl8.png" alt="GDL8" width="450"/>

How do you make sure that it's converging okay? How do you tune the learning rate alpha with Stochastic Gradient Descent? In Batch Gradient Descent, our standard way for making sure that BGD was converging was by plotting the optimization cost function as a function of the number of iterations. So we would make sure that this cost function is decreasing on every iteration. 

When the training set sizes were small, we could do that because we could compute the sum pretty efficiently. But when you have a massive training set size then you don't want to have to pause your algorithm periodically in order to compute this cost function. This is becayse the whole point of stochastic gradient is that you wanted to start making progress after looking at just a single example without needing to scan through your entire training set right in the middle of the algorithm.

A SGD is scanning through our training set right before we have updated theta using a specific training example (x(i), y(i)), then it computes how well our hypothesis is doing on that training example. And we want to do this before updating theta because if we've just updated theta it might be doing better on that example than what would be representative. Finally, in order to check for the convergence of stochastic gradient descent, what we can do is in every thousand iterations, to plot these costs that we've been computing in the previous step. We can plot those costs average over, for instance the last thousand examples processed by the algorithm. And this can gives you an estimation of how well the algorithm is doing. 

These are some examples. Since we are making the average, the plot is noisy. The bigger the value you average over, the smoother the plot will be [blue average over 1000, red average over 5000].

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl9.png" alt="GDL9" width="450"/>

One extra thing to keep in mind.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl10.png" alt="GDL10" width="450"/>

Thanks to this, instead of have a costfunction wandering around the global minimum, like in the following image:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl11.png" alt="GDL11" width="450"/>

We will have something more like this. This is because we are decreasing the value of the learning rate when we iterate.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/gdl12.png" alt="GDL12" width="450"/>

