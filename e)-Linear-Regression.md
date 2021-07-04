Linear regression is another useful linear model that applies to real valued target functions. The word **regression** simply means "real-valued output".

I have applied linear regression on the [Boston Housing Dataset](https://www.cs.toronto.edu/~delve/data/boston/bostonDetail.html) to predict median price of the house (in $1000's) given 13 attributes about it (namely crime rate, nitric oxide concentration, number of rooms etc.).

**Algorithm for Linear Regression:**

For input x = (x0,x1,x2,x3,...,x13) i.e., 'attributes of the house' , output is the median price of the house.(Here x0=1 is the bias coordinate introduced by me)

The linear formula of the hypothesis set can be written as:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
h(x) = &sum;<sup>13</sup><sub>i=0</sub> w<sub>i</sub>x<sub>i</sub>

In vector form,<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
h(x) = w<sup>T</sup>x

**The Training Dataset:**

(x<sub>1</sub>,y<sub>1</sub>),(x<sub>2</sub>, y<sub>2</sub>), · · · ,(x<sub>N</sub> ,y<sub>N</sub>) where y<sub>n</sub> is the median price of the house x<sub>n</sub>.

**The in-sample error:**

In linear regression, we use squared error (h(x) − f(x))<sup>2</sup>

in-sample error: E<sub>in</sub>(h) = <sup>1</sup>&frasl;<sub>N</sub>&sum;<sup>N</sup><sub>n=1</sub>(h(x<sub>n</sub>)-y<sub>n</sub>)<sup>2</sup>


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
=<sup>1</sup>&frasl;<sub>N</sub>&sum;<sup>N</sup><sub>n=1</sub>(w<sup>T</sup>x<sub>n</sub>-y<sub>n</sub>)<sup>2</sup>


In vector form, E<sub>in</sub>(h) =   <sup>1</sup>&frasl;<sub>N</sub>||Xw-y||<sup>2</sup>

Here matrix X = [[x<sub>1</sub><sup>T</sup>],[x<sub>2</sub><sup>T</sup>],...[x<sub>n</sub><sup>T</sup>]]
and y = [[y<sub>1</sub>],[y<sub>2</sub>],...[y<sub>n</sub>]]

Minimizing E<sub>in</sub>,

E<sub>in</sub>(w) =   <sup>1</sup>&frasl;<sub>N</sub>||Xw-y||<sup>2</sup><br/>
&nabla;E<sub>in</sub>(w) = <sup>2</sup>&frasl;<sub>N</sub> X<sup>T</sup>(Xw-y) = 0<br/>
&there4; X<sup>T</sup>Xw = X<sup>T</sup>y<br/>
&there4; w = X<sup>&dagger;</sup>y where X<sup>&dagger;</sup> = (X<sup>T</sup>X)<sup>-1</sup>X<sup>T</sup>

X<sup>&dagger;</sup> is also called the *pseudo-inverse* of X.

**The Linear Regression Algorithm:**

1. Construct the matrix X and the vector y from the data set (x<sub>1</sub>,y<sub>1</sub>), · · · ,(x<sub>N</sub> ,y<sub>N</sub>)<br/>

2. Compute the pseudo-inverse X<sup>&dagger;</sup>.<br/>

3. Return w = X<sup>&dagger;</sup>y .

[Here](https://github.com/1siddhi7/Learning-From-Data/blob/master/Linear%20regression/linreg.py) is the python implementation of the same.

The scatter plot of predicted prices vs the actual prices(in $1000's) of the houses in the testing dataset:

![linreg.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/Linear%20regression/linreg.png)

Ideally, all the points should lie on the line x=y. But it can be observed that linear regression model here predicts the price of the houses considerably well.

I have also plotted graphs to visualize the dependence of the median price of the house(MEDV) on a particular feature. <br/>
In the given plots, the green points represent the real value of MEDV for a given value of the particular feature.

To get the plot for dependence of MEDV on a particular feature, say x1, we know that it will be a linear plot with slope w<sub>1</sub> and y-intercept b*(say).<br/>

For the plot, y = w<sub>1</sub>(x<sub>1</sub>)1 + b

&there4; b* = arg min over b of (<sup>1</sup>&frasl;<sub>N</sub>&sum;<sup>N</sup><sub>i=1</sub>(y*<sub>i</sub>-y<sub>i</sub>)<sup>2</sup>) where y<sub>i</sub>=y<sub>i</sub> from the dataset and y*<sub>i</sub>=w<sub>1</sub>(x<sub>i</sub>)1 + b<br/>
&there4; b* = <sup>1</sup>&frasl;<sub>N</sub>&sum;<sup>N</sup><sub>i=1</sub>(y<sub>i</sub>-w<sub>1</sub>(x<sub>i</sub>)1)

![1.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/Linear%20regression/1.png)

![2.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/Linear%20regression/2.png)

![3.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/Linear%20regression/3.png)

![4.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/Linear%20regression/4.png)