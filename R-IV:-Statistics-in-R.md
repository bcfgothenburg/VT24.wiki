_Course: VT24 R programming (SC00035)_
<hr>


# Tests comparing two groups

## Dataset

Here, we will use the built-in R data set named `ToothGrowth` that contains data from an experiment which was used to investigate if vitamin C delivery method has an effect on tooth growth. _The
response is the length of odontoblasts (cells responsible for tooth
growth) in 60 guinea pigs. Each animal received one of three dose levels
of vitamin C (0.5, 1, and 2 mg/day) by one of two delivery methods,
orange juice or ascorbic acid (a form of vitamin C and coded as VC)._

1. Start by assigning the object `ToothGrowth` to a new variable called
`my_data`

<details>
  <summary>Solution E1</summary>
  
  
  ```R
  my_data <- ToothGrowth
  ```
</details>

## Examine the data

2. Some statistical tests assumes that the data is normally distributed i.e. t-test and the ANOVA test. To check this visually you can create a histogram and/or a qqplot. First, create a histogram of the length variable `len` in the data frame `my_data` to check if the data follows the [normal distribution](https://en.wikipedia.org/wiki/Normal_distribution) or not. Another way to check if the data is normally distributed is to use the `qqnorm` function by comparing the variable `len` with a normal distribution. HINT: Use the functions `qqnorm` followed by `qqline` on the variable `my_data$len`

<details>
  <summary>Solution E2</summary>
  
  
  ```R
  hist(my_data$len)
  qqnorm(my_data$len)
  qqline(my_data$len)
  ```
</details>

## Check normality

3. We can test the normality assumption using a statistical test. Now use the `shapiro.test()` function to test if the variable `my_data$len` is normally distributed. The test rejects the null hypothesis of normality when the p-value is less than or equal to the significance level of 0.05. **_Is it suitable to assume normal distribution when you analyze this dataset?_**

<details>
  <summary>Solution E3</summary>
  
  
  ```R
  shapiro.test(my_data$len)

  # p-value = 0.1091 which is above the significance level of 0.05 and therefore one can assume that the data follows a normal distribution.
  ```
</details>

## Visualize Data

We are going to compare the length of odontoblasts in guinea pigs which had their vitamin C delivered by orange juice (OJ) to those which had their vitamin C from ascorbic acid (VC). That is, we want to see if the variable `my_data$len` depends on the variable `my_data$supp`. We can write the relation as an R formula: `my_data$len ~ my_data$supp`.

4. Using the formula above and the `boxplot()` function, create a boxplot of the length variable `my_data$len` split into groups according to the supplement type `my_data$supp`

<details>
  <summary>Solution E4</summary>
  
  
  ```R
  boxplot(my_data$len ~ my_data$supp)
  ```
</details>

## Two sample test

5. Based on the result of your previous check of normality choose to make either a t-test or a wilcoxon test. Test if the mean length of odontoblasts are equal for both supplements OJ and VC.

   Hint: You can use the formula `my_data$len ~ my_data$supp` within the test function.

<details>
  <summary>Solution E5</summary>
  
  
  ```R
  t.test(my_data$len ~ my_data$supp)
  # p-value = 0.06063, hence the difference in means is not statistically significant (at the significance level 0.05)
  ```
</details>

# ANOVA

Here we continue with the same dataset as in the previous part. Above we compared the two types of supplements. Here we will instead compare the length of odontoblasts between the three different doses (0.5, 1.0 and 2.0 mg/d). Which dose has the highest effect on the growth of odontoblasts?

1. Make a boxplot of the variable `len` in the dataframe `my_data`, use the variable `dose` as grouping variable.

<details>
  <summary>Solution E1</summary>
  
  
  ```R
  boxplot(my_data$len ~ my_data$dose)

  # there seems to be a dose response as the median increases with the dose.
  # 2.0 mg/d has the highest effect on the growth
  ```
</details>

## One-way ANOVA

2.  We are going to make a one-way anova with `dose` as independent variable. Since `dose` is a numerical variable we need to specify to the ANOVA function that it should be a factor variable. This can be done within the formula: `len ~ factor(dose)`.

    Use the `aov()` function to do the ANOVA and pipe it to the `summary()` function to look at the results. **_Is there a significant difference between the tooth lengths based on the dose?_**

<details>
  <summary>Solution E2</summary>
  
  
  ```R
  aov(len ~ factor(dose), data = my_data) %>%
  summary
  ```
</details>

## Two-way ANOVA

3. Now add the `supp` variable to the model in the ANOVA to make it a 2-way ANOVA. **_What do you observe now?_**

<details>
  <summary>Solution E3</summary>
  
  
  ```R
  aov(len ~ factor(dose) + supp, data = my_data) %>%
  summary
  ```
</details>

## Post ANOVA

In the one-way ANOVA above we saw that there is a difference in odontoblast length based on the dose. From the output of one-way ANOVA we can't determine where the possible difference occurs. To identify between which doses there is a significant difference we need to perform a post-hoc test.
  
4. Make post-hoc test using the Tukey's honest signficant difference test `TukeyHSD()`. Between which doses can we see a significant difference?

<details>
  <summary>Solution E4</summary>
  
  
  ```R
  aov(len ~ factor(dose), data = my_data) %>%
  TukeyHSD
  
  # all pairwise comparisons are significant since p < 0.05 for all of them
  ```
</details>

# Contingency tables

Here we will use the datset `survey` which is found in the package `MASS`, this dataset contains the responses of 237 Statistics I students at the University of Adelaide to a number of questions.

We will examine if there is any association between frequency of exercise (the column `Exer`) and gender (the column `Sex`). 

1. Load the `survey` data from the `MASS` package and store in an object called `survey` by running the following code

  ```R
  survey <- MASS::survey
  ```

2. To get an overview of the data, create a cross table with the two variables, survey$Exer and survey$Sex, using the `table()` function. You should get a table similar to the one below (with the number of observations filled in):

|   |Female|Male|
|---|---|---|
|Freq| | |
|None| | |
|Some| | |


<details>
  <summary>Solution E2</summary>
  
  
  ```R
  table(survey$Exer, survey$Sex)
  ```
</details>
 
3. Test if there is an association between exercise and gender using a [Chi-square test](https://en.wikipedia.org/wiki/Chi-squared_test) by piping the table from above to `chisq.test`. The test rejects the null hypothesis of independence when the p-value is less than or equal to the significance level of 0.05.

<details>
  <summary>Solution E3</summary>
  
  
  ```R
  table(survey$Exer, survey$Sex) %>%
  chisq.test
  ```
</details>

4. Historically, a Chi-square test has been preferred since it is easier to compute than the [Fisher exact test](https://en.wikipedia.org/wiki/Fisher%27s_exact_test) since the Chi-square test relies on approximations. Today when computing power is no longer an issue the Fisher exact test is preferred especially for small sample sizes. Make a Fisher exact test with the same variables by piping the same table to `fisher.test`. Compare the p-value with the result from the Chi-square test.

<details>
  <summary>Solution E4</summary>
  
  
  ```R
  table(survey$Exer, survey$Sex) %>%
  fisher.test

  # no big difference as the sample size is not that small
  ```
</details>

# Linear regression and logistic regression

Linear and logistic regression are used to describe data and to explain the relationship between the indpendent and dependent variables. In linear regression, the dependent variable is continuous (i.e. height and weight) while in logistic regression the dependent variable is binary (i.e. yes/no, case/control, male/female).

## Linear regression

Here we will use the built-in dataset mtcars. The dataset consists of data from 1974 Motor Trend US magazine, and comprises fuel consumption and 10 aspects of automobile design and performance for 32 automobiles (1973–74 models).

1. Get to know the dataset `mtcars` by typing `?mtcars` and `head(mtcars)`

4. Make a scatterplot to visualize the relation car weight (1000 lbs) and plasma fuel consumption (Miles/(US) gallon) using the variables `wt` and `mpg`. How does the increase in weight influence the fuel consumption?

<details>
  <summary>Solution E4</summary>
  
  
  ```R
  plot(mtcars$wt, mtcars$mpg)

  # An an increase in weight leads to less miles per gallon.
  ```
</details>

5. Now make a linear regression using the function `lm()` with `mpg` as response and `wt` as predictor and pipe it to the `summary` function to get coefficient estimates and p-values. **_What is the slope? Is there a significant effect of weight on fuel consumption?_**

<details>
  <summary>Solution E5</summary>
  
  
  ```R
  lm(mpg ~ wt, data = mtcars) %>%
  summary

  # The slope is -5.3445 which means that for every 1-unit increase in wt the mpg drops -5.3445 units
  # Yes, there is a significant effect of weight on fuel consumption since p = 1.29e-10 is less than the significance level of 0.05
  ```
</details>

## Logistic Regression

In the previous part we had a continuous response variable. Here we will instead consider the binary outcome variable `diabetes`.

For binary outcome we can use logistic regression which can be performed using the `glm()` function in R. The abbrevation *glm* stands for *generalized linear models* and as the name indicates, this function can do many different regressions. You need to specify the `family` argument to tell R which type of data you have. The default is `family="gaussian"` which is the same as a linear regression using `lm()`. To make a logistic regression you need to set `family="binomial"`. Have a look at the help file for `glm()` to see other options for `family`.

 
1. Use the mtcars dataset to create a binary variable indicating if a variable is heavy or not. We create a variable called `heavy` by using the `mutate` function where car weights above the median weight are defined as heavy by using the following code

  ```R
  mtcars %>%
    mutate(heavy = as.integer(wt > median(wt)))
  ```

2. Now we will perform a logistic regression to evaluate if the fuel consumption (`mpg`) is associated with a heavy car. To do this we use the `glm` command with the argument `family="binomial` to perform the logistic regression. Use `heavy` as the dependent variable and `mpg` as the independent variable from the dataset. Start by piping the previous code to the `glm` function and pipe it further to the `summary` function to get coefficient estimates and p-values. HINT: `data = .` within the `glm` command tells it to use the data that was piped into it.

<details>
  <summary>Solution E2</summary>
  
  
  ```R
  mtcars %>%
    mutate(heavy = as.factor(wt > median(wt))) %>%
  glm(heavy ~ mpg,
  data = .,
  family = "binomial") %>%  
  summary()
  ```
</details>

2. **_Does glucose have a significant association to diabetes status?_** Use the function `summary` to check this.

<details>
  <summary>Solution E2</summary>
  
  
  ```R
  summary(mod.g1)
  ```
</details>

3. Now make a new logistic regression where you also add `mass` and `age` to the previous model. Store your new model in an object named `mod.g2` like this `mod.g2<-glm(...)`. 

<details>
  <summary>Solution E3</summary>
  
  
  ```R
   mod.g2 <- glm(diabetes ~ glucose + mass + age, data = PimaIndiansDiabetes, family = "binomial")
   summary(mod.g2)
  ```
</details>

You can use a likelihood ratio test to test if the updated model is significantly better than the previous one. This is done by giving the two fitted models as argument to the `anova()` function, i.e. `anova(m1, m2, test="LRT")`.

4. Use the `anova()` function to test if `mod.g2` is significantly better than `mod.g1`.

The output from the `glm()` function gives effect estimates of log odds. Often we prefer to talk about odds ratio. Log odds can be translated to odds ratios as the exponent of log odds. To tranlate the output from the `glm()` function into odds ratios and confidence intervals we can use a function called `tidy()` in the `broom` package. 

<details>
  <summary>Solution E4</summary>
  
  
  ```R
  anova(mod.g1, mod.g2, test = "LRT")
  ```
</details>

5. Install and load the `broom` package.

6. Open the help file for `tidy()`. You probably need to search for `tidy.glm` as the `tidy()` functions can be applied to outputs from many other statistical functions. You will see that the first argument is a `glm` object. That is the results from the `glm()` function i.e. one of your `mod.g1` or `mod.g2`. To get odds ratios you need to set the `exponentiate` argument to `TRUE`. If you want to calculate the confidence intervals, you need to set the `conf.int` argument to `TRUE` as well.

<details>
  <summary>Solution E6</summary>
  
  
  ```R
  ??broom::tidy.glm
  # or
  help(tidy.glm)
  ```
</details>

7. Calculate odds ratios and confidence intervals for your `mod.g2` using the `tidy()` function.

<details>
  <summary>Solution E7</summary>
  
  
  ```R
  tidy(mod.g2, exponentiate = TRUE, conf.int = TRUE)
  ```
</details>

# If you have time: Survival Analysis

In survival analysis we want to find variables associated with the time to some event (i.e. death, disease ocurrence etc.). We can use Kaplan-Meier curves to compare survival curves between groups and we can use Proportional Hazards Regression (also known as Cox Regression) to test for association with survival time. 

Here we will be using the R package `survival`, and the dataset `ovarian` that comes with
that package. The dataset contains survival data from a randomised trial comparing two treatments for ovarian cancer. We are going to study if the two treatments have different effect on survival.

1. Install and load the `survival` package.

2. Open the help file for the dataset `ovarian` to see information about the content.

3. Load the ovarian data using `data(ovarian)` and use the functions `head`, `str` and `summary` on the dataset `ovarian` to get an idea about what we are working with. 

4. Find out how many patients are included in the data.

5. The variables `resid.ds`, `rx` and `ecog.ps` are binary variables, but
they are stored as numeric (1/2). For the values to make sense we will
recode them to factors. `rx` contains information of which treatment the
patient had. Change them to factors with

    ``` r
    ovarian$rx <- factor(ovarian$rx, 
                         levels = c("1", "2"), 
                         labels = c("A", "B"))
    ```

Similarly change:

  - `resid.ds` (regression of tumors) 1 -> no and
    2 -> yes
  - `ecog.ps` (patients´ performance) 1 -> good and
    2 -> bad

## Survival response

The variable `futime` contains the survival/follow-up times for the patients and `fustat` contains information about event (1 = event, 0 = censored). In survival analysis the follow-up time together with the event status is the response variable. To do the analyses we need to combine these two variables into a survival object that we can use as response variable in our analyses. The `Surv()` function with time and event variable as arguments creates such an object (note that `Surv` is spelled with capital S). 

7. Use the `Surv()` function with follow-up time and event as arguments. Store this object in a variable named `surv`.

8. A `+` behind survival times indicates censored data points. **_How many patients are censored?_**

## Kaplan Meier Plots

A Kaplan Meier plot is good visualization of the survival in the two treatment groups. The Kaplan Meier plot function needs a fitted model to create the plot and we will use a function called `survfit()` to fit the model. Check the help on the `survfit()` function for details.

9. Fit a model with your `surv` variable as response and the treatment group from the `ovarian` data as predictor and store it as `mod.s1`.

10. Create a simple Kaplan Meier plot Using the `plot()` function with `mod.s1` as only argument.


11. To make more fancy Kaplan Meier plots, install and load the `survminer` package. This package has a function called `ggsurvplot` that makes Kaplan Meier plots.

12. Use the `ggsurvplot` function with the object `mod.s1` as first argument. Also add the arguments `data = ovarian` and `pval = TRUE`. **_Is there any significant difference in survival when comparing the two treatments?_**

## Cox regression

With KM we can only look at one (factor) variable at the time. To study several variables effect on survival simultaneously we can use Cox Proportional hazard regression.

First make a new variable where we categorize the patients into young and old with:

    ```r
    ovarian$age_group <- factor(ifelse(ovarian$age>=50, "old", "young"), 
                                levels = c("young", "old"))
    ```

13. Use the `coxph()` function to make a Cox regression. Let your `surv` object be response and add the predictors `rx`, `resid.ds`, `age_group` and `ecog.ps`. Save this into the variable `mod.s2`. Use the `summary()` function to look at the results. Hazard ratios and their confidence intervals are given as *exp(coef)*,  *lower .95* and *upper .95*. 

14. You can get a nice visualization of the results using the function `ggforest` with `mod.s2` as first argument and `data=ovarian` as additional argument. **_Was there any significant difference between the two treatment groups? _**

***
### Home: [R programming](https://github.com/bcfgothenburg/VT24/wiki/R-programming) 
***

_Developed by Malin Östensson, 2017. Edited by Maria Nethander, 2018_