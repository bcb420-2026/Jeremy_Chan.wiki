## Course info (January 19th, 2026)

### Objective
Familiarise myself with the basic course info (setting up journals, plagiarism, etiquette, etc)

***

### Duration
Estimated time: 2 hours

(Actual) time taken: 2 hours

***

### 2. Wiki - Editing
**2.5.5. Special characters on Wikitext**

For signing comments on discussion pages:
* Three tildes gives username - ~~~
* Four tildes gives username + date/time - ~~~~
* Five tildes gives date/time alone - ~~~~~

**2.8. Task 2**

* Not sure how to add category tag? (referred back to 2.5.11 but not sure which category exists
* [[Category:BCB410_2026]] just sends me to create a new page

### 3. Your Course Journal
**3.3. Objective**

* State objective by writing in one brief sentence what the activity is supposed to achieve

**3.4. Estimate duration**

* Record initial estimate of work hours, and how many hours was actually taken

**3.5. What to document**

* Document procedure - detailed enough so that someone can reproduce what you have done
* Static data (eg. accession numbers) do not change over time; can just note or link to the relevant page
* Variable data (eg. BLAST search) change over time; record data to be able to reproduce at a later time
* Analysis results get recorded as well but be selective about what is important
* Conclusion - what is your interpretation of what the data means in the context of your objective?
* Next steps - logically what is the next step? Include a link to it as well

***

## R basics

### Objective
Review the basics of coding in R and what coding style to adhere to throughout the course

***

### Duration
Estimated time: 2 hours

(Actual) time taken: 2 hours

***

### 7. R scalars and vectors

**7.2. R data types**

* Scalar items are single values
* Vectors are ordered sequences of vectors (must all have same data type)
* Matrices are vectors for which one or more dimensions have been defined
* Data frames are spreadsheet-like objectives; columns are vectors and must all be the same length but can hold different data types
* Lists can contain items of any type and any kind (matrices, functions, data frames, other lists)

**7.15. Matrices and higher-dimensional objects**

* rbind() = combine two matrices by row
* cbind() = combine two matrices by column
* m[3, 2] - element at row == 3, column == 2

### 10. Subsetting and filtering R objects

**10.2. Subsetting**

* plasmidData$Name[plasmidData$Size > 3000] - the names of plasmids that have sizes greater than 3000
* plasmidData[order(plasmidData$size), ] - returns the data frame but in increasing order by its size
* grep() - matches substrings in strings and returns a vector of indices; eg. grep("Tet", plasmidData$Marker) returns [1] 2, 3
* plasmidData[grep("Tet", plasmidData$Marker), ] - returns the rows that have Tet in their markers
* plasmidData[grep("Tet", plasmidData$Marker), "Ori"] - only returns the Ori column of the rows that have Tet in their markers

### 11. Control structures of R

**11.2.7. seq_along() vs. range**

* seq_along() generates a sequence of integers from 1 to the length of a given object
* can do the same thing with range (:) - eg. 1:length(v5)

***

## Bioinfo basics

### Objective
Review the basics of bioinformatics, its databases and analyses

***

### Duration
Estimated time: 2 hours

(Actual) time taken: 2 hours

***

### 2. Abstractions for Bioinformatics

* Abstracting biology = creating concepts which map to biological entities which we can represent in a computer
* Manipulating its representation
* eg. Polymer - 20 letter amino acid code | Molecular conformation - XYZ coordinates, matrices | Molecular interactions - Node-edge graphs

## Conclusions

Overall, I feel more confident in completing the assignments because it was a good refresher of previous content that I've seen before. I specifically found the slides part of the Bioinfo basics helpful because they included good visuals to consolidate the information that would be confusing otherwise (ex. abstractions). I also appreciate the reminder of the full disclosure plagiarism policy and how to best adhere to it (ex. the terms that were provided). 