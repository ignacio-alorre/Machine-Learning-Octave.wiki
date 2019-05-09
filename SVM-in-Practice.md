The first is to use software package to solve the problem of calculating the parameters Ө.

You need to specify:
	-Choice of parameter C.
	-Choice of kernel (similarity function):
	
	1- No kernel ("linear kernel")
		Predict "y=1" if  ӨT x ≥ 0
		
		You may be interested in using this option in case you have a large n (number of features) and m (the number of training examples) is small
		
	2- Gaussian kernel

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kp1.png" alt="KP1" width="450"/>

### Kernel (similarity) functions:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kp2.png" alt="KP2" width="450"/>

Here x2 are the landmarks, which are actually training examples. x1 are the testing examples. This function will produce the mapping features.
	
Note: Do perform feature scaling before using the Gaussian Kernel. Other wise some features will dominate the final result.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kp3.png" alt="KP3" width="450"/>

### Other choices of kernel
	
Note: Not all similarity functions similarity(x,l) make valid kernels. (Need to satisfy technical condition called "Mercer's Theorem" to make sure SVM packages' opstimizations run correctly, and do not diverge
	
Many of-the-shelf kernels available :
	- Plynomial kernels: k(x,l) = (xT*l + constant)degree  :(xT*l + 5)3 It usually works worse
        - More esoteric: String kernel, histogram intersection kernel

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kp4.png" alt="KP4" width="450"/>

### When to use each algorithm

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/SupportVectorMachine/kp5.png" alt="KP5" width="450"/>

SVM has a convex optimization problem and so the good SVM optimization software packages will always find the global minimum or something close to it. And so for the SVM you don't need to worry about local optima. 