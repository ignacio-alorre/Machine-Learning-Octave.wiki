We have 4 users rating from 0 to 5 s list of movies. Like this:

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mr1.png" alt="MR1" width="450"/>

We can see A and B like romantic movies, when C and D enjoy more actions movies.

We could try to predict what would be the rating they would give the movies marked with ?. For example Alice may give a 5, Bob a 4.5…

### Building a Recommendation System

Let's imagine that for the list of movies we have as well two features which indiciate with what probability each of them belongs to one category or another.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mr2.png" alt="MR2" width="450"/>

So for this we will consider that for the movie x1 (Love at last) our features will be 
[1 0.9 0]

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mr3.png" alt="MR3" width="450"/>


Now to estimate the unrated movies values, we will make a linear regression for each user. Lets imagine the parameters Ө for Alice are [0 5 0]. Since x3 (Cute puppies of love) is [1 0.99 0]. After applying ӨT * x3 we have a value of 4.95. Which would be the rate Alice may give to Cute puppies of love.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mr4.png" alt="MR4" width="450"/>

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mr5.png" alt="MR5" width="450"/>

Notice we get rid of the term m, since it is a constant.

<img src="/ignacio-alorre/Machine-Learning/blob/master/_Images/AnomalyDetection/mr6.png" alt="MR6" width="450"/>


