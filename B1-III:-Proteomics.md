_Course: VT24 Bioinformatics 1 (SC00037)_
<hr>

**The aim of this practical is to get familiar with some statistical and bioinformatics methods to analyze QMS data, such as clustering, statistical significance among two groups and graphical representation.**


***
<p  align="center"><img src="https://github.com/bcfgothenburg/VT22/blob/main/prot_heatmap.png" width="30%"></p>

***

## The data

The dataset consist of HeLa cells. The control group was grown in normal conditions, and a treatment group was grown in hypoxic conditions, that is with a limited amount of oxygen.

Start by downloading the data by clicking [here](https://github.com/bcfgothenburg/VT21/blob/main/expression_data.xlsx?raw=true).

Your input data should look *similar* to:

![proteomics.png](http://bio.biomedicine.gu.se/~marcela/courses/2016/proteomics/_images/proteomics.png)
<br>

>Make a note of the number of columns and rows (excluding the header)

## Data preprocessing

>In most of the cases, you should copy/paste the code. There will be some instances where you will be asked to decide on a value/threshold/color and this will be highlighted in CAPS within the code.

Let's read the data into ``R`` so we can process it.

Start ``Rstudio``.

Select the directory where you have stored your data: ``Session -> Set working directory``  and point where you have your data file stored.


Install the following packages by typing the following code in the ``console``. Run one by one as you may need to install extra packages if you don't have them:

```r
install.packages("tidyverse")
install.packages("readxl")
install.packages("writexl")

if (!requireNamespace('BiocManager', quietly = TRUE))
    install.packages('BiocManager')
BiocManager::install('EnhancedVolcano')
```

Now, load them so ``R`` can use their functions:

```r
library(tidyverse)
library(readxl)
library(writexl)
library(knitr)
library(EnhancedVolcano)
```


The next function, ``read_xlsx()``, will read the data into a variable that we can then manipulate and analyze. Note this function is for reading excel files:

```r
mydata <- read_xlsx("expression_data.xlsx")
```

The ``head()`` function below will let you see the first columns of your variables, quite handy if you want to know what is stored in the different variables:

```r
head(mydata)
```

The  ``tail()`` function will show you the last lines of your variables:

```r
tail(mydata)
```

To check how many values (or proteins we have), we can use the ``nrow()`` function:
 
```r
nrow(mydata)
```


It is common that in some experiments, we would have proteins without expression values, it is then necessary to remove those ``NA`` values. We can remove them with the ``drop_na()`` function:

```r
mydata <- mydata %>% drop_na
```

>Q1. Did you have any NA values? Hint: use ``nrow(mydata)``

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```r
nrow(mydata)
```
</details><br>-->



Now let's select data columns that contain the protein expression values. For this, we use the ``select()`` function to extract all the columns between **Control_1** and **Hypoxia_3** (3 controls and 3 hypoxia) from the _``mydata``_ variable (where all our data is stored). Then we save the results in another variable, _``exprdata``_:


```r
exprdata <- mydata %>% select(Control_1:Hypoxia_3)
head(exprdata)
```

Then, we check that the data we selected contains the columns we want:


```{r echo=TRUE}
head(exprdata)
```

We can have an overall view of these values using the ``summary()`` function, which will give us summary statistics for each one of the columns:

```r
summary(exprdata)
```

As you can see it is not quite simple to interpret, so let's plot them as a boxplot. The ``boxplot()`` function can be run with only the input data (_``exprdata``_), however in any graph it is useful to have the titles of the axis. To add these, we use the _**ylab**_ and _**xlab**_ arguments. In the code below, add suitable titles to the axis (within quotes):

```r
boxplot(exprdata, ylab="ADD_Y_AXIS_TITLE_HERE", xlab="ADD_X_AXIS_TITLE_HERE")
```

>Q2. What can you conclude from this plot?<br>

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
Controls and Samples behave similarly. 
Samples have more variability thatn the controls
```
</details><br>-->


Now, we need to check the distribution of our data, so we can select a suitable statistical test. Let's use the ``hist()`` function to create a histogram of the values. In the code below, we use ``unlist()`` to transform _``exprdata``_ (matrix) to a list of values (vector):

```r
hist(unlist(exprdata))
```

>Q3. Is your data normally distributed? skewed? Compare it to these distributions: 
<p align="center">
  <img src="https://github.com/bcfgothenburg/Images/blob/master/651px-Relationship_between_mean_and_median_under_different_skewness.png">
</p>


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
Skewed to the right
```
</details><br>
-->

Sometimes the default values make it difficult to visualize patterns or shapes. To prettify the graph, add the _**breaks=ADD_A_NUMBER_HERE**_ argument, this will make the graph smoother as it will add more/less breakpoints. Use numbers between 10 and 200 and select the one you like best. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{r fig.align='center', echo=TRUE}
hist(unlist(exprdata), breaks=100)
```
</details><br>-->

If the data is skewed to the right it is a good idea to log-transform it to get closer to a normal distribution, as the T-test assumes data is normally distributed. 


Save the plots by clicking on ``File -> Save as -> Image`` in R.


To log-transform the data we use the ``log2()`` function. Add the same _**breaks**_ you used above:

```r
exprdata_log <- log2(exprdata)
hist(unlist(exprdata_log), breaks=ADD_A_NUMBER_HERE)
```

## Principal Component Analysis (PCA)

Now that the data is pre-processed, let's calculate the principal component among the samples. 
PCA is a mathematical procedure which reveals the internal structure of the data, in other words, it explains the variance in the data. 

Since we have the data per protein, and we want to check the difference per sample and not per gene (at least not yet), we need to transpose the data (changing the columns to rows). We use the ``t()`` function for transposing the data and we save it in a new variable _``exprdata_log_t``_:

```r
exprdata_log_t <- t(exprdata_log)
head(exprdata_log_t[,1:5])
```

We then save the PCA calculation in the _``pc``_ variable (you can call it as you wish, just have in mind that the name should be relevant to the data stored). The ``prcomp()`` function performs the PCA analysis on any matrix and in this case, we use the _**center**_ and _**scale**_ arguments to shift the variables to be zero centered and scale them so they have unit variance:

```r
pc <- prcomp(exprdata_log_t, center=TRUE, scale=TRUE)
```

By plotting _``pc``_, we can identify which PC's are the ones that explain the variability of most of our data:

```r
plot(pc)
```


>Q4. Which PC's would be important to have a look at?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
1,2 and 3 as they contain most of the variance
```
</details><br>-->



Now, let's visualize the PCA's for the samples:

* First, we will extract the _``pc``_ values and save it as _``pc_comp``_
* Then we will use the
 ``plot()`` function to visualize the samples, where _**col**_ sets the color 
 * And then, we will add the name of the sample to each point (quite useful for troubleshooting) using the ``text()`` function. Here the _**pos**_ argument specifies the position of the text relative to the points (1 = below, 2 = left, 3 = above and 4 = right) and ``colnames()`` helps us to extract the names of the samples.

```r
pc_comp <- pc$x

col1="ADD_COLOR_FOR_GROUP_1_HERE"
col2="ADD_COLOR_FOR_GROUP_2_HERE"

plot(pc_comp[1:6,1], pc_comp[1:6,2], col=rep(c(col1, col2), each=3), xlab="PC1", ylab="PC2", pch=16)

text(pc_comp[1:3,1], pc_comp[1:3,2], colnames(exprdata_log)[1:3], col=col1, pos=4)
text(pc_comp[4:6,1], pc_comp[4:6,2], colnames(exprdata_log)[4:6], col=col2, pos=2)
```

``col`` sets the color, while ``xlab`` and ``ylab`` sets the labels for the *x* and *y* axis. The ``pos`` argument specifies the position of the text relative to the points.

The ggplot2 way is:

```r
as.data.frame(pc_comp) %>% 
  mutate(Group = str_remove(colnames(exprdata), "_.")) %>%   # create group variable
  ggplot(aes(PC1, PC2, color=Group, label=row.names(.))) +   # plot PC1 and PC2
  geom_point() +                                             # add points
  geom_text(size=3, nudge_y = 2) +                           # add text and adjust relative to the points
  xlim(c(-50,50)) +                                          # set limits for x-axis
  theme_classic()                                            # set a classic theme
```

>Q5. What can you conclude from the PCA plot?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
They cluster okey. No obvious outliers. PC1 separates groups. PC2 separates within groups
```
</details><br>-->


## Fold change

Fold changes are commonly used in the biological sciences as a mechanism for comparing the relative size of two measurements. 

As a first step, we need to merge our biological replicates. Let's calculate the mean, for both the _Control_ and the _Hypoxia_, using the ``mean()`` function. In this code we use the ``apply()`` function so we calculate the mean for each row (1 = row, 2 = columns):

```r
head(apply(exprdata[,1:3], 1, mean))
```

Then we use ``cbind()`` to add the results (in this case the calculated means) as 2 extra columns (**mean_Control** and **mean_Hypoxia**) at the end of our data matrix. We are also adding an extra column **Accession**, which contains the ID for each protein:

```r
exprdata_out <- cbind(Accession=mydata$Accession,
                     exprdata, 
                     mean_Control = apply(exprdata[,1:3], 1, mean), 
                     mean_Hypoxia = apply(exprdata[,4:6], 1, mean))
head(exprdata_out)
```

Now we can compute the log2-fold change. We use the ``mutate()`` function to create directly a column (**log2FC**) containing the log2 value of the Hypoxia and Control ratio of their means:

```r
exprdata_out <- exprdata_out %>% mutate(log2FC = log2(mean_Hypoxia/mean_Control))
head(exprdata_out)
```

In this kind of analysis, we expect that only some proteins have an "interesting" fold change. Use the ``filter()`` function to extract proteins above/below a suitable log2-fold change:

```r
FC=ADD_FOLD_CHANGE_HERE

exprdata_out %>% filter(log2FC > FC)
exprdata_out %>% filter(log2FC < -FC)
```

>Q6. What threshold did you choose? Why? How many proteins pass the threshold you set? Make a note of these proteins. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
FC=1

   Accession
1     P29508
2     P21980
3     P48594
4     Q8IVF2
5     P02795
6     P31937
7     P05120
8     P11532
9     Q92597
10    Q9UHL4
11    Q9UGM3
12    P02765
13    Q96FV2
14    O15438
15    P69905
16    Q9Y6M7
17    Q96GS4
18    P11169
19    Q96PE7

  Accession
1    Q96QD8
2    Q9UI10
3    P49585


FC=2

1    P05120
and null

```
</details><br>-->


## Calculating statistical significance

Now that we have identified differentially expressed candidates, it is necessary to determine if these changes are statistically significant, or not.

Let's use the ``t.test`` function:

```r
t.test(exprdata_log[1,1:3], exprdata_log[1,4:6])
```

>Q7. What is the p-value of this test? Is it significant?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
	Welch Two Sample t-test

data:  exprdata_log[1, 1:3] and exprdata_log[1, 4:6]
t = 5.1696, df = 3.5105, p-value = 0.009422
alternative hypothesis: true difference in means is not equal to 0
95 percent confidence interval:
 0.07493776 0.27194455
sample estimates:
   mean of x    mean of y 
-0.002521045 -0.175962199 


The p-value is 0.009422
```
</details><br>-->

To calculate the p-values for each protein, the``apply()`` and ``cbind()`` functions will help us again. We will directly create a column (_**pvalue**_), which will store the p-value of each comparison:

```r
exprdata_out <- cbind(exprdata_out, 
                      pvalue = apply(exprdata_log, 1, function(x) {t.test(x[1:3], x[4:6])$p.value}))
head(exprdata_out)
```

When we are testing for potential differences between datasets, the incidence of false positives (in this case, peptides that are falsely called differentially expressed when they are not) will increase when we increase the amount of tests performed. It is therefore necessary to perform a multiple testing correction, which will adjust the individual p-value for each peptide while keeping the overall error rate (or false positive rate).

The ``p.adjust()`` function harbors several methods to correct our pvalues. In this case we will use the **Benjamini and Hochberg test** (specified within the _**method**_ argument), that deals with the false discover rate (FDR): the expected proportion of false discoveries amongst the rejected null hypotheses.

As with the pvalues, we are creating an extra column (**fdr**) containing the corrected pvalues:

```r
exprdata_out <- cbind(exprdata_out, fdr = p.adjust(exprdata_out$pvalue, method="BH"))
head(exprdata_out)
```

>Q8. Are the protein candidates you identified before, statistically significant? Hint: use ``exprdata_out[abs(exprdata_out$log2FC)>YOUR_FC_THRESHOLD, ]`` to display the proteins and look at the FDR-values. Don't forget to use the same threshold for the fold change.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
All except 4 proteins (P31937, Q9UI10, Q96GS4, Q96PE7) are significant based on FDR.
```
</details><br>-->

To count the number of statistically significant changes, we can set a significance threshold (_**alpha**_) for the pvalue and fdr and use it to filter our data:

```r
alfa=ADD_YOUR_THRESHOLD_HERE

sum(exprdata_out$pvalue < alfa)
sum(exprdata_out$fdr < alfa)
```

>Q9. Why are there less statistically significant changes when we filter our data based on FDR?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
We correct for multiple testing. The more tests we do the more signficant 
a discovery has to be for us to believe in it!
```
</details><br>-->

The following code will select peptides with a fold change greater than 1 and a fdr less than 0.05. ``kable`` will format the information into a nice table:

```r
kable(exprdata_out[(exprdata_out$log2FC >1 & exprdata_out$fdr < 0.05),], caption = "Hypoxia peptides, FC > 1 and FDR < 0.05")
```

At this point it is good to Save all the results in an excel file, as these tend to be the input data for downstream analyses. In our case we will use them later in the course:

```r
write_xlsx(exprdata_out, "results.xlsx")
```

## Graphical representation of the data

It is always nice to have a graphical representation of the data. A common way to present the results is through a ``heatmap``, where the individual values will be represented as colors.

First, we use the ``as.matrix()`` function to create a matrix with the values from _``exprdata_log``_:

```r
heatdata <- as.matrix(exprdata_log)
head(heatdata)
```

As you can see, we have only the values but not the protein name, so we will extract them from the _``mydata``_ variable and store them as rownames using the ``rownames()`` function:  

```r
rownames(heatdata) <- mydata$Accession 
head(heatdata)
```
Then we use the ``heatmap()`` function to create the graph. There are a lot of arguments we can use to customize our graph, here we are just using _**ColV**_ to remove the column dendogram, and  _**margins**_ to modify the size of the margins so we can read the names of the proteins:

```r
heatmap(heatdata, Colv=NA, margins = c(7,5))
```
	
Now let's create another heatmap where we use only those peptides with a ``fdr < 0.05``:

```r
# Here we select the proteins with and fdr less than 0.05
set <- exprdata_log[exprdata_out$fdr < 0.05, ]

# This code adds the name of the proteins selected
rownames(set) <- exprdata_out[exprdata_out$fdr < 0.05, ]$Accession

# and we convert the data set as a matrix so we can plot the data
heatdata2 <- as.matrix(set)

# to finally create the heatmap
heatmap(heatdata2, Colv=NA, margins = c(7,5))
```

>Q10. What can you say about the distribution of number of significantly up-regulated and down-regulated proteins from this plot?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
The distribution of number of up- and downregulated proteins is approximately 50/50
```
</details><br>-->



You can save the plots by clicking on ``Export -> Save as Image``.

Another common way to visualize the results is by creating a volcano plot. Here we use the ``EnhancedVolcano()`` function, which has endless arguments!. You can check the vignette and practice how to customize your plot at this [link]( https://bioconductor.org/packages/devel/bioc/vignettes/EnhancedVolcano/inst/doc/EnhancedVolcano.html).

```r
EnhancedVolcano(exprdata_out,                          # data to plot
                 lab = exprdata_out$Accession,         # labels (protein name)
                 x = "log2FC",                         # value to plot in the X-axis
                 y = "pvalue",                         # value to plot in the Y-axis
                 pCutoff = ADD_YOUR_THRESHOLD_HERE,    # cut off for the pvalue
                 FCcutoff = ADD_YOUR_THRESHOLD_HERE,   # cut off for the fold change
                 title = "ADD_YOUR_TITLE_HERE",        # Title of the plot
                 subtitle = NULL,                      # Remove subtitle to create more space for the plot
                 caption = NULL,                       # Remove caption to create more space for the plot 
                                                         # (if you remove this line you will get the number of proteins plotted)
                 legendPosition = "top",               # Position the legend on top of the plot
                 axisLabSize = 11,                     # Set font size for axis labels
                 labSize = 2.8,                        # Set font size for protein labels
                 xlim = c(-3,3),                       # Set x-axis limits to -3 and 3 so the plot is symmetric
                 ylim = c(0, 7))                       # Set y-axis limits to 0 and 7
```
  
   
>Q11. Explain the legend. If you get zero "red" peptides, what would you do/conclude?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
NS are non-significant peptides
Log2 FC are peptides with a FC higher than the set threshold 
  but with not enough data to be statistically significant and thus, 
  may not be of interest
P are peptides that are statistically significant, but do their FC 
  is smaller than the threshold set, thus may not be of interest
P & Log2 FC are the interesting peptides, enough data and change

With zero peptides above the thresholds, we could lower our thresholds
If this do not work, talk to Proteomics Facility, the exeriment may be not ordinary
```
</details><br>-->    
    
***


### Home: [Bioinformatics 1 (SC00037)](https://github.com/bcfgothenburg/VT24/wiki/Bioinformatics-I)
***

_Developed by Arvid Sondén and Marcela Dávila, 2016_.
_Modified by Jari Martikainen, 2021._
_Modified by Jari Martikainen and Marcela Dávila, 2022._
_Updated by Jari Martikainen and Marcela Dávila, 2024._

