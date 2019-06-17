### Motivating Example: Monitoring Machines in a Data Center

We can see in general our examples grow linearly following a particular distribution.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg1.png" alt="MG1" width="450"/>

Now let's imagine we have a new value a little bit out of the distribution

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg2.png" alt="MG2" width="450"/>

We can see that in the distribution on the right side, the green point values for x1 and x2 components, are well placed. So Anomaly Detection will fail to flag this example as an anomaly.

We can define probabilities for the examples to be an anomaly or not.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg3.png" alt="MG3" width="450"/>

### Solution:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg4.png" alt="MG4" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg5.png" alt="MG5" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg6.png" alt="MG6" width="450"/>

We can see how changing sigma, we change the shape of the gaussian distribution.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg7.png" alt="MG7" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg8.png" alt="MG8" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg9.png" alt="MG9" width="450"/>

Now if we vary the values of mu, we change the peak (or the center) of our distribution

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg10.png" alt="MG10" width="450"/>

To recap, a Multivariate Gaussian Distribution has the parameters mu and sigma. Where mu is a n dimensional vector and sigma a nxn dimensional matrix.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg11.png" alt="MG11" width="450"/>

And the formula of the probability of x, parametrized with mu and sigma is:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg12.png" alt="MG12" width="450"/>

How to calculate the parameters mu and sigma given a training set:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg13.png" alt="MG13" width="450"/>

Anomaly Detection with Multivariate Gaussian Distribution

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg14.png" alt="MG14" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg15.png" alt="MG15" width="450"/>

So now we will have the probabilities of our distribution like this:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg16.png" alt="MG16" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg17.png" alt="MG17" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mg18.png" alt="MG18" width="450"/>

One last note. Better use Multivariate Gaussian when m > 10*n

