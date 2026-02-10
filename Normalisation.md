### Objective
Familiarise myself with data normalisation using the tutorial given in class.

***

### Duration
Estimated time: 1 hour

(Actual) time taken: 1.5 hours

***

### Link to worked tutorial
The filled in tutorial can be found here ([Rmd](https://github.com/bcb420-2026/Jeremy_Chan/blob/main/in_class_exercises/normalization/06-exercises.Rmd) and [html](https://github.com/bcb420-2026/Jeremy_Chan/blob/main/in_class_exercises/normalization/docs/exercises.html)).

***

### Chapter 6.1 - Exercise 1
* Added safe_read() to supp_functions.R so I can source all the required functions at once
* plot_box() and plot_density() are changed in supp_functions.R to add colours to represent the different variables!
* Scaling by CPM in this case

### Chapter 6.2 - Exercise
* Has a lot more samples than Exercise 1! Also a lot more different variables
* The variables are named differently as in Exercise 1, so I have separated the plot_box() and plot_density() into 1 and 2
* Design matrix variables are named after what is in the [GEO record](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE122380) - human cell lines and timepoints

***

### Conclusions
Working through this exercise definitely taught me the different normalisation methods and the packages that I can utilise to do normalisation for RNA-seq. However, I still am a little confused on which one to choose depending on my data (ex. CPM vs TPM). I am definitely more confident at plotting this type of data though.