Consider the following data:

![data.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/non%20linear%20transformation/data.png)

Obviously, the above data is not linearly separable. But we can see a pattern in this data. It would be nice if we could apply a hypothesis like this:

![data1.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/non%20linear%20transformation/data1.png)

It appears that for the points inside the circle, the output is 1 and for points outside the circle, output is -1. The only problem with this hypothesis is that it's not linear. To find a solution to this, recollect that the hypothesis in pla and linear regression are linear in w and not in x<sub>i</sub>'s.

So we can transform the data non-linearly; we transform (x,y) to (x<sup>2</sup>,y<sup>2</sup>). The transformed data is: 

![transformed data](https://github.com/1siddhi7/Learning-From-Data/blob/master/non%20linear%20transformation/transformed_data.png)

It can be observed from the transformed data that it is linearly separable. Perceptron learning algorithm can be applied on it to classify the points. PLA applied on the test data:

![testing](https://github.com/1siddhi7/Learning-From-Data/blob/master/non%20linear%20transformation/testing.png)

It can be observed from the above plot that all the points of the test data are correctly classified.

[Here](https://github.com/1siddhi7/Learning-From-Data/blob/master/non%20linear%20transformation/transformation.py) is the python implementation of the same. (For implementation purpose, I have randomly generated a dataset in which points inside a circle of radius 5 have output 1 and the points outside the circle have output -1)