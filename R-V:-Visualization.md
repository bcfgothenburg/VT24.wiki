_Course: VT24 R programming (SC00035)_
<hr>

# ggplot basics

## Install packages

1. In this exercise we will work mainly with the R package ggplot2. Start by installing and loading this package.

```R
install.packages("ggplot2")
library(ggplot2)
```

2. During this exercise we will work with the data set
    `PimaIndiansDiabetes2`. This is a data frame that is included in the
    R package `mlbench`, first install and load the package into R. Spend
    a few minutes to get familiar with the data set using the `help()`
    function and the `head()` function

```R
library(mlbench)
data(PimaIndiansDiabetes2) 
help("PimaIndiansDiabetes2")


head(PimaIndiansDiabetes2)
```

## Create a ggplot

3.  Type the below line:
    ```R
    ggplot(PimaIndiansDiabetes2)
    ```

what is created by this line of code?

4. Now add aesthetics for `glucose` for ``x`` and `pressure` for ``y``, _**what changed?**_

## Histograms

5.  The `PimaIndians2` data set has nine columns, Use the `ggplot()`
    function with only the column `glucose` as input and make a histogram. _**Which 
``geom`` do you need to make a histogram?**_
    1. make another histogram where you color the bars by diabetes status (using the aes `fill`). Within the `geom` for histogram, specify `alpha=0.3`, **_what happens when you do this?_**
    2. next, instead of a histogram, make a density plot using `geom_density`, use the same setting for `alpha`.

<details>
  <summary>Solution E5.i</summary>
  
  
  ```R
  ggplot(PimaIndiansDiabetes2, aes(x = glucose, fill = diabetes))+
  geom_histogram(aes(alpha = 0.3)) 
  ```
</details>

<details>
  <summary>Solution E5.ii</summary>
  
  
  ```R
  ggplot(PimaIndiansDiabetes2, aes(x = glucose, fill = diabetes))+
  geom_density(alpha = 0.3)
  ```
</details>


## Scatterplots

6. Now make a scatterplot with `ggplot`, give the `aes()` function two vectors as argument instead: `glucose` on the x-axis and `pressure` on the y-axis.

<details>
  <summary>Solution E6</summary>


  ```R
  ggplot(PimaIndiansDiabetes2, aes(x = glucose, y = pressure))+ 
  geom_point()
  ```
</details>

7. The plot function uses the column names from the data frame as labels for the axis. Usually you want to write something that is more informative here. Add the layers `xlab` and `ylab` to your plot code, to set the labels to "Plasma Glucose Concentration" and "Diastolic blood pressure(mm Hg)" instead.

<details>
  <summary>Solution E7</summary>


  ```R
  pp <- ggplot(PimaIndiansDiabetes2, aes(x = glucose, y = pressure))+ 
  geom_point() +
  xlab("Plasma Glucose Concentration") +
  ylab("Diastolic blood pressure(mm Hg)")
  pp
  ```
</details>

8. You can also add a title to the plot using the `ggtitle` layer. Add the layer `ggtitle()` to your plot code, to give your plot the header: "Scatter plot of Pima Indians data".

<details>
  <summary>Solution E8</summary>


  ```R
  pp +  ggtitle("Scatter plot of Pima Indians data")
  ```
</details>

9. Next, color the points by if the subjects have diabetes or not.

<details>
  <summary>Solution E9</summary>


  ```R
  ggplot(PimaIndiansDiabetes2, 
         aes(x = glucose, y = pressure, color = diabetes)) + 
  geom_point()
  ```
</details>

 10. Now instead of color by diabetes status, make the plot with facets 

<details>
  <summary>Solution E10</summary>


  ```R
  ggplot(PimaIndiansDiabetes2, aes(x = glucose, y = pressure, color = diabetes))+ 
  geom_point() + 
  facet_grid(~ diabetes)
  ```
</details>

## Barplots 

A barplot is a staples diagram that shows the number of elements in different groups. We will create a barplot that shows how many individuals that have a blood pressure larger than 90, and how many are below.

11. Use the package `tidyverse` and the function `mutate()` to calculate which
    of the subjects have high vs low blood pressure as mentioned above,
    create a new variable named `HighBP`. Then create a barplot of this
    variable with ggplot.

<details>
  <summary>Solution E11</summary>


  ```R
  library(tidyverse)
  
  PimaIndiansDiabetes2 %>% 
  mutate(HighBP = pressure > 90) %>% 
  filter(!is.na(HighBP)) %>% 
  ggplot(aes(x = HighBP)) + 
  geom_bar()
  ```
</details>

## Boxplot 

12. Make a boxplot of glucose, grouped by diabetes status, color the boxes by diabetes status.

<details>
  <summary>Solution E12</summary>


  ```R
  ggplot(PimaIndiansDiabetes2, aes(x = diabetes,  y = glucose, fill = diabetes))+
  geom_boxplot()
  ```
</details>

13. Install and load the R package `ggsignif`. Next add the geom
    `geom_signif()` to add a p-value for comparing the glucose level of
    the diabetics to the glucose level of the non-diabetics, by using a
    Mann-Whitney or Wilcoxon test. Check the help of `geom_signif()` for
    details. **_Is there a significant difference between the groups?_**

<details>
  <summary>Solution E13</summary>


  ```R
  library(ggsignif)
  ggplot(PimaIndiansDiabetes2, aes(x = diabetes, y = glucose, fill = diabetes))+
  geom_boxplot() +
  geom_signif(comparisons = list(c("neg", "pos")), 
              map_signif_level = FALSE, 
              test="wilcox.test")
  ```
</details>

## Heatmaps

14. In this exercise we will use another dataset. The code below will
    create a folder called `data`, and download the dataset to that
    folder.

    ``` r
    dir.create("data")
 
    download.file(url = "https://tinyurl.com/mine-data-csv", 
                  destfile = "data/mine-data.csv")
    ```

15. read the data into R using a suitable function. Check the properties
    of the datasets using e.g. `str()`.

<details>
  <summary>Solution E15</summary>


  ```R
  mine_data <- read.csv(file = "data/mine-data.csv")
  str(mine_data)
  ```
</details>

16. Next, we will use the function `pivot_longer()`, included in the
    `tidyr` package (and hence also the `tidyverse` package), to change
    the format of the dataset from a wide to a long format. Instead of
    one column for each bacteria, we want one column with bacteria name
    and one column with the values of each measurement. Check the R help or online resources for information on how this function is used.

<details>
  <summary>Solution E16</summary>


  ```R
  mine_long <- mine_data %>% pivot_longer(cols = Actinobacteria:Gammaproteobacteria, 
                                          names_to = "Class", values_to = "Abundance")
  ```
</details>


17. Now we will make a heatmap using `ggplot`. For this we use the geom
    `geom_tile`, put sample names on the x-axis and bacteria class on
    the y-axis. Fill the tiles based on the abundance values.

<details>
  <summary>Solution E17</summary>


  ```R
  mine_heatmap <- ggplot(data = mine_long, 
                       mapping = aes(x = Sample.name, y = Class, fill = Abundance)) +
  geom_tile() +
  xlab(label = "Sample")

  mine_heatmap
  ```
</details>

18. The variable `Depth` has 3 different values. Now make the heatmap into a faceted using `facet_grid` 

<details>
  <summary>Solution E18</summary>


  ```R
  mine_heatmap <- ggplot(data = mine_long, 
                       mapping = aes(x = Sample.name, y = Class, fill = Abundance)) +
  geom_tile() + xlab(label = "Sample") +
  facet_grid(~ Depth)

  mine_heatmap
  ```
</details>

19. In the faceted heatmap you see that you have some empty columns, because those don't have values in those groups. One way of only showing the columns that contain values is to add the parameters `scales = "free", space="free"` to the `facet_grid()` layer.

<details>
  <summary>Solution E19</summary>


  ```R
  mine_heatmap <- ggplot(data = mine_long, 
                       mapping = aes(x = Sample.name, y = Class, fill = Abundance)) +
  geom_tile() + xlab(label = "Sample") +
  facet_grid(~ Depth, scales = "free", space="free")

  mine_heatmap
  ```
</details>

20. Make a transformation of the Abundance values by taking the square root, using the function `sqrt()`. Repeat the heatmap above by using the transformed values instead. 

<details>
  <summary>Solution E20</summary>


  ```R
  mine_long$Sqrt.abundance <- sqrt(mine_long$Abundance)
  mine_heatmap <- ggplot(data = mine_long, 
                       mapping = aes(x = Sample.name, y = Class, fill = Sqrt.abundance)) +
  geom_tile() +
  xlab(label = "Sample") +
  facet_grid(~ Depth, switch = "x", scales = "free_x", space = "free_x") 

  mine_heatmap
  ```
</details>

21. Now also add the color scale in the heatmap using `scale_fill_gradient()`, define the parameters `low = "#FFFFFF", high = "#012345"` so the low values will be white and the high values will be dark blue.

<details>
  <summary>Solution E16</summary>


  ```R
  mine_heatmap + scale_fill_gradient(name = "Sqrt(Abundance)",
                      low = "#FFFFFF",
                      high = "#012345")
  ```
</details>

23. Now instead of using `ggplot` we will use another package for heatmaps, `pheatmap`. First install and load this package. Extract the columns with bacteria abundance from the original dataset, transpose the new matrix and transform the values with a `sqrt()`.

<details>
  <summary>Solution E22</summary>


  ```R
  library(pheatmap)
  tmp<-mine.data[,-(1:3)] %>% t %>% sqrt
  ```
</details>

24. The new matrix has samples as columns and bacterias as rows. Now use the column `Sample.name` in the original data.frame to set the column names in the new matrix.

<details>
  <summary>Solution E23</summary>


  ```R
  colnames(tmp)<-mine.data$Sample.name
  ```
</details>

25. Create a heatmap of this new matrix using the function `pheatmap()`. 

<details>
  <summary>Solution E25</summary>


  ```R
  pheatmap(tmp)
  ```
</details> 

26. We might want to add some annotation to the plot. Create a data.frame with one column named `Depth` containing values from the column `Depth` in the original data.frame. Also set the rownames of your annotation data.frame to the values in the column `Sample.name`

<details>
  <summary>Solution E26</summary>


  ```R
  annocol <- data.frame(Depth = factor(mine.data$Depth))
  rownames(annocol) <- mine.data$Sample.name
  ```
</details>

27. Now make a new heatmap adding the column annotation using the `annotation_col` argument in `pheatmap()`.

<details>
  <summary>Solution E27</summary>


  ```R
  pheatmap(tmp, annotation_col=annocol)
  ```
</details>


# Principal Component Analysis (PCA)
Now we will do a PCA plot of the same data. To do that we need to have bacterias as columns and samples as rows, and still have the `sqrt`-transformation

27. To start we need to calculate the principal components. This is done in a function called `prcomp()`. This function takes a numerical data frame as input. Calculate the prinicipal components for the numerical columns in the data using the `prcomp()` function. Store them in a variable called `pc`.

<details>
  <summary>Solution E27</summary>


  ```R
  pc <- prcomp(tmp)
  ```
</details>

28. Plot your ``pc`` variable with the plot function. Set ``type="b"``. This plots the variances of the principal components. You can see that the variance is large for the first PC and decreases for every PC.

<details>
  <summary>Solution E28</summary>


  ```R
  plot(pc, type="b")
  ```
</details>

29. Your ``pc`` variable contains a lot of information. It is neither a
vector, a data frame, a matrix or any of the other classes we have seen
so far.

    1. Write ``class(pc)`` in your console to find out which class `pc` belongs to.

    2. Write ``names(pc)`` in your console to find out what `pc` contains.

30. The prinicpal components are found in the matrix `pc$x`. We can plot
    them in a score plot.

    1.  Take a look at the matrix `pc$x` using `head()` to find out how
        the principal components are stored.
    2.  Next, convert the matrix `pc$x` into a `data.frame`.
    3.  Then use this `data.frame` to create a scatter plot, with `PC1`
        on the x-axis and `PC2` on the y-axis, using `ggplot()`
    4.  To be able to distinguish the different depths, add the col
        aestetic with the `mine.data$Depth` vector as input, you might
        need to convert the vector into a factor.

<details>
  <summary>Solution E30</summary>


  ```R
  pc$x %>% 
  as.data.frame()
  ggplot(aes(x=PC1, y=PC2, color=as.factor(mine.data$Depth)))+ 
  geom_point()
  ```
</details>

31. Change the theme of the PCA plot to `theme_classic` by adding the layer `theme_classic()`

<details>
  <summary>Solution E30</summary>


  ```R
  pc$x %>% 
  as.data.frame()
  ggplot(aes(x=PC1, y=PC2, color=as.factor(mine.data$Depth)))+ 
  geom_point() +
  theme_classic()
  ```
</details>

# If you have time: gganimate

## Packages

`gganimate` extends the grammar of graphics as implemented by ggplot2 to
include animated graphics. For this exercise we will use the dataset in
the r package `gapminder`. Install and load both packages.

In order to render the animations you also need the package `gifski`,
this is a Github package. So if you have not already done so, you need
to:

  * Windows: Install [Rtools](https://cran.r-project.org/bin/windows/Rtools/) 
  * Mac OS: install Xcode from Mac App Store  
  * Linux: Install a compiler and various development libraries 

Then install the R package `devtools` followed by installing and loading `gifski`:

``` r
devtools::install_github("r-rust/gifski")
```

## Figures

1. Have a look at the dataset so you know what it contains.

2. Make a ggplot with
      - `GDP per capita` on the x-axis
      - `life expectacy` on the y-axis
      - point size by population
      - facet them by continent and year

    1. Change the x-axis so it has a log scale using ` scale_x_log10() `

    2. It would be nice to have some colors in the animation using the aes color, also in the `geom_point` layer add `alpha=0.7` for some transparancy and `show.legend = FALSE` to hide the color legend since there are so many countries.

3. We can see that something is happening over time, but this plot is
    not so easy to read. Instead we can use `gganimate` to see how it
    changes over time. Add the layer `transition_time()` with year as
    input. Also change the facet to using `facet_wrap` with only
    `continent` as variable for faceting. The animation will take some
    time to generate.

    1. Now you see how the GDP and life expectancy changes over time, but we don't see which frame corresponds to which year. To do that we can add a label doing that using `labs()`, use `title = 'Year: {frame_time}'`, and also change the labels for x-axis and y-axis to 'GDP per capita' and 'life expectancy', respectively.
    2. The points in figure are quite small, we could adjust the size range using `scale_size()`, make the range between say 5 and 15
    3. We could also specify a color scale manually. The `gapminder` package also includes a predefined color scale called `country_colors`. Specify this color scale using `scale_colour_manual()`


***
### Home: [R programming](https://github.com/bcfgothenburg/VT24/wiki/R-programming) 
***

_Developed by Maria Nethander, 2019. Modified by Malin Östensson, 2020_