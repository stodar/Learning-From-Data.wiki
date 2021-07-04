A radial basis function (RBF) is a real-valued function  whose value depends only on the distance from the origin, so that f(x) = f(||x||); or alternatively on the distance from some other point c, called a center, so that f(x,c) = f(||x-c||).

In the basic RBF model, each point of the dataset influences hypotheses h(x) based on its distance from point x.

**Standard form of RBF model:**

h(x) =  &sum;<sup>N</sup><sub>n=1</sub> w<sub>n</sub>exp(-&gamma;||x - x<sub>n</sub>||<sup>2</sup>)

Here, N = total number of points in the dataset

So, we need to calculate N unknown parameters (i.e., from w<sub>1</sub> to w<sub>N</sub>). This should ring alarm bells in our mind as number of parameters is closely related to the VC dimension; and higher the VC dimension, lesser the chances of good generalization.
So, in order to get good generalization, we can modify this simple RBF model; for calculating h(x), instead of considering the influence of N points, we choose K centers to represent those points.
<br/>Here, K<<N. Hence, we just need to calculate K unknown parameters.
 
&there4; h(x) =  &sum;<sup>K</sup><sub>k=1</sub> w<sub>k</sub>exp(-&gamma;||x - &mu;<sub>k</sub>||<sup>2</sup>)
<br/>Here, &mu;<sub>1</sub>, &mu;<sub>2</sub>,..., &mu;<sub>K</sub> are the K centers.

We choose the K centers using [Lloyd's algorithm](https://en.wikipedia.org/wiki/Lloyd%27s_algorithm).

**Comparing [SVM with RBF kernel](https://github.com/1siddhi7/Learning-From-Data/wiki/k.-Kernels) and RBF model with K centers**:

I have applied RBF model to predict India/non-India from (x, y) location of pixel in [this](https://github.com/1siddhi7/Learning-From-Data/blob/master/Bias-variance%20tradeoff/india_map.jpeg) image downloaded from Wikipedia. As dataset, I have used [india_map.npy](https://github.com/1siddhi7/Learning-From-Data/blob/master/Bias-variance%20tradeoff/india_map.npy) file created from the above mentioned image.
<br/>[Here](https://github.com/1siddhi7/Learning-From-Data/blob/master/rbf/rbf_k_centers.py) is the python implementation of the same.
<br/>Here I have taken K = 5896, (i.e., the number of support vectors obtained by training using SVM) and &gamma; = 177.82 (cross-validated value of &gamma; (gamma) obtained by training using SVM). I was able to get an accuracy score of 0.98 on the full dataset!

The following plot shows that this model performs very good classification for this data.

![decision_boundary](https://github.com/1siddhi7/Learning-From-Data/blob/master/rbf/decision_boundary_kcenters.png)

I also tried using different values of K (i.e., number of centers). For K = 200, I didn't get a good accuracy score. However, for K = 1000, I was able to get the same performance as compared to K = 5986. With increase in the value of K, the Lloyd's algorithm takes more number of iterations to converge.

The following plot shows the testing accuracy score with iteration number of Lloyd's algorithm:  


![plot.png](https://github.com/1siddhi7/Learning-From-Data/blob/master/rbf/1.png)
