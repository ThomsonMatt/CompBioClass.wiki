Data for problem set 1. 

In this problem set we will be analyzing data from a paper that profiles cells from the human immune system in health and AML (acute myeloid leukemia). My group has been working with this data for the last few years to study changes in the cell populations within the immune system. The data was released publicly before the paper, and we are seeing this more and more. 

This is a fun data set to analyze because it has clearly defined labels and an interesting biological context for comparative analysis. The immune system is also interesting because there are so many different classes of cells with different functions. 

To ease logistics in this first single cell analysis experience, we have truncated the data into four files. Each file contains count data for ~ 6000 genes across 1000-4000 cells (cell number depends on patient was not truncated). 

We have normalized the data to account for variability in mRNA capture between cells. For each cell in the data set, we divided all read counts in that cell by the total number of read counts collected in that cell. So if we have a cell with gene counts (g_1,...,g_n), we first calculate g_j/(sum_j g_j), and then we multiply this value by 10^6. We performed the same normalization for all cells in the data set. 

Following this normalize, we selected ~ 6000 genes in the middle of the gene expression range for analysis. 

Here is the paper that was published along with the data. 
https://www.nature.com/articles/ncomms14049

We placed five files into the code repository. Four of the files are data files, and the fifth file contains gene names. All files are compressed and in csv format. 

As a first order of business, please down-load these files and unzip them. See if you can load them into your analysis platform of choice. It would also be great if you could look at the paper before class on Thursday. 

Also, the data is posted on this site from 10x genomics (along with other related and unrelated data). You can see the different formats people use to start and exchange the data by browsing. 

https://support.10xgenomics.com/single-cell-gene-expression/datasets
