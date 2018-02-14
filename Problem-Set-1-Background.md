Data for problem set 1. 

In this problem set we will be analyzing data from a paper that profiles cells from the human immune system in health and AML. We have truncated the data into four files. Each file contains count data for ~ 6000 genes across 1000-4000 cells. 

We have normalized the data to account for variability in mRNA capture between cells. For each cell in the data set, we divided all read counts in that cell by the total number of read counts collected in that cell. 

So if we have a cell with gene counts (g_1,...,g_n), we first calculate g_j/(sum_j g_j), and then we multiply this value by 10^6. We performed the same normalization for all cells in the data set. 

Then, we selected ~ 6000 genes in the middle of the gene expression range for analysis. 

https://www.nature.com/articles/ncomms14049

We placed five files into the code repository. Four of the files are data files, and the fifth file contains gene names. All files are compressed and in csv format. 

As a first order of business, please down-load these files and unzip them. 

