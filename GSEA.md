### Objective
Familiarise myself with GSEA (non-thresholded pre-ranked analysis) and how to use it on R 

***

### Duration
Estimated time: 1 hour

(Actual) time taken:  1 hour

***

### Link to worked tutorial
The Rmd used to worked through the steps can be found [here](https://github.com/bcb420-2026/Jeremy_Chan/blob/main/in_class_exercises/gsea/gsea.Rmd).

***

1. Explain the reasons for using each of the above parameters.
- Maximum geneset size of 200: very large gene sets may be too general and appear enriched just because they encompass a large number of genes, limiting the gene set size will result in more specific pathways
- Minimum geneset size of 15: very small gene sets may be affected by false positives and appear enriched mistakenly, limiting the gene set size will avoid these false positives
- Gene set permutation: helps control false positives by estimating how likely the enrichment score is occurring purely by chance

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:

Using NES (normalised enrichment score) as the measure for top gene set:
- Mesenchymal: 'HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION'
- Immunoreactive: 'HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE'


3. What is its pvalue, ES, NES and FDR associated with it?
- Mesenchymal: p-value 0.0, ES 0.86, NES 2.55, FDR 0.0
- Immunoreactive: p-value 0.0, ES -0.85, NES -2.93, FDR 0.0


4. How many genes in its leading edge?

Leading edge genes are the ones that have core enrichment:
- Mesenchymal: 85
- Immunoreactive: 23


5. What is the top gene associated with this geneset?
- Mesenchymal: FBN1
- Immunoreactive: GBP4

***

### Conclusions
This really helped solidify my knowledge on how to run GSEA in R and how to interpret the results properly. Also, it gave me a glimpse of how to modify the many parameters that GSEA has. I'm confident that I'll be able to use this properly for A2.