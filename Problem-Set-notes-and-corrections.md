General Issue: Problems 2 and 4 are both required. For optional problems, choose either 1 or 3. They are ordered by topic, so the optional problems are inter-leaved with the required. 

1) 

Website in problem one appears to not be working. This link should work: 

http://www.cell.com/molecular-cell/pdfExtended/S1097-2765(14)00563-2

1.5) Expect  means mean count number in a drop-seq measurement where sampling is 10%. 


2) 

https://docs.scipy.org/doc/numpy-1.12.0/reference/generated/numpy.random.poisson.html

For this problem, you can use the formula we derived to estimate the rate of a Poisson distribution from samples. 


4) We deposited the data on github without text to avoid problems with data loading. The file gene_names_class.csv has the gene names separately. 

In the data, columns are cells and rows are genes. 

Confidence interval estimates are returned by the gamma MLE packages, and you can use those estimates directly. You can use any language you like.  

For variance and standard deviation, calculate this for genes over the cell population. 

The zero values are a very interesting aspect of this data set. Try to develop a hypothesis by plotting histograms of gene values. Look at the mode and ask yourself whether this mode would typically generate zero values given p = .1 sampling. If not, what are these values. Keep in mind the population is a mixture of cell states--t-cells, b-cells, many different immune cell types. 

We are developing a very simplified mixture model of the population. A more appropriate but more sophisticated model would involve mixtures of gammas, poisons, or gaussians, but that is beyond the scope of this homework, so we are treating the zeros separately from the rest of the distribution. 

Next week we will perform dimensionality reduction on the same data set, so you will keep getting insight into its structure. 

If you are interested and looking for extensions, you can calculate the L1 or L2 distance between your estimates of P(g|health) and P(g|aml) on a gene by gene basis. 

