### Objective
Record down steps and findings throughout the course of working on Assignment 2. 

***

### Duration
Estimated time: 24 hours

(Actual) time taken: 
- March 4th: 30 minutes
- March 7th: 5pm start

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


***

### Conclusion

