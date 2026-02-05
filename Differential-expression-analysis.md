### Objective
Familiarise myself with differential expression analysis using the tutorial given in class.

***

### Duration
Estimated time: 1 hour

(Actual) time taken: 1 hour

***

### Link to worked tutorial
The filled in tutorial can be found here ([Rmd]() and [html]()).

***

### Chapter 1
Three DE workflows:
1. limma-voom,
2. edgeR (quasi-likelihood),
3. DESeq2

### Chapter 3: QC and filtering
* Filtering lowly expressed genes using `filterByExpr()`, has a design matrix
* Then, normalising using TMM `calcNormFactors()`

### Chapter 4 + 9: limma-voom
* Structure of limma-voom: raw counts -> transforms to log2-CPM -> fits linear model + empirical Bayes moderation

### Chapter 5 + 10: edgeR
* Structure of edgeR: raw counts -> estimate dispersions -> fit QL GLM -> perform QL F-tests

### Chapter 6 + 11: DESeq2
* For RNA-seq count data (integer count data - not estimated)
* If TPM (or RPKM, FPKM) - use limma because edgeR and DESeq2 both require raw counts

***

### Conclusions
I think this was a good introduction on how to perform differential expression analysis - I definitely know the steps now. I think choosing which one to use is still a little confusing, but I will revisit this when working on Assignment 1 to get some reference on how I should perform it. 