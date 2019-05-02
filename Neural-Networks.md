# Neuron Model: Logistic Unit  - Sigmoid activation function

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/nn1.png" alt="NN1" width="450"/>

Where hӨ(x)

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/nn2.png" alt="NN2" width="450"/>

# A Neural Network would be the union of several Neurons

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/nn3.png" alt="NN3" width="450"/>

In the image above the first layer is the input layer, the second layer is the hidden layer and the third layer is the output layer.

Some notations

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/nn4.png" alt="NN4" width="450"/>

This would be the computations in the Hidden layer:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/nn5.png" alt="NN5" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/nn6.png" alt="NN6" width="450"/>

For example in the previous case, the Ө matrix has got dimension 3x4, since the first layer has 3 neurons and the second layer has 3 neurons as well. The +1 is due to the bias unit.

Finally in our Network there is an output layer

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/nn7.png" alt="NN7" width="450"/>

### Forward Propagation: Vectorized Implementation

We are going to vectorize the previous equations. We are going to name zij the term inside the g() function.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/nn8.png" alt="NN8" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/nn9.png" alt="NN9" width="450"/>

We can see, if we simplify our network like in the image below, what we have is a logistic regression problem.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/NeuralNetworks/nn10.png" alt="NN10" width="450"/>