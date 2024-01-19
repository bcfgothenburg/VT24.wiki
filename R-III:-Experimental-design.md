_Course: VT24 R programming (SC00035)_
<hr>

# R Packages

In these exercises we will work with a number of different packages.

1.  For power analysis we need the package `pwr`, install this package
    from CRAN using the `install.packages()` function. Remember that you
    need to use ``" "`` around the package name.
2.  Another package is the `multtest` package, this package was
    previously on CRAN, but now only available from Bioconductor, so to
    install the package type:
    ``` r
    if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

    BiocManager::install("multtest") 
    ```

# Randomization in study design

## Two sample comparison

1.  Consider an experiment where you want to compare 2 treatments (you could call them ``A`` and ``B``), using
    20 subjects. **_How would you randomize subjects to treatment using R?_**
    1.  if each subject is randomly assigned to one of the treatments?
        How many of each did you get?
    2.  if it is required to have equal numbers in each group? (use the
        function `sample`)
2.  **_How would you randomize the order that measurements are
    recorded?_**

3.  Consider an experiment with 30 subjects where you want to compare
    three different conditions. To make measurements 2 different
    instruments will be used. Make a design matrix that randomly assigns
    subjects to groups and instrument to minimize systematic errors.
    (Make sure to have a balanced design of assignments of treatment
    groups and instruments).

# Exploratory analysis

During this exercise we will work with the data set `iris`. This is
    a data frame that is already installed and loaded into R.

1.  Spend a few minutes to get familiar with the `iris` data set using the
    `str()` function and the `summary()` function.

## One dimensional summary plots

### Histograms

A very easy alternative to check the distribution of your data is using
a histogram. The `hist()` function takes a vector and computes a
histogram of it.

2.  Draw a histogram of the variable `Sepal.Width` from the `iris` data
    frame.

### Density Plots

Instead of looking at histograms we can calculate the density function
for a vector and plot it.

3.  The density is calculated using the function `density()`. Calculate
    this for all four numeric vectors in the Iris data frame and store
    them into the variables SW for Sepal Width, SL for Sepal Length, PW
    for Petal Width and PL for Petal Length:

    ``` r
    SW <- density(iris$Sepal.Width)
    SL <- ...
    PW <- ...
    PL <- ...   
    ```

4.  Plot the density function SW using the plot function. Also add the
    arguments
    1.  `type = "l"` to plot the density as a line,
    2.  `xlim = c(0,10)` to be able to fit in also the other density
        functions,
    3.  `xlab=""` to not get a label under the x-axis.

5.  Add the density functions SL, PW and PL to the same plot using the
    `points()` function. You can
    also use the col argument to give the different lines different
    colors.

## Multi-Dimensional summary plots

### Scatter Plots

6.  Make a scatterplot of `Sepal.Width` and `Petal.Width` using the
    `plot()` function. Remember that you can use the `$` sign to pick
    out columns from a data frame.

7.  To be able to distinguish the different species, add the `col`
    argument with the `iris$Species` vector as input.

### Boxplots

A boxplot can be used to compare summary statistics between a number of
groups. The `boxplot()` function shows the median, upper and lower 25% and
the “extremes” (usually the min and max values unless there are
outliers). The `boxplot()` function takes a data frame as input.

8.  Create a boxplot to compare the numeric columns in `iris`. That is,
    give a data frame with the first four columns from iris as input to
    `boxplot()`.

9.  Create a boxplot of the variable `Petal.Length` by `Species` by
    using a formula similar to the one below, replace `x`, `y` and `df`
    with suitable names.
    ``` r
    boxplot(y~x, data=df)
    ```


# Multiple testing

Here we will use a gene expression data from the leukemia ALL/AML study
of Golub et al. (1999). Load the leukemia dataset:

``` r
require(multtest)
data(golub)
```

1.  Check which objects are loaded with this dataset.

2.  Take a look at the data with the different functions you have
    learned through last week of the course. **_Hint: try to figure out how
    many samples and proteins this dataset contains, how would you
    describe the distribution of the protein expression values?_**

3.  Make a boxplot showing one box for each of the variables in `golub`.

4.  Treated and controls are defined with the vector `golum.cl`. Use
    this to perform a wilcoxon/Mann-Whitney test comparing the gene
    expression of the two groups for each gene. Below is code for how to
    do this using the apply
    function.

    ``` r
    res<- apply(golub, 1, function(x) c(wilcox.test(x~golub.cl)$p.value))
    ```

5.  **_How many proteins have a p-value below 0.05?_**

**Use the R function `p.adjust` to adjust the p-values for multiple
testing.**

6.  Try out a few of the different adjustment methods, at least fdr and
    bonferroni. **_Compare the results_**.


# Power and Sample Size

For the power analysis we need the R package `pwr`, and for calculating
the effect size we need the package `effsize`. Install and load these 2
packages. In this part we will revisit the dataset `ToothGrowth` from
the demo.

1.  For the dataset `ToothGrowth`, we have two supplements. If we want
    to statistically compare the two supplements we would perform a
    t-test. Now we will use this dataset to calculate effect size and
    power of this dataset.
    1.  Use the data to calculate the **Cohen’s d** (``cohen.d``),
    2.  then use the calculated effect size and the sample sizes of the
        dataset to calculate the power of a t-test. **_What is the power at
        this sample size?_**

2.  If we assume the same effect size and significance level are the
    same, **_how large samples are needed to obtain 80 % power?_**

3.  We could also do an analysis with ANOVA comparing the different
    doses. For ANOVA the formula for calculating the effect size is `f =
    sqrt(ssb/(sst - ssb))`. This can also be calculated using the
    function `ES.anova.oneway()` in the package `powerAnalysis`, install
    that package and run the below code:

    ``` r
    tmp<-data.frame(x=ToothGrowth$len[ToothGrowth$dose==0.5],
                    y=ToothGrowth$len[ToothGrowth$dose==1],
                    z=ToothGrowth$len[ToothGrowth$dose==2])
    library(powerAnalysis)
    ES.anova.oneway(data=tmp)
    ```

4.  Use the effect size you just calculated together with the observed
    sample size and calculate the power of the oneway anova, assuming a
    significance level of 0.01.

5.  **_How large groups would you need for power=85 %?_**

## Chi-square test

6.  For this test we used the dataset `survey` in the package `MASS`. We
    can do a Chisquare test testing for association between the
    variables `Exer` and `Sex`.
    1.  First calculate the cell counts of the different combinations of
        these two variables using the function `table()`. Save it as an object called `tab`
    2.  To calculate the effect size for this test you first need to
        have the cell proportions instead of counts. This is done by `tab/sum(tab)`

7.  Next, calculate the effect size using the function `ES.w2()`, and use
    this value as input for calculating the power for the chisquare
    test. Use significance level 0.05. The degrees of freedom for the chi-square are calculated using the following formula: `df = (r-1)(c-1)` where r is the number of rows and c is the number of columns. **_How many degrees of freedom do we have in this case?_**

8.  **_How many samples would you need for a 80 % power?_**

## If you have time

9.  We can also calculate power for a ``Linear Regression model``. Below is
    a summary of a Linear regression of the `PimaIndiansDiabetes`
    dataset. Here the effect size is f2=R<sup>2</sup>/(1-R<sup>2</sup>).
    
    1.  Look at the summary of these results and calculate `f2`
    2.  Use the `f2` value and calculate the power for this analysis.
        The parameters `u` and `v` can also be found from the below
        summary:

    ```
        ## 
        ## Call:
        ## lm(formula = pressure ~ insulin, data = PimaIndiansDiabetes)
        ## 
        ## Residuals:
        ##     Min      1Q  Median      3Q     Max 
        ## -67.914  -6.005   2.086  10.086  54.086 
        ## 
        ## Coefficients:
        ##              Estimate Std. Error t value Pr(>|t|)    
        ## (Intercept) 67.913519   0.846905  80.190   <2e-16 ***
        ## insulin      0.014937   0.006044   2.471   0.0137 *  
        ## ---
        ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
        ## 
        ## Residual standard error: 19.29 on 766 degrees of freedom
        ## Multiple R-squared:  0.007909,   Adjusted R-squared:  0.006614 
        ## F-statistic: 6.107 on 1 and 766 DF,  p-value: 0.01368
    ```

10. **_How many samples would be needed to get a power of 80 %?_**


***
### Home: [R programming](https://github.com/bcfgothenburg/VT24/wiki/R-programming) 
***

_Developed by Malin Östensson, 2017_