Perceptron Learning model is one of the simplest learning models we can think of. As long as the data set (two-class data set) is linearly separable, perceptron model is guaranteed to generate a final hypothesis that classifies all the training examples correctly. 

I have implemented the perceptron model to classify the iris plants as "Iris-setosa" or not. The [iris data set](https://github.com/1siddhi7/Learning-From-Data/blob/master/perceptron%20learning%20algorithm/iris.data.txt) contains 3 classes of 50 instances each, where each class refers to a type of iris plant. One class(Iris-setosa) is linearly separable from the other 2; the latter are NOT linearly separable from each other. 

Understanding the perceptron learning model by applying it on the iris dataset:


**Hypothesis set:**

For input x = (x<sub>1</sub>,x<sub>2</sub>,x<sub>3</sub>,x<sub>4</sub>)  i.e., 'attributes of an iris plant'
(where x<sub>1</sub> is the sepal length in cm, x<sub>2</sub> is the sepal width in cm, x<sub>3</sub> is petal length in cm, x<sub>4</sub> is the petal width in cm), output is 1 if the plant is of the type "Iris-setosa" and -1 otherwise. <br/>
We assign weights to each attribute and <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Output y = +1 if &sum;<sup>4</sup><sub>i=i</sub> w<sub>i</sub>x<sub>i</sub> > threshold<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Output y = -1 if &sum;<sup>4</sup><sub>i=i</sub> w<sub>i</sub>x<sub>i</sub> < threshold

The linear formula of the hypothesis set can be written as:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
h(x) = sign((&sum;<sup>4</sup><sub>i=i</sub> w<sub>i</sub>x<sub>i</sub>) - threshold)

To simplify the formula, replace (-threshold) by +w<sub>0</sub><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
h(x) = sign((&sum;<sup>4</sup><sub>i=i</sub> w<sub>i</sub>x<sub>i</sub>) + w<sub>0</sub>)<br/>
Introducing an artificial coordinate x<sub>0</sub> = 1<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
h(x) = sign(&sum;<sup>4</sup><sub>i=0</sub> w<sub>i</sub>x<sub>i</sub>)

In vector form,<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
h(x) = sign(w<sup>T</sup>x)

**Learning Algorithm for the perceptron model:**

Given the training set : 
(x<sub>1</sub>,y<sub>1</sub>),(x<sub>2</sub>, y<sub>2</sub>), · · · ,(x<sub>N</sub> ,y<sub>N</sub>), randomly initialize the weights vector; I have initialized all the weights with 0 initially.
<br/>
Pick a misclassified point, i.e., a point for which sign(w<sup>T</sup>x<sub>n</sub>) &ne; y<sub>n</sub>
<br/>
And update the weight vector : w = w +  y<sub>n</sub>x<sub>n</sub>
<br/>

Continue updating the weight vector till there is no misclassified point in the training data set. The perceptron model is guaranteed to converge if the dataset is linearly separable.

[Here](https://github.com/1siddhi7/Learning-From-Data/blob/master/perceptron%20learning%20algorithm/pla.py) is the python implementation of the same.

The plot of **error vs no. of iterations**:

![errorvsiterations](https://github.com/1siddhi7/Learning-From-Data/blob/master/perceptron%20learning%20algorithm/errorvsiteration.png)

Note: You may get a different plot (with possibly different number of iterations to converge) as the training data is randomly selected from the entire dataset. Also, although the error finally converges to 0, it does not continuously decrease at each iteration because while updating the weight vector to take care of a particular misclassified point, we may mess up other already classified points.


