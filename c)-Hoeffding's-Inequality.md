Hoeffding's inequality is an inequality that can be used to prove that learning is actually feasible!

While this [lecture](https://www.youtube.com/watch?v=MEG35RDD7RA&hd=1) explains in detail the connection of hoeffding's inequality to learning, I have made an attempt to practically illustrate the hoeffding's inequality in this page.

**But what is Hoeffding's inequality?**

Consider a simple experiment:

Consider a bin that contains red and green marbles. The proportion of red and green marbles in the bin is such that if we pick a marble at random, the probability that it will be red is &mu; and that it will be green is 1-&mu;. We assume that the value of &mu; is unknown to us.<br/>
We pick a random sample of N independent marbles(with replacement) from this bin and observe the fraction &nu; of red marbles within the sample.<br/>
Can &nu; tell us anything about mu;?

Hoeffding's inequality quantifies the relationship between &mu; and &nu;. It states that for any sample size N,

P[|&nu;-&mu;|>&epsilon;] &le; 2e<sup>-2&epsilon;<sup>2</sup>N</sup>     for any &epsilon; > 0.

Here P[e] denotes the probability of an e. Putting inequality in words, it says that as the sample size N grows, it becomes exponentially unlikely that &nu; will deviate from &mu; by more than tolerance &epsilon;.

[Here](https://github.com/1siddhi7/Learning-From-Data/blob/master/hoeffding-s%20inequality/hoeffding.py) is the python implementation of the same.

I have considered a bin with 3000 marbles. Also, in the python implementation, I have taken 0 for red marble and 1 for green marble and calculated the probabilities accordingly. I have repeated the process of picking up a sample from the bin 100 times for each sample size to calculate &nu;<sub>avg</sub> in the following plot.

![plot for hoeffding's inequality](https://github.com/1siddhi7/Learning-From-Data/blob/master/hoeffding-s%20inequality/hoeffding.png)

In this plot, the error bars represent the standard deviation of &nu; about &mu;. It can be observed from the above plot that with an increase in the sample size, &nu;<sub>avg</sub> approaches &mu; and the standard deviation also decreases significantly.