### Problem Motivation

The engineers will check several features in a Dataset and create a distribution like in the plot below.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad1.png" alt="AD1" width="450"/>

Now some new engines arrive and produce the floowing green samples. Where we can see that one has a expected distribution, but not the other one.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad2.png" alt="AD2" width="450"/>

### Density estimation

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad3.png" alt="AD3" width="450"/>

* If p(xtest) < ε , We will flag an anomaly.
* If p(xtest) > ε , Then it is OK

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad4.png" alt="AD4" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad5.png" alt="AD5" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad6.png" alt="AD6" width="450"/>

### Gaussian (Normal) Distribution

If x is a distributed Gaussian with mean µ, vaiance σ2

p(x;µ,σ2) = 

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad7.png" alt="AD7" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad8.png" alt="AD8" width="450"/>

### Gaussian distribution examples:

The area under the curve should be the same in all cases.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad9.png" alt="AD9" width="450"/>

### Parameter estimation

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad10.png" alt="AD10" width="450"/>

The Problem here is that given a Dataset, it is necessary to find out are the values of µ and σ2.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad11.png" alt="AD11" width="450"/>

To calculate the center of the distribution, µ:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad12.png" alt="AD12" width="450"/>

To calculate the standard deviation, σ:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad13.png" alt="AD13" width="450"/>
					
To calculate p(x)

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad14.png" alt="AD14" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad15.png" alt="AD15" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad16.png" alt="AD16" width="450"/>

Now we place two test examples:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad17.png" alt="AD17" width="450"/>

### Building an Anomaly Detection System

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad18.png" alt="AD18" width="450"/>

### Aircraft engines motivating example

* 1000 good (normal) engines
* 20     flawed engines (anomalous)

The typical way to split this training set would be as follows:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad19.png" alt="AD19" width="450"/>

### Algorithm evaluation

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad20.png" alt="AD20" width="450"/>

### Anomaly Detection vs Supervised Learning

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad21.png" alt="AD21" width="450"/>

### Some examples for each type

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad22.png" alt="AD22" width="450"/>

### Choosing what features to Use

Non-gaussian distributions

Sometimes we have distributions which doesn't look like Gaussians at all, and it is necessary to apply a transformation on them before. For example:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad23.png" alt="AD23" width="450"/>

Other times, it is necessary to apply x1/n or log(x+c)… In the previous examples, n and c are parameters which will make our distribution more gaussian. You can play with this transformation until you come across one that suits you.

### Error Analysis for anomaly detection

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad24.png" alt="AD24" width="450"/>

Now let's imagine we have in the middle of my normal examples an anomalous examples. Like in the image below. So what will be necessary, will be to add use a second feature, for example x2, to plot again our examples, and there we can see the anomalous examples is outside of the normal examples.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad25.png" alt="AD25" width="450"/>

### Example of how to choose features:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad26.png" alt="AD26" width="450"/>

Now depending on the type of problem you are facing, you may create new features combining the previous given 4. Something like:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/ad27.png" alt="AD27" width="450"/>

Suppose your anomaly detection algorithm is performing poorly and outputs a large value of p(x) for many normal examples and for many anomalous examples in yoyr cross valiation dataset. A change in the algorithm which is most likely to help is to come up with more features to distinguish between the normal and the anomalous example.
