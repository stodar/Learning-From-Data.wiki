Overfitting is a very important topic in Machine Learning. 
In simple words, overfitting refers to "**fitting the data more than what is warranted for**". 
The main reason that leads to overfitting is that during training, we end up fitting the noise (both stochastic and deterministic noise).

Techniques to deal with overfitting: **regularization** and **validation**

One way to demonstrate overfitting is that during training, there will be a point after which the validation error increases with an a decrease in training error. This indicates that we should stop the training at this point because overfitting occurs after this point. This is called **early stopping**.
 
Early stopping demonstrated on the two-layer neural network model applied on CIFAR-10 dataset:

![early stopping](https://github.com/1siddhi7/Learning-From-Data/blob/master/assignment2/early_stopping.png)

Cross-validation is mainly used to choose the regularization parameter for the model. For low regularization strength (left side), one would expect low training error but high gap between training and validation error; and reverse with strong regularization (right side) but both of them go higher, since regularization reduces learning capacity of the neural net. We find a good compromise point in the middle using cross validation (i.e., by comparing the cross validation error of different models) .

This concept demonstrated on the two-layer neural network model applied on CIFAR-10 dataset:

![e_vs_reg.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/assignment2/e_vs_reg.png)

I have modified [assignment 2 of Stanford CS class CS231n](http://cs231n.github.io/assignments2019/assignment2/) to demonstrate the above concepts.
[Here](https://github.com/1siddhi7/Learning-From-Data/blob/master/assignment2/FullyConnectedNets.ipynb) is the IPython notebook of the same.
