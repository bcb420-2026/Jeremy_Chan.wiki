### Objective
Familiarise myself with g:Profiler (how to use the web interface, how to interpret the results)

***

### Duration
Estimated time: 1 hour

(Actual) time taken: 

***

### Link to worked tutorial
No worked tutorial for this exercise.

***

Using the parameters:
- Data sources: Reactome, GO biological process, and Wiki pathways
- Multiple hypothesis testing - Benjamini-Hochberg FDR

1. What is the top term returned in each data source?
- GO biological process: immune system process
- Reactome: Immune System
- WikiPathways: TYROBP causal network in microglia

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
- GO biological process: 2871
- Reactome: 2085
- WikiPathways: 60

3. How many genes from our query are found in the above genesets?
- GO biological process: 291
- Reactome: 217
- WikiPathways: 27

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
- GO biological process: Yes - changed to 'antigen processing and presentation', 116 terms, 42 queries matched
- Reactome: Yes - changed to 'Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell', 182 terms, 46 queries matched
- WikiPathways: No

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
- There are various types of ovarian cancer including high-grade serous ovarian carcinoma (HGSOC), low-grade serous ovarian carcinoma (LGSOC), clear cell carcinoma (CCC) and more [[Köbel & Kang, 2022]](https://pmc.ncbi.nlm.nih.gov/articles/PMC8774015/#abstract1). For this analysis, I will assume that 'ovarian cancer' refers to HGSOC, as it is the most common type of ovarian cancer
- The four ovarian cancer expression subtypes for HGSOC are immunoreactive, mesenchymal, proliferative, and differentiated [[Köbel & Kang, 2022]](https://pmc.ncbi.nlm.nih.gov/articles/PMC8774015/#abstract1)
- The top term in each source, even after restriction of gene set size with the exception of GO:bp, is related to the immune system and the pathways within it
- For example, the top term in WikiPathways (TYROBP causal network in microglia): TYROBP is a gene that encodes a transmembrane immune signalling adaptor (https://www.ncbi.nlm.nih.gov/gene/7305)[https://www.ncbi.nlm.nih.gov/gene/7305]
- Therefore, I think this gene list represents the **immunoreactive subtype of HGSOC**

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?
- In GO biological process: top three terms by corrected p-value that have TFEC annotated are: 'response to stimulus', 'response to stress', 'cellular response to stimulus'

***

### Conclusions
Learnt how to use the web verison of g:Profiler! I think the website has some useful diagrams that are easily accessible, like the volcano plot in the 'Overview' section that separates each source selected, and you can hover over each dot to find out the gene name and its corrected p-value. However, I do think working with g:Profiler in R would be way more useful when considering downstream analyses and ease of modifying parameters/settings. Both good but I think I would use each in different scenarios.