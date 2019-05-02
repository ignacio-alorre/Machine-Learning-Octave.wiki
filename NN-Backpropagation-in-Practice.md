Let's start with one implementation detail about unrolling your parameters from matrices into vectors, which we need in order to use advanced optimisation routines.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np1.png" alt="NP1" width="450"/>

In the previous example, the functions assume the theta and initialTheta are vectors. But now in Neural Networks our parameters are no longer vectors, but matrices. For both the theta terms and the gradients (represented here as D)

This is an example of how to unroll the matrices into vectors

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np2.png" alt="NP2" width="450"/>

So in octave if you want to convert matrices into vectors, what we can do is is to take the values of Theta1, Theta2 and Theta3 and unroll them in a very long vector. The same for the gradient

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np3.png" alt="NP3" width="450"/>

Finally if you would like to go back to vector representations, you can do as follows:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np4.png" alt="NP4" width="450"/>

### Learning Algorithm

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np5.png" alt="NP5" width="450"/>

**The advantage of the matrix representation is that when your parameters are stored as matrices it's more convenient when you're doing forward propagation and back propagation, since it will take advantage of the vectorized implementations. 

Whereas in contrast the advantage of the vector representation is when you are using the advanced optimization algorithms. Those algorithms tend to assume that you have all of your parameters unrolled into a big long vector.**


# Gradient Checking

The gradient checking it's used to eliminate possible bugs.

Numerical Estimation of Gradients. We calculate the line between Ө + ε and Ө - ε. The slope of that line should be almost the same as derivative of the blue line's slope.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np6.png" alt="NP6" width="450"/>

In Octave it would be:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np7.png" alt="NP7" width="450"/>

We can apply the previous technique to parameter vector Ө

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np8.png" alt="NP8" width="450"/>

This equations give you a way to numerically approximate the partial derivatives of J(Ө). This is how to implemt the equations in octave

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np9.png" alt="NP9" width="450"/>

Then we need to check that this two approaches give us very similar answers.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np10.png" alt="NP10" width="450"/>

Random Initialization

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np11.png" alt="NP11" width="450"/>

Consider to initialize theta with all zeros. This may work well for logistic regression.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np12.png" alt="NP12" width="450"/>

But let's see what happen with neural networks with zero initialization

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np13.png" alt="NP13" width="450"/>

At the end we will have all hidden units computing the same feature. So we will have a highly redundant representation.

We will use instead Random initialisation: Symmetry breaking

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np14.png" alt="NP14" width="450"/>

Putting it together

### Training a Neural Network.

    1- Pick up a Network architecture (connectivity pattern between neurons)

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np15.png" alt="NP15" width="450"/>

No. of input units: Dimension of features xi
No. of output units: Number of classes
For the hidden layers: 1 hidden layer, or if > 1 hidden layer, have same number of hidden units in every layer (usually the more the better)

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/np16.png" alt="NP16" width="450"/>

Ideally, you want hΘ(x(i)) ≈ y(i). This will minimize our cost function. However, keep in mind that J(Θ) is not convex and thus we can end up in a local minimum instead.
