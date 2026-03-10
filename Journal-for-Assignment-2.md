### Objective
Record down steps and findings throughout the course of working on Assignment 2. 

***

### Duration
Estimated time: 24 hours

(Actual) time taken: 14 hours
- March 4th: 30 minutes
- March 7th: 6 hours
- March 8th: 4 hours
- March 9th: 2 hours
- March 10th: 1.5 hour

***

### Link to assignment

See the [raw Rmd file]() and the [html (formatted as a GitHub page)]().

***

### Obtain data (March 4th)
- I realised that I didn't save the list of significant genes, so I went through my A1 file and found the dataframe that I used to construct the volcano plot. I then extracted the significant genes from each of the three main comparisons (TMZRT vs. Naive, UK-5099 vs. Naive, combination vs. Naive) and saved each of them into their own CSV files. I can also order these later for the ranked GSEA, as well as construct separate lists of up- and down-regulated genes for the ORA. Here's an example of the code I used to do this:
`significant_df <- volcano_df[volcano_df$Significant, ]`
`write_csv(significant_df, "Combo_vs_Naive_Significant_Genes.csv")`

### Thresholded over-representation analysis (March 7th)
- I initially wanted to do the ORA for all three comparisons but I feel like this would've made my analysis and interpretation really long and out of the assignment's scope, so I decided to instead focus on the comparison with the combination treatment condition (TMZRT + UK5099 vs. Naive) as I feel like this comparison alone will be able to capture the main point of the study
- Did some research on the [g:Profiler website](https://biit.cs.ut.ee/gprofiler/page/docs) to understand which sources to choose; I also based my choices off of what we did in the in-class exercise

### Non-thresholded over-representation analysis (March 8th)
- I prepared the .rnk file using this code:
`combo_naive_rnk <- combo_naive_sig_genes %>%`
  `arrange(logFC) %>%`
  `dplyr::select(gene, logFC)`
`write.table(combo_naive_rnk, "Combo_vs_Naive_Ranked_Genes.rnk", sep = "\t", row.names = FALSE, col.names = FALSE)`
- I tried using the gmt file from the most recent release on the [Bader Lab website](https://download.baderlab.org/EM_Genesets/) (March_02_2026/), but it gave me a weird error when I tried to run GSEA, for example:
`GeneSets should have unique names. The lookup is case INsensitive. Found duplicate name: Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_02_2026_symbol.gmt#DRUG RESISTANCE OF KIT MUTANTS%REACTOME DATABASE ID RELEASE 95%9669937.`
- So, I'm going to use the gmt file from the next most recent release (September_01_2025/) instead, as that gave me no errors when I ran it on the same exact code
- I also noticed here that I should get the full list of genes from A1, instead of the genes that have FDR < 0.05 since we're running a fully non-thresholded analysis

### Visualize your Gene set Enrichment Analysis in Cytoscape (March 8th)
- I didn't have the normalised RNAseq expression counts exported into a file (one of the things that is optional but recommended) when building an enrichment map
- I went back into A1 and exported the normalised expression counts like this:
`naive <- normalised_counts[, 1:3] # columns 1 to 3 are the naive samples` 
`combo <- normalised_counts[, 7:9] # columns 7 to 9 are the combo treatment samples`
`expression <- cbind(naive, combo) %>%`
  `as.data.frame()`
`write_delim(expression, "Combo_vs_Naive_Normalised_RNAseq_Counts.txt")`
- I also made a .cls file by following the instructions found [here](https://cloud.genepattern.org/gp/pages/protocols/ClsFiles.html)
- Started with the default settings for building the network but I found that there was a lot of smaller networks (and clusters after clustering)
- I wanted to make the analysis tighter so I made the node FDR (from 0.05 to 0.01) and edge cut-off (from 0.425 to 0.68) smaller

***

### Conclusion
This assignment was fun! I liked being able to see a visual representation of the pathways in Cytoscape and also interpreting why or why not our results matched the original study, then finding other papers that were able to back up the pathways that weren't mentioned originally. I definitely think the in-class exercises were very useful again, but I think I could've possibly added more figures to back up what my report is trying to convey.
