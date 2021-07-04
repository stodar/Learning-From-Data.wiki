The out of sample error of a model can be decomposed into two different error terms; namely bias and variance. There is a tradeoff between a model’s ability to minimize bias and variance.

**What is bias?**

Bias is the difference between the average prediction of our model and the correct value which we are trying to predict. Model with high bias pays very little attention to the training data and oversimplifies the model (underfitting).

**What is variance?**

Variance is the variability of model prediction for a given data point or a value which tells us spread of our data. Model with high variance pays a lot of attention to training data and does not generalize on the data which it hasn’t seen before (overfitting).

I have analyzed the bias-variance tradeoff for the K-nearest neighbors model that I used to predict India/non-India from (x, y) location of pixel in [this](https://github.com/1siddhi7/Learning-From-Data/blob/master/Bias-variance%20tradeoff/india_map.jpeg) image downloaded from Wikipedia. As dataset, I have used [india_map.npy](https://github.com/1siddhi7/Learning-From-Data/blob/master/Bias-variance%20tradeoff/india_map.npy) file created from the above mentioned image. [Here](https://github.com/1siddhi7/Learning-From-Data/blob/master/Bias-variance%20tradeoff/bias_variance.py) is the python implementation of the same.

As expected, with an increase in model complexity (i.e. with an increase in k), bias decreases and variance increases.

**The plot of bias vs. k:**

![bias.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/Bias-variance%20tradeoff/bias.png)  

**The plot of variance vs. k:**

![variance.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/Bias-variance%20tradeoff/variance.png)