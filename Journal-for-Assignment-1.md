### Objective
Record down steps and findings throughout the course of working on Assignment 1. 

***

### Duration
Estimated time: 24 hours

(Actual) time taken:
* Jan 28th: 5:45pm to 6pm
* Feb 7th: 3:30pm to 8pm
* Feb 7th: 10pm to 1:30am
* Feb 8th: 11am to 4:30pm

Total: 16 hours

***

### Link to assignment

See the (raw Rmd file)[https://github.com/bcb420-2026/Jeremy_Chan/blob/main/A1_JeremyChan.Rmd] and the (html (formatted as a GitHub page))[https://bcb420-2026.github.io/Jeremy_Chan/A1_JeremyChan.html].

***

### Dataset Selection
* There was a note on the instruction page that we can use the GEOMetadb package that we worked on during class before to search for a dataset. I didn't want to use it because I found it confusing when I was working on it during the last exercise ([see the GEOMetadb journal entry](https://github.com/bcb420-2026/Jeremy_Chan/wiki/GEOmetadb-tutorial)).
* Instead, I opted to search through GEO datasets on the [NCBI portal](https://www.ncbi.nlm.nih.gov/gds).
* I want to make sure that my dataset uses RNA-seq because the professor mentioned that it would be the easiest kind of dataset to work with.
* I also want to work with glioblastoma (GBM) data because my current thesis project is also about GBM, specifically tumour recurrence.
* I used the search `rna-seq & glioblastoma & recurrent` to find datasets.
* I found my dataset ([GSE253464](https://www.ncbi.nlm.nih.gov/gds/?term=GSE253464[Accession])), 5th one that came up
* Seems to have 3 replicates for each condition, from last year (2025), uses human tissue, and the experiment seems interesting --> fits the requirements for dataset
* Put the link to the dataset as well as the [associated paper](https://pubmed.ncbi.nlm.nih.gov/39798085/) on the Wiki!

### Introduction to study
* I read the [paper](https://pubmed.ncbi.nlm.nih.gov/39798085/) and then extracted the important information such as the treatment conditions and the aim of the study to ensure I answer the questions that are outlined in the assignment outline
* Genes of interest: MPC1/MPC2 (mitochondrial pyruvate carrier components), PDH and PC (regulating acetyl‑CoA production), and NEUROD1 and DCX (neural differentiation markers)
* Aim of the study: To show that, after standard temozolomide plus radiation (TMZ‑RT) treatment in glioblastoma, upregulated MPC drives a metabolic state that suppresses NEUROD1/DCX‑mediated differentiation and maintains aggressive, stem‑like cells, and that inhibiting MPC can reverse this state and reduce recurrence
* Treatment conditions tested: Therapy‑naive GBM vs GBM exposed to a 5‑day concurrent TMZ‑RT regimen (with recovery), plus metabolic interventions using the MPC inhibitor UK‑5099 on post‑TMZ‑RT cells

### Installing relevant packages
* I'm going to do this section last, adding packages here to keep track of them as I go through the assignment
* Packages used: GEOquery, readr, rmarkdown, dplyr, biomaRt, edgeR, ggplot2, tidyr, patchwork, tibble, ggrepel, ComplexHeatmap, circlize, (BiocManager)

### Obtaining, cleaning, and mapping data
* Going to pull the data and use a method similar to what was in the in-class exercises
* Use file.exists() to check if the data is already pulled to avoid duplicating
* Removing chromosomal position, strand information, and gene length from the dataset because it won't be relevant for the upcoming tasks of DE
* Check outlier genes by visual examination: use the ascending/descending filters on RStudio when viewing the dataframe to see if there are any irregularities
* Won't remove lowly expressed genes for now, I'll remove them in the normalisation stage using the method that we learned in the in-class exercises
* Check outlier samples by using library sizes: all should have somewhat around the same library size
* Dataset already has HGNC symbols? I will still demonstrate mapping though, maybe map to ensembl gene IDs
* There's some genes that don't have ensembl gene IDs but I won't remove them because HGNC is more regularly updated - removing them might reduce the ability to find functions of novel genes, even if they aren't the genes of interest in the paper

## Normalisation of data
* Choosing TMM because:
> This is bulk RNA-seq count data, and TMM is one of the most standard normalization methods for bulk RNA-seq
> TMM adjusts for library size differences (some samples have more reads)
> TMM also corrects for composition bias, meaning a few super highly expressed genes won’t “steal” reads and distort scaling
> It’s robust because it trims out extreme genes before computing scaling factors (so the normalization isn’t driven by outliers)
> It assumes most genes aren’t DE, which is a reasonable assumption for this dataset (not like a global shift experiment)
> It’s widely used in RNA-seq differential expression because it balances not overcorrecting while still controlling false positives
> RPKM/FPKM is not ideal for DE since it’s not designed for count-based negative binomial models, and doesn’t handle composition bias well
* Filtering out lowly expressed genes filtered out 28,154 genes! Now only left with 15,630 genes across 12 samples for DE analysis
* Wouldn't plot with original data? Had to convert it to long format - asked ChatGPT for fix
* I remembered there was an R package where we could plot the ggplots side-by-side, edit: patchwork! I will use this package to make the boxplots next to each other for easier comparison
* Boxplots look a lot better after normalisation - the mean in the IQR is essentially equal across all samples, confirms TMM was a good way to normalise?
* Density plot shows similar change - we can see lots of lowly expressed genes are filtered out here

## Differential expression analysis
* Plot MDS first to make sure that we are grouping properly using treatment - looks good!
* Selecting edgeR's quasi-likelihood framework because it seems the most reasonable downstream after we normalised with edgeR's TMM algorithm
* Using FDR as the multiple hypothesis correction method - Bonferroni correction might be too conservative in this case where we have so many genes
> Picking 0.05 for p-value and FDR thresholds since it's the most standard
* Had to do some research to find that ggrepel is used to highlight the genes in the volcano plot - looks good now!
* Heatmaps also look good, I tested with the ggheatmap but I didn't like how I couldn't edit the axis titles - ComplexHeatmap looks better

***

### Conclusion
I enjoyed working on this assignment! I've been working a lot with methylation data in my research project, so having the chance to work with bulk RNA-seq data is pretty interesting and I learnt a lot about how to work with the data. I think the in-class exercises really helped me understand how to work with the packages and what kind of methods to choose.
