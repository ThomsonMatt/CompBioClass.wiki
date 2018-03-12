General notes: one tip--when getting methods and code working--exploit sub-sampling. For both the bio and computational tracks, you can start small and get things working before scaling up the method. 

Note: the Aml1 data has some zero rows that you will need to remove before doing normalization, PCA, and tSNE. 


Computational Track: 

(1) Perplexity. 

- In your first pass at this method, just hard set sigma_I to a constant value across all points. It is a useful exercise to tune this value and see how the result changes. 

- Setting the perplexity directly is less challenging than it seems at first. The first thing to notice is that the perplexity is set on the raw input data and so just needs to be done once per run of SNE. 

To determine perplexity, note the following. For each point in the data set, you construct a matrix that encodes p(xi,xj), in the initial step of the method. This p(xi,xj) distribution depends on sigma_'I'. 

Once you have constructed this matrix, you can calculate the entropy of p(xi,xj) by just taking each row of the matrix and calculating. 

H = - Sum_j p(xi,xj) log2(p(xi,xj))

One important thing is that 0 * log(0) = 0. You can see this by checking the limiting behavior of x * log(x). 

If the perplexity is k, then H = log(k) (by their definition of k). 

To set the perplexity, you can simply do a little search for each row of the matrix. In fact, you can search quickly by scanning sigma values and then calculating the entropy of each matrix row at the same time--if you just calculate the entropy of each row through matrix operations. 

https://www.cs.toronto.edu/~fritz/absps/sne.pdf

http://www.jmlr.org/papers/volume9/vandermaaten08a/vandermaaten08a.pdf

Bio track: 

Make sure to look at the paper that the data came from. They have a bunch of tSNE plots in that paper which will give you some guidance about geometry and biology. 


This is what my 2D PCA projection looks like. 

CompBioClass/FinalExam/Screen Shot 2018-03-11 at 10.54.38 PM.png
This file is on Code under final exam on this site. 
