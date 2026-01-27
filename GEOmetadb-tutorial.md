## GEOmetadb tutorial (January 21st, 2026)

### Objective
Learn where to find expression datasets, and how to find the metadata using the `GEOmetadb` package in R.

***

### Duration
Estimated time: 1 hour

(Actual) time taken: 2 hours

***

### Link to worked tutorial
The worked tutorial with all code can be found [here](https://github.com/bcb420-2026/Jeremy_Chan/blob/main/in_class_exercises/using_geometadb/geometadb-tutorial.Rmd).

***

### Chapter 2: GEO Datatypes
* Gene Expression Omnibus (GEO): [https://www.ncbi.nlm.nih.gov/geo/](https://www.ncbi.nlm.nih.gov/geo/)

Data is organised in several related entities:
* GSE (series): links related samples and describes study; may include raw files
* GSM (sample): per-sample description and data; each GSM belongs to exactly one GPL
* GPL (platform): array/sequencer description
* GDS (dataset): curated collections of comparable samples on same platform with uniform processing

### Chapter 4: Exploring Platforms (GPL)
How many platforms exist, and what technologies do they use?
* 25,880 platforms
* 18 unique technologies (tissue, spotted peptide/protein, spotted oligonucleotide, spotted DNA/cDNA, SARST, SAGE_Sau3A, SAGE_Rsal, SAGE NlaIII, RT-PCR, other, oligonucleotide beads, MS, MPSS, mixed spotted oligonucleotide/cDNA, in-situ oligonucleotide, high-throughput sequencing, antibody)
* Most platforms use high-throughput sequencing (~10,000) and in-situ oligonucleotide (~7,500)

* When we restrict to human-only, in-situ oligonucleotide has the most platforms (~2,500)

### Chapter 5: Finding datasets of interest
Goal: RNA-seq, human, recent (last ~3 years), and with sufficient samples.

`sql <- paste(
  "SELECT DISTINCT gse.title, gse.gse, gpl.title",
  "FROM gse JOIN gse_gpl ON gse_gpl.gse = gse.gse",
  "JOIN gpl ON gse_gpl.gpl = gpl.gpl",
  "WHERE gpl.technology = 'high-throughput sequencing'"
)`

`rs <- dbGetQuery(con, sql)`
* Looking for distinct platforms that use high-throughput sequencing
* Returns 61,489 entries

`sql <- paste(
  "SELECT DISTINCT gse.title, gse.gse, gpl.title, gse.submission_date",
  "FROM gse JOIN gse_gpl ON gse_gpl.gse = gse.gse",
  "JOIN gpl ON gse_gpl.gpl = gpl.gpl",
  "WHERE gse.submission_date > '2022-01-01' AND",
  "gpl.organism LIKE '%Homo sapiens%' AND",
  "gpl.technology LIKE '%high-throughput seq%'"
)`

`rs <- dbGetQuery(con, sql)`
* Adding recency, and subsetting for only humans
* Returns 3,202 entries

* Can also add keyword for series (ex. ovarian)
* Require a supplementary file that includes counts
* Require a minimum number of samples per series

## Chapter 6: Exercises to inspect specific GEO series
**GSE IDs:** "GSE201427","GSE166530","GSE162183","GSE186458"

**Questions per GSE:**
1. What type of data is it?  Describe it. (platform technology; e.g., high-throughput sequencing, array)
2. What disease or model is it using? (infer from series title/summary/platform organism)
3. How many samples are there? What type of data is associated with the record?
4. How many control and how many disease?
5. Can you find out any information about the GEO dataset - GSE264108. Why or why not?

### GSE201427:
1. High-throughput sequencing
2. Homo sapiens (humans)
3. 8 samples; RNA-seq data
4. 5 control, 3 disease

### GSE166530:
1. High-throughput sequencing
2. Homo sapiens (humans)
3. 41 samples; RNA-seq data
4. 5 control, 36 disease

### GSE162183:
1. High-throughput sequencing
2. Homo sapiens (humans)
3. 6 samples; scRNA-seq data
4. 3 control, 3 disease

### GSE186458:
1. High-throughput sequencing
2. Homo sapiens (humans)
3. 253 samples; methylation data
4. 205 control (healthy), 0 disease (study is not related to a specific disease)

5. Yes, information on GSE264108 is available through the link above.

Note: some information for GSE entries were found through searching on the link. Code used is below, for some reason some GSEs do not show up?
`sql <- paste(
  "SELECT DISTINCT gse.title, gse.type, gse.gse, gpl.gpl, gpl.title, gpl.technology, gpl.organism, gsm.gsm, gsm.title", 
  "FROM gse",
  "JOIN gse_gpl ON gse_gpl.gse = gse.gse",
  "JOIN gpl ON gse_gpl.gpl = gpl.gpl",
  "JOIN gse_gsm ON gse_gsm.gse = gse.gse",
  "JOIN gsm ON gse_gsm.gsm = gsm.gsm"
)
rs <- dbGetQuery(con, sql)

gse <- rs[rs$gse == "GSE264108", ]`

***

### Conclusions
I feel more confident using the GEO database on NCBI, but I do feel like I need more practice with using the GEOmetadb package. Specifically, I think I need to do a refresher on SQL queries as I wasn't too sure how to search for specific things and how to debug when some GSEs were not appearing. I feel like it's something to do with the JOINs but I'm not sure how to approach the problem. I will attempt to debug this before I begin the assignments.