Pocket Learning Algorithm is a simple modification of the [Perceptron Learning Algorithm](https://github.com/1siddhi7/Learning-From-Data/wiki/3.-Perceptron-Learning-Algorithm). 

We know that in perceptron learning algorithm, when applied to a linearly separable dataset, although the error finally converges to 0, it does not continuously decrease at each iteration because while updating the weight vector to take care of a particular misclassified point, we may mess up other already classified point(s).

We use pocket algorithm over perceptron learning algorithm when the data is almost (but not completely) linearly separable. We can also use the pocket algorithm for linearly separable data if we want to stop the training after a fixed number of iterations.

**Pocket Learning Algorithm:**

1. Set the pocket weight vector to the randomly initialized weight vector of perceptron model.<br/>
2. For a fixed number of iterations that you set:<br/>
&nbsp;&nbsp; Get the updated weight vector as per the perceptron model.<br/>
&nbsp;&nbsp; Set the pocket weight vector to this updated weight vector only if it gives less in-sample error than the previously pocketed weight vector.
3. Return the pocketed weight vector.

I have implemented the pocket algorithm to classify the iris plants as "Iris-setosa" or not using the iris dataset. [Here](https://github.com/1siddhi7/Learning-From-Data/blob/master/pocket%20learning%20algorithm/pocket_algorithm.py) is the python implementation of the same.

**Visualization of the pocket algorithm:**

![plavspocket.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/pocket%20learning%20algorithm/plavspocket.png)

I have stopped the training at 6th iteration with the pocket algorithm. It can be observed from the above plot that the error vs iterations curve of both the pocket and perceptron models coincide upto 6th iteration. Also, at each iteration, pocketed error is the smallest error that has occured upto that iteration; and if we continue to train using the perceptron model, the in-sample error eventually converges to 0.