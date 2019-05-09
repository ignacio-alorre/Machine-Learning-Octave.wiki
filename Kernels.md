### Non-linear Decision Boundary

Is there a better choice than using all this features in the polynomium?

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn1.png" alt="KN1" width="450"/>

One approach could be the use of this Kernel. The similarity functions are the kernels and in our case we are going to use Gaussian Kernels.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn2.png" alt="KN2" width="450"/>

Now we are going to see how this function works. Let's imagine x is close to one of the landmarks. This means the square distance between x and l will be close to 0. So that feature will have a value 1. 

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn3.png" alt="KN3" width="450"/>

On the other side, if there is a big distance between x and the landmark, that feature will be close to 0.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn4.png" alt="KN4" width="450"/>

Each landmark will define a different feature. In the example above we will have 3 different features.

Let's now see what happens when we vary the value of σ. We can see in the plots below that if we reduce the value of σ, the feature goes to 0 much more rapidly since the contour is narrower.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn5.png" alt="KN5" width="450"/>

Now how to predict our output

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn6.png" alt="KN6" width="450"/>

Now let's plot a value between our features

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn7.png" alt="KN7" width="450"/>

Another example

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn8.png" alt="KN8" width="450"/>

What we will see is only points next to landmarks 1 and 2 will have a value of 1. The rest will be 0. So we will end up with a boundary of:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn9.png" alt="KN9" width="450"/>

From where do we get the landmarks?

Give a dataset with several positive examples, we will place a landmark in every positive sample. 

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn10.png" alt="KN10" width="450"/>



<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn11.png" alt="KN11" width="450"/>

Each feature will be the similarity between the training sample and that landmark. Then for each training example we will need to calculate:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn12.png" alt="KN12" width="450"/>

### How to use Support Vector Machine

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn13.png" alt="KN13" width="450"/>

Now it is time to get the parameters Ө. Notice the parameter of the cost function now it’s the product between ӨT*f. We should also take into account that the number of features we will have is equal to the number of samples (m = n). Also notice Ө2 = ӨT*Ө

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn14.png" alt="KN14" width="450"/>
<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kn15.png" alt="KN15" width="450"/>

For example if your SVM overfits the training data, you should increase σ and decrease C.





