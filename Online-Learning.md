The online learning setting allows us to model problems where we have a continuous flood or a continuous stream of data coming in and we would like an algorithm to learn from that. 

**Example:**

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/ol1.png" alt="OL1" width="450"/>

The website is receiving continously information. We are going to use Logistic Regression to calculate the value of y. We create a loop and everytime a user arrives to the website we generate for that user a (x,y), and we will update the theta parameters with this (x,y) pair. Once used this example with throw it away and we never use it again.

This kind of online learning can adapt easily to changing user preferences.

**Examples 2**

You have an online shop which sells phones.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/LargeScaleML/ol1.png" alt="OL1" width="450"/>

We calculate the probability that the user press a link on the phone we offer him after analysis the features he introduced. This problem is call predict **Click Through Rate (CTR)**.

You could perfectly store the examples of the users behaviours in your website and once you have a big dataset start training an algorithm like Logistic Regression, Neural Networks… But with the approach, you don't really need to store the examples.

**So some advantages of Online Learning Algorithm:**

  * It can adapt to changing user tastes
  * It allows us to learn from a continuous stream of data, since we use each example once, then no longer need to process it again.
