Logistic regression is a linear model which has wide application in practice to predict a probability (a value between 0 and 1). It has similarities to both previous models, as the output is real (like regression) but bounded (like classification).

Linear classification uses a hard threshold on the signal s = w<sup>T</sup>x :<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
h(x) = sign(w<sup>T</sup>x) 

while linear regression uses no threshold at all:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
h(x) = w<sup>T</sup>x

For logistic regression, we use the logistic function that smoothly restricts the output to the probability range [0, 1] :<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
h(x) = &theta;(w<sup>T</sup>x) <br/>
Here, &theta;  is the sigmoid function (logistic function); &theta;(x) = 1/(1 + e<sup>-x</sup>) whose output is between 0 and 1.

![linear_models.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/Logistic%20Regression/linear_models.png)
 

**Error measure:**<br/>
The standard error measure e(h(x),y) used in logistic regression is based on the notion of likelihood; how 'likely' is it that we would get the output y from the input x if the target distribution P(y | x) was indeed
captured by our hypothesis h(x).

The likelihood is given by,<br/>
P(y | x) = { h(x) for y=+1 ; 1-h(x) for y=-1

Maximizing the likelihood for the dataset is equivalent to minimizing the cross entropy error which is given by:
<br/>
E<sub>in</sub>(w) = <sup>1</sup>&frasl;<sub>N</sub>&sum;<sup>N</sup><sub>n=1</sub>ln(1 + e<sup>-y<sub>n</sub>w<sup>T</sup>x<sub>n</sub></sup>)

Gradient descent is used for minimizing a E<sub>in</sub>(w) in logistic regression.

**The Logistic Regression Algorithm:**

1. Initialize the weights at t = 0 to w(0)

2. for t = 0, 1, 2, ... do

3. Compute the gradient<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nabla;E<sub>in</sub> = <sup>-1</sup>&frasl;<sub>N</sub>&sum;<sup>N</sup><sub>n=1</sub> (y<sub>n</sub>x<sub>n</sub>)/(1 + e<sup>y<sub>n</sub>w<sup>T</sup>(t)x<sub>n</sub></sup>)

4. Update the weights: w(t + 1) = w(t) - &eta; &nabla;E<sub>in</sub>

5. Iterate to the next step until it is time to stop

6. Return the final weights w


I have applied logistic regression on the [marks.txt](https://github.com/1siddhi7/Learning-From-Data/blob/master/Logistic%20Regression/marks.txt) dataset. This dataset contains 2 different test scores of students and their status of admission into the University.

[Here](https://github.com/1siddhi7/Learning-From-Data/blob/master/Logistic%20Regression/log_reg.py) is the python implementation of the same.

The plot of decision boundary:<br/>
![decision_boundary.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/Logistic%20Regression/decision_boundary.png)
 

Also, [this](https://github.com/1siddhi7/Learning-From-Data/blob/master/Logistic%20Regression/log_reg_ng.py) is the python implementation based on [lecture notes](http://cs229.stanford.edu/notes/cs229-notes1.pdf) of Andrew Ng

The plot of cost vs number of iterations:<br/>
![cost_plot.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/Logistic%20Regression/cost_plot.png)
 



