## Optimization Objective

Let's see an approach to Support Vector Machine based on Logistic Regression

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/vm1.png" alt="VM1" width="450"/>



Now comparing Logistic regression with support vector machines, we can see we don't need any longer the m variables dividing to produce the average, and instead of using λ, we have a new variable multiplying the main term, instead of the regularisation. We consider that C = 1/λ

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/vm2.png" alt="VM2" width="450"/>

Large Margin Intuition

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/vm3.png" alt="VM3" width="450"/>

SMV Decision Boundary

Let's try to decide what value to use for C parameter. If we pick up a very larg value of C, we will have

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/vm4.png" alt="VM4" width="450"/>

Under this circustances:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/vm5.png" alt="VM5" width="450"/>

### SVM Decision Boundary: Linearly separable case

We can trace a line between the positive and the negatives samples, and trace as well two lines between our decision boundary and the samples. This distance is called the margin of the support vector machine and this gives the SVM a certain robustness, because it tries to separate the data with as a large a margin as possible. 

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/vm6.png" alt="VM6" width="450"/>

Large Margin Classifier in presence of outliers

Let's start with a collection of samples like in the image below

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/vm7.png" alt="VM7" width="450"/>

Now let's imagine an outlier appears in our trainig set, something like. The question is, doest it worth it to change the decision boundary just for the presence of one single outlier?

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/vm8.png" alt="VM8" width="450"/>

In the case C is not very large, it is better to ignore the presence of outliers.