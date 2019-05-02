### Neural Networks (Classification)

We are gonna focus in the use of Neural Networks for classification Problems.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng1.png" alt="NG1" width="450"/>

The architecture for the network above we would have: L = 4; s1 = 3, s2 = 5, s3 = 5, s4 = 4

Training set with m training samples:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng2.png" alt="NG2" width="450"/>

Remember types of classification problems:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng3.png" alt="NG3" width="450"/>

### Cost Function Regularized

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng4.png" alt="NG4" width="450"/>

The yk it's a vector which represent the output of a class, for example [0 1 0 0]

The regulatization term will sum over all Ө terms in the Network, excluding the bias.

### Gradient Computation

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng5.png" alt="NG5" width="450"/>

We are gonna start our analysis with one single training example, and we will go through the series of calculations for this single training example.

The first thing we do is forward propagation

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng6.png" alt="NG6" width="450"/>

Gradient Computation: Backpropagation algorithm

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng7.png" alt="NG7" width="450"/>

For each output unit (neurons of the last layer) we will calculate the error as the difference between the activation of that unit and the actual value obseved for that training sample.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng8.png" alt="NG8" width="450"/>

Then we need to compute the delta terms for the hidden layer in the network

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng9.png" alt="NG9" width="450"/>

### Backpropagation algorithm

First we initialise all deltas as 0

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng10.png" alt="NG10" width="450"/>

Then for each training example we do the following steps:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng11.png" alt="NG11" width="450"/>

	1. We set the activations of the input layer to be equal to the inputs of each training example.
	2. We peform forward propagation to compute the activations for layer 2,3…L
	3. Next we use the output label y for each training sample to compute the error term for the output layer.
	4. Finally we will use the backpropagation algorithm to compute the deltas. This last step can be solved with 
        vectorization.

Then outside of the for loop. The case of j = 0 corresponde with the bias term. You can see we are missing there the regularization term.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng12.png" alt="NG12" width="450"/>

This D terms are the partial derivatives of the cost function with respect your parameters. Those are the terms you need to run gradient descent or any other algorithm. 

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng13.png" alt="NG13" width="450"/>

### Intuition of Backpropagation

Let's start with forward propagation in a network formed by 2 hidden layers with 2 neuron in each one.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng14.png" alt="NG14" width="450"/>

In the image above we focus the study in the first neuron of the second hidden layer and how z is calculated there during forward propagation.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng15.png" alt="NG15" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng16.png" alt="NG16" width="450"/>

The delta terms can be calculated as the partial derivatives of the cost functions

Now let's see how we will calculate, for example δ2(2) 

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/ng17.png" alt="NG17" width="450"/>
