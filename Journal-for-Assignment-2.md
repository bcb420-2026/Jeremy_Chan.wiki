### Objective
Record down steps and findings throughout the course of working on Assignment 2. 

***

### Duration
Estimated time: 24 hours

(Actual) time taken: 
- March 4th: 30 minutes


***

### Link to assignment

See the [raw Rmd file]() and the [html (formatted as a GitHub page)]().

***

### Obtain data (March 4th)
I realised that I didn't save the list of significant genes, so I went through my A1 file and found the dataframe that I used to construct the volcano plot. I then extracted the significant genes from each of the three main comparisons (TMZRT vs. Naive, UK-5099 vs. Naive, combination vs. Naive) and saved each of them into their own CSV files. I can also order these later for the ranked GSEA. Here's an example of the code I used to do this:
`significant_df <- volcano_df[volcano_df$Significant, ]`
`write_csv(significant_df, "Combo_vs_Naive_Significant_Genes.csv")`

***

### Conclusion

