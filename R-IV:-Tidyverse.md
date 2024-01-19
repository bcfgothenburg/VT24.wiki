_Course: VT24 R programming (SC00035)_
<hr>


# Background

``Tidyverse`` is a powerful set of tools used for data manipulation and visualization, including tools like ``dplyr`` and ``ggplot2``. 
``dplyr`` is used to manipulate data by filtering, sorting, and summarizing a dataset.

``Data preparation and preprocessing`` is done to prepare data for further analytics/visualization.
Majority of the time is spent on this rather than analytics (about 50-80% of the time).
Tidy data makes data manipulation, modelling and visualization easier.
Tidying your data means storing it in a consistent form. When your data is tidy, each column is a variable, and each row is an observation. 
Once you have tidy data, a common first step is to transform it. 
Transformation includes narrowing the observations of interest (data from a certain year, all cars with a certain color), 
creating new variables that are functions of existing variables (like computing BMI from height and weight), and calculating summary statistics (like counts or means). Together, tidying and transforming are called wrangling.

# dplyr basics

Tidyverse piping `%>%`,
`dplyr::%>%`, passes object on left hand side as first argument (or . argument) of function on righthand side. 
``Piping`` with `%>%` makes code more readable, e.g.:

```r
iris %>%
  group_by(Species) %>%
  summarise(avg = mean(Sepal.Width)) %>%
  arrange(avg)
```
This can be interpreted as use dataset ``iris``, group it on ``Species``, use the summarise function to calculate the mean Sepal Width (variable avg) and arrange/sort it on the new variable avg. 

``dplyr`` is used for data manipulation - more info at https://dplyr.tidyverse.org/:

* **mutate()** adds new variables that are functions of existing variables
* **select()** picks variables based on their names.
* **filter()** picks cases based on their values.
* **summarise()** reduces multiple values down to a single summary.
* **arrange()** changes the ordering of the rows.

These all combine naturally with `group_by()` which allows you to perform any operation “by group”.

If you need help just use the help function or simply `?`, i.e. `?mutate`. By scrolling down to the examples for the functions you have a good way to learn how to use the funcions.

So lets start the first data wrangling with tidyverse excersise!

Good Luck\!

# Get started

First install and load the ``tidyverse`` package if you haven't yet:

```r
install.packages("tidyverse")
library(tidyverse)
install.packages("broom")
library(broom)
```

**E1). Get to know the data in the dataset ``mtcars`` by using the following code:

```r
?mtcars
head(mtcars)
summary(mtcars) # base R way
tidy(mtcars)    # broom/tiverse way
```

**E2)** Use the `filter` function to select all cars with 6 cylinders (variable ``cyl``) in the dataset ``mtcars``. _HINT: use `?filter` to see an example._

**E3)** Use the `filter` function to select all cars with 6 cylinders (variable ``cyl``) that can drive more than 20 miles per gallon (variable ``mpg``) in the dataset ``mtcars``.

**E4)** Use the `select` function to select variable cyl and gear in the dataset mtcars. _HINT: use `?select` to see an example._

**E5)** Use the `select` function to select the first five variables and the last in the dataset ``mtcars``. _HINT: use `:` to select all variables between two variables._

**E6)** Use the `mutate` function to create a new variable called ``mpg_hp_ratio`` which is the ratio of ``mpg`` and ``hp`` in the dataset ``mtcars``. _HINT: use `?mutate` to see an example._

**E7)** Use the `mutate` function to convert variable ``am`` (automatic or manual gearbox) to a factor in the dataset mtcars and sort the dataset on horsepower (variable ``hp``) with highest values first. _HINT: use `?arrange` to see an example._

**E8)** Use the `group_by` and `summarise` functions to calculate the mean horsepower (variable ``hp``) grouped by number of cylinders (variable ``cyl``) in the dataset ``mtcars``. _HINT: use `?group_by` and `?summarise` to see examples._

**E9)** Combine what you have learned in the last exercise: Use the `mutate` function to create a new variable called ``mpg_hp_ratio`` which is the ratio of ``mpg`` and ``hp`` in the dataset ``mtcars``.

Use the `group_by` and `summarise` functions to calculate the mean ratio of ``mpg`` and ``hp`` (variable ``mpg_hp_ratio``) grouped by number of cylinders (variable ``cyl``) and also create a new variable ``n`` for the number of cases in each group. _HINT: use `?n()`._
Lastly use the `filter` function to select the cases with mean mpg_hp_ratio above 0.15 and n `>` 10.

_**What do you have left?**_

 
## More data management

**E1)** **Remove duplicated rows in your dataset** using the `distinct` function.
First create duplicated sample data by running:

```r
test_data <- rbind(mtcars, mtcars)
```
which binds two identical datasets together.

Check the number of rows in the data frame by using the command `nrow` and remove the duplicated rows by using the `distinct` function. Use `nrow` again to check it worked. _HINT: use `?distinct` to see an example._

**E2)** **Missing values**. First create some sample data:
```r
df <- data.frame(A = c(2,NA,9,NA),                 
                 B = c(4,NA, 55,66),                 
                 C = c(3,44,1,22))
```
then run the `tidy` function from the ``broom package`` to get an overview of the dataset. Now replace all ``NAs`` with the median for variable A using `mutate` and `replace` function in R. _HINT: use `?replace` to see an example._
 
If you have time try do it for all variables using the `mutate_all` function. _Hint use `.`, which refers to all the columns to which the functions in `funs` are applied._ 

**E3)** **Count the observations in a dataset**. First count the observation in the dataset `mtcars` by using the `tally` function. Use the `count` function on the ``cyl`` variable and note the difference. _HINT: use `?count`and `?tally` to see examples._

<!-- CHECK BA
Thereafter and count/tally to the dataset in the dataset mtcars by using the `add_tally` function and therafter the `add_count` function on the cyl variable and note the difference. HINT: use `?add_tally`and `?add_count` to see examples. 
-->

**E4)** **Counting unique values of a variable**. Use the `n_distinct` function to count the number of unique values for the ``cyl`` variable in the `mtcars` dataset. _HINT: use `?n_distinct` to see an example._

# Statistics

In this part you will learn how to tidy the output from statistical tests using the `broom` package. Make sure you have loaded the `tidyverse` and `broom` packages before you start. We will be using the preloaded dataset `mtcars`.

**E1)** Take a quick look at how the dataset looks by typing `head(mtcars)` and `?mtcars` in the R console.

**E2)** Execute a t.test that tests if there is a difference in fuel consumption between transmission types by filling in the blanks:

```r
t.test(... ~ ..., data=mtcars)
```

Run the same line of code as above with the only modification that you pipe it to the `tidy` function::

```r
t.test(... ~ ..., data=mtcars) %>% tidy
```

Notice how tidy the output is. The result is a ``tibble`` (tidyverse data frame) from which you can extract the information you need. For example, extracting the p-value could be done as

```r
t.test(... ~ ..., data=mtcars) %>% tidy %>% pull(p.value)
```


**E3)** Repeat E2 and execute a non-parametric wilcoxon rank-sum test instead of the t-test. Just replace the `t.test` with `wilcox.test` in E2. 

**E4)** How does the engine size affect the fuel consumption? Run a linear regression between engine size (displacement) and the fuel consumption, then pipe it to the `tidy` function:

```r
lm(... ~ ..., data=mtcars) %>% tidy
```

If you only want the ``term``, the ``estimate`` and the ``p-value`` columns, you can pipe it further to the `select` command and select precisely those columns:

```r
lm(... ~ ..., data=mtcars) %>% 
   tidy %>% 
   select(term, estimate, p.value)
```

**_What does the slope tell you? Is the relationship as you expected?_**

**E5)** Pipe the output from the `lm` function to the `glance` function:

```r
lm(... ~ ..., data=mtcars) %>% glance
```

and to the `augment` function:

```r
lm(... ~ ..., data=mtcars) %>% augment
```

Read the help pages by typing `?glance.lm` and `?augment.lm` in the R console in case you want to know what you are looking at.

**Take home message**: The functions from the `broom` package transforms the output from a statistical test to a standardized format which is easy to deal with. The help pages for packages, functions and datasets are so helpful that they are used on a daily basis by most of us.


# Visualization with ggplot


In this part you learn how to create some simple plots using `ggplot2`. The creator of `ggplot2` describes `ggplot2` as:

> ggplot2 is a system for decoratively creating graphics, based on The Grammar of Graphics. You provide the data, tell ggplot2 how to map variables to aesthetics, what graphical primitives to use, and it takes care of the details.

Start by loading the `tidyverse` and `broom` package by using the `library` function. 

**E1)** Take a look at the pre-loaded dataset `mpg` by using the `head` function and the `str` function. **_How many observations and variables does mpg contain?_**

**E2)** Type `?mpg` in the R console to open its help page. **_What does the variables `drv` and `hwy` stand for?_**


**E3)** Compute the mean and median highway miles per gallon for the three different drive train types by filling in the dots below:

```r
mpg %>%
   group_by(...) %>%
   summarise(mean = mean(...), median = median(hwy))
```


**_Does it look like the fuel consumption differs between the drive train types?_**

**E4)** Create a boxplot that displays the drive train type vs highway miles per gallon by filling in the blanks:

```r
mpg %>%
    ggplot(aes(x=..., y=hwy)) +
    geom_boxplot()
```

**_Does the plot agree with what you saw when you computed the means in E3?_**

**E5)** Create a scatter plot of engine displacement vs highway miles per gallon:

```r
mpg %>%
    ggplot(aes(x=..., y=hwy)) +
    geom_point()
```

**E6)** Run a linear regression between engine displacement and highway miles per gallon using the `lm` function and store the results in the variable `lfit` 

```r
lfit <- lm(hwy ~ ..., data=mpg)
```

**E7)** Use the `tidy` function on the `lfit` object with the argument `conf.int=TRUE` and store it in the variable `td.lmfit`. Compare the output when you type `lfit`, `summary(lfit)` and `td.lmfit` fit in the R console. Note that `td.lmfit` is a data frame from which you can easily extract the information you want.

**E8)** `td.lmfit$estimate` contains the intercept and slope of the trend line. We can add a layer with the trend line to the previous scatter plot using the `geom_abline` function:

```r
mpg %>%
    ggplot(aes(x=displ, y=hwy)) +
    geom_point() +
    geom_abline(intercept=td.lmfit$estimate[1], slope=td.lmfit$estimate[2], col="blue")
```

We can also add a trend line by letting ggplot perform the linear fit under the hood by using the `geom_smooth()` layer function with the argument `method="lm"` 

```r
mpg %>%
    ggplot(aes(x=displ, y=hwy)) +
    geom_point() +
    geom_smooth(method="lm")
```

**_Can you figure out what argument to `geom_smooth` is used to enable/disable the confidence interval?_** _Hint: type `?geom_smooth` and read the help page._

# Further reading
Learn more at [https://r4ds.had.co.nz/data-visualisation.html](https://r4ds.had.co.nz/data-visualisation.html)

***
### Home: [R programming](https://github.com/bcfgothenburg/VT24/wiki/R-programming) 
***

_Developed by Björn Andersson and Jari Martikainen, 2020_