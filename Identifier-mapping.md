### Objective
Familiarise myself with identifier mapping using the tutorial given in class.

***

### Duration
Estimated time: 1 hour

(Actual) time taken: 2 hours

***

### Link to worked tutorial
The filled in tutorial can be found here ([Rmd](https://github.com/bcb420-2026/Jeremy_Chan/blob/main/in_class_exercises/id_mapping/id_mapping_worked.Rmd) and [6.1 html](https://github.com/bcb420-2026/Jeremy_Chan/blob/main/in_class_exercises/id_mapping/docs/chapter-6.1-exercise-1.html), [6.2 html](https://github.com/bcb420-2026/Jeremy_Chan/blob/main/in_class_exercises/id_mapping/docs/chapter-6.2-exercise-2.html)).

***

### Chapter 5 - Worked tutorial
Getting a timeout error when running the map in Chapter 4.8? 
* FIXED: typed in wrong cache file name!

When trying to use dplyr's select() to only select for the gene_id column, error that shows could not find inherited method
* FIXED: use dplyr::select(), there are other packages with function select() that shadows it

### Chapter 6.1 - Exercise 1
* 20 IDs becomes 19 IDs after mapping? ENSG00000238009 disappears from the map for some reason, even though it is included in the query?
* There are a few IDs that **do not** have HGNC symbols associated with them

### Chapter 6.2 - Exercise 2
* Contrasting from the dataset in Exercise 1, there are no version codes in the gene IDs. The column is also called 'Gene_id' instead of 'gene_id', so make sure to check capitalisation of column names if code isn't working
* All IDs have HGNC symbols associated with them

### Chapter 6.3
* Yes, but ensure that the correct GEO record is being pulled
* Also, need to ensure that column names are consistent, otherwise the code needs to change a little

***

### Conclusions
Definitely more comfortable with working with biomaRt and mapping now! I think this method works a lot better compared to the SQL queries that we were trying to do in the GEOMetaDb tutorial. There are still a few things I'm confused about, like why one of the IDs disappeared after mapping? I'm thinking it might be because that ID doesn't exist?