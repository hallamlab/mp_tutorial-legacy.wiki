The R Statistical environment is a extremely useful and powerful framework for data exploration and analysis, being widely adopted by academia and industry alike. Many statistical and visualization packages have been developed by the open source community, giving users of R access to cutting edge frameworks. However, the openness and flexibility, variety of package behaviours, obscure internal data structures, and scattered pedagogical documentation give the environment a notoriously steep learning curve. Here we will outline a few useful procedures for loading, manipulating, and visualizing metagenomic data in R.

### Tutorial Goals:

1. Understand general problems when trying to load tabular formats in R.
2. Re-ordering data & Subsetting Data Frames
3. Understanding the 'wide' and 'long' table formats
4. Using the Visualization Framework `ggplot2`

### Prerequitites

* Install R Studio <http://www.rstudio.com/>
* Perl v5.x <http://www.perl.org/>

### Downloads

* Presentation Slides: [MetaPathways_Tutorial_Downstream_Analysis_R.pdf](../raw/master/downstream_analysis_r/files/MetaPathways_Tutorial_Downstream_Analysis_R.pdf), [MetaPathways_Tutorial_Downstream_Analysis_R.pptx](../raw/master/downstream_analysis_r/files/MetaPathways_Tutorial_Downstream_Analysis_R.pptx)
* Perl Pathway Extractor Script: [extract_pathway_table_from_pgdb.pl](../raw/master/pathway_analysis/code/extract_pathway_table_from_pgdb.pl)
* Pathway Classification Files: [meta_17.txt](../raw/master/downstream_analysis_r/files/meta_17.txt), [meta_17_hierarchy.txt](../raw/master/downstream_analysis_r/files/meta_17_hierarchy.txt)
* HOT Fosmid-end Pathway Pathways "Master" Table: [HOT_Sanger_pwy.wide.txt](../raw/master/downstream_analysis_r/files/HOT_Sanger_pwy.wide.txt)
* Venn Diagram Scripts: [venn_diagram2.r](../raw/master/downstream_analysis_r/code/venn_diagram2.r), [venn_diagram3.r](../raw/master/downstream_analysis_r/code/venn_diagram3.r), [venn_diagram4.r](../raw/master/downstream_analysis_r/code/venn_diagram4.r)
* Compete R Script: [mp_tutorial_downstream_analysis.R](../raw/master/downstream_analysis_r/code/mp_tutorial_downstream_analysis.R)

### 1. Loading Data into R

There are a number of ways to load data in to R, but one of the most common is via tab-separated (.tsv) or comma-separated (.csv) text file. This generally involves two steps: (1) navigating to your current working directory to the location that your data file sits with the `setwd()` command and (2) loading data into a Data Frame format using the `read.table()` command. Its worth noting that R has a number of internal Data Types to store data that fall beyond the scope of this document data including, Data Frames, Matrix Objects, Vectors, and Lists. [R Tutorial](http://www.r-tutor.com/r-introduction/basic-data-types) provides a basic overview and introduction, and more can be found in [The Art of R Programming](http://books.google.ca/books?id=4jL3sfm).

```python
## 1. Loading Data into R 

# set working directory to where your data is
# e.g. the downstream_analysis_r/code/ directory
setwd("~/mp_tutorial/downstream_analysis_r/code/")
pathways_wide <- read.table("../files/HOT_Sanger_pwy.wide.txt", sep="\t", header=T, row.names=1)
hot_metadata <- read.table("../files/HOT_Sanger_ex_var.csv.txt", sep="\t", header=T)
```

When using the read.table command it is important to specify the file path to your data, the separator character (in this case a tab `sep="\t"`), whether there is a header (`header=T` or `header=TRUE`), and the row to be used as a unique identifier if applicable (`row.names=1`). Row names of a file can not have duplicates and so much uniquely identify in a line. In our case the MetaCyc Base Pathways IDs serve this purpose, but in the case of the metadata containing experimental and environmental information about the files we left this out.

There are a number of ways this loading procedure. The most simple is that the path to the file is incorrect, so it is important to double check the location of the files. Another case relevant to the MetaCyc pathways is that some long pathway names contain characters that can confuse the parser (e.g. `';$%&<>`). The parser expects every row to have the same number of entries and will fail if it thinks otherwise. These are often removed by the find and replace functions of your favourite text editor. Many people also reformat and transform their files in Microsoft Excel.

A common cause of this that a field contains HTML characters which are notorious in causing the R parser to fail. The tab character `\t` in tab-separated allows for some resilience here. None the less, it is possible for the parer to fail silently, so it is a good idea to check the dimensions, the top, and the bottom of your parsed file using the `head()`, `tail()`, and `dim()` functions, respectively, making sure the number of entries match with your original file. 

```python
head(pathways_wide)
                         X1_upper_euphotic X6_upper_euphotic X2_chlorophyllmax X3_below_euphotic X5_uppermesopelagic X7_omz X4_deepabyss
SUCSYN-PWY                               0                16                10                 8                  17     13           16
PWY-6733                                 0                 1                 0                 0                   0      0            0
PWY-5274                                 0                 0                 0                 1                   0      0            0
PWY-6728                                 0                 0                 0                46                   0     59            0
PWY-241                                 12                 6                 8                 6                   7     12            7
TOLUENE-DEG-CATECHOL-PWY                 0                 0                 0                 1                   0      0            0
tail(pathways_wide)
                   X1_upper_euphotic X6_upper_euphotic X2_chlorophyllmax X3_below_euphotic X5_uppermesopelagic X7_omz X4_deepabyss
P283-PWY                           0                 0                 0                 1                   0      2            1
PWY-5535                           2                 4                 0                 4                   6      8            7
GLUTATHIONESYN-PWY                 3                 0                 1                 0                   1      7            3
GLUTSYNIII-PWY                    18                14                 9                13                   6     12           13
PWY-6896                           0                 1                 1                 0                   2      2            0
PWY-5723                           0                 0                 0                 0                   0     35            0
dim(pathways_wide)
[1] 654   7
head(hot_metadata)
              sample depth  temp salinity  DOC     NOx    DIP   oxy    DIC
1   1_upper_euphotic    10 26.40    35.08 78.0     1.0   41.0 204.6 1967.6
2   6_upper_euphotic    70 24.93    35.21 79.0     1.3   16.0 217.4 1981.8
3   2_chlorophyllmax   130 22.19    35.31 69.0   284.8   66.2 204.9 2026.5
4   3_below_euphotic   200 18.53    35.04 63.0  1161.9  274.2 198.8 2047.7
5 5_uppermesopelagic   500  7.25    34.07 47.0 28850.0 2153.0 118.0 2197.3
6              7_omz   770  4.78    34.32 39.9 41890.0 3070.0  32.3 2323.8
tail(hot_metadata)
              sample depth  temp salinity  DOC     NOx    DIP   oxy    DIC
2   6_upper_euphotic    70 24.93    35.21 79.0     1.3   16.0 217.4 1981.8
3   2_chlorophyllmax   130 22.19    35.31 69.0   284.8   66.2 204.9 2026.5
4   3_below_euphotic   200 18.53    35.04 63.0  1161.9  274.2 198.8 2047.7
5 5_uppermesopelagic   500  7.25    34.07 47.0 28850.0 2153.0 118.0 2197.3
6              7_omz   770  4.78    34.32 39.9 41890.0 3070.0  32.3 2323.8
7        4_deepabyss  4000  1.46    34.69 37.5 36560.0 2558.0 147.8 2325.5
dim(hot_metadata)
[1] 7 9
```

### 2. Slicing and Dicing Data Frames

One of the powerful features of R is the fact that you can specify specific rows and columns of a Data Frame using numbers, arrays of numbers, row or column names, or vectors of logical operators. This is done by using the square brackets `[` and `]`. For example, `pathways_wide[1,]` selects the first row, while `pathways_wide[,1]` specifies the first column. Equivalently we can look above to the names of the first row and first column and select them using `pathways_wide["SUCSYN-PWY",]` and `pathways_wide[,"X1_upper_euphotic"]`,  respectively. One can also use the dollar sign operator `$` to access specific columns of a Data Frame or Vector object, e.g, `pathways_wide$"X1_upper_euphotic"`. So, there are many ways to do the same thing.

Ranges of pathways can be specified with with the range operator `:`, for example, `2:5` generates a vector of numbers from 2-5 and when placed in the square bracket selector allows one to select rows 2-5 `pathways_wide[2:5,]` or columns 2-5 `pathways_wide[,2:5]`. Finally, one can also use a logical vector to select columns and rows conditionally, `pathways_wide[,1] > 1` creates a logical vector of `TRUE` and `FALSE` elements based on the logical operation `> 1`. These can be combined together to create complex conditions. A list of logical operators in R can be found [here](http://www.statmethods.net/management/operators.html).

```python
pathways_wide[1,] # first row
pathways_wide[,1] # first column

# select by row and column names instead of numbers
pathways_wide["SUCSYN-PWY",]
pathways_wide[,"X1_upper_euphotic"]

# the dollarsign operator can be used to access columns
pathways_wide$"X1_upper_euphotic"

# To find which pathways had a more than one ORF we can use a logical operator
# to give a logical vector
pathways_wide[,1] > 1

# and these can be quite complex:
# "both column 1 and column 2 are true but column 3 is less than 10
complex_cond <- (((pathways_wide[,1] > 1) & (pathways_wide[,2] > 1) ) | pathways_wide[,3] > 0)

# Also to find out how many there are you can just sum the vector
sum( complex_cond )
```

Here we used the R assignment operator `<-` to save the vector to a variable `complex_cond`. The total number of `TRUE` values can be obtained by calling the `sum()` function on the logical vector, e.g., `sum(complex_cond)`. The main utility of these logical vectors is the sub-setting and selection of Data Frame, Matrix objects, and other Vectors via `[]` or the `subset()` function.

```python
# these are useful because we can now use these to select partiular parts of the matrix
# e.g. this only displays the pathways where column 1 was greater than 1
pathways_wide[pathways_wide[,1] > 1,]

# there is a nice convenience function `subset` that also does the same thing
subset(pathways_wide, "X1_upper_euphotic" > 0)
```

### Example: Venn Diagrams

Two questions to ask when comparing predicted pathways is what is shared and what is unique? The boils down to a set-difference operation, and these results can be displayed visually as Venn Diagrams or Euler Diagrams (area-scaled Venn Diagrams). However for more complicated Venn Diagrams the number of possible sets grows quickly, so the functions [venn_diagram2.r](../raw/master/downstream_analysis_r/code/venn_diagram2.r), [venn_diagram3.r](../raw/master/downstream_analysis_r/code/venn_diagram3.r), [venn_diagram4.r](../raw/master/downstream_analysis_r/code/venn_diagram4.r) were written to perform this set-difference analysis automatically and feed the results to the [VennDiagram R package](http://www.biomedcentral.com/1471-2105/12/35) to produce publication-ready Venn Diagrams and member lists.

```python
try(library("devtools"), install.packages("devtools")) # used to source functions from the internet
library("devtools")
source_url("http://raw.github.com/nielshanson/mp_tutorial/master/downstream_analysis_r/code/venn_diagram2.r")
source_url("http://raw.github.com/nielshanson/mp_tutorial/master/downstream_analysis_r/code/venn_diagram3.r")
source_url("http://raw.github.com/nielshanson/mp_tutorial/master/downstream_analysis_r/code/venn_diagram4.r")
```

In our running example, we made the column names of `pathways_wide` represent the unique identifiers of pathways. These can be accessed using the `rownames()` function. There is also a companion `colnames()` when are useful when you want to find header variables of a Data Frame or Matrix. Using `rownames(pathways_wide)` will return a vector of the unique pathway identifiers. Combing this with our newly found logical operator skills we can find the list of pathways found in each sample and save them each into a variable:
```python
# can use rownames and colnames to get pathway names and column variable names
rownames(pathways_wide)
colnames(pathways_wide)

# use our newly found skills to identify which pathways had a signal in each 
# sample
pwys_10m <- rownames(pathways_wide)[pathways_wide[,"X1_upper_euphotic"] > 0]
pwys_70m <- rownames(pathways_wide)[pathways_wide[,"X6_upper_euphotic"] > 0]
pwys_130m <- rownames(pathways_wide)[pathways_wide[,"X2_chlorophyllmax"] > 0]
pwys_200m <- rownames(pathways_wide)[pathways_wide[,"X3_below_euphotic"] > 0]
pwys_500m <- rownames(pathways_wide)[pathways_wide[,"X5_uppermesopelagic"] > 0]
pwys_770m <- rownames(pathways_wide)[pathways_wide[,"X7_omz"] > 0]
pwys_4000m <- rownames(pathways_wide)[pathways_wide[,"X4_deepabyss"] > 0]
```

We can then combine these with one of the `venn_diagram` functions. Each function takes the same general argument structure, taking a list of objects in each set, name identifiers for each set. Optionally a vector specifying colors for each set variable and a boolean variable `euler` to specify is scaling of each Venn Diagram area should be attempted can also be specified:
```python
my_sets <- venn_diagram3(<list1>,<list2>,<list3>, "name1", "name2", "name3", colors= c("red","green","blue"), euler=FALSE)
```

We can see how we can use this function to create a number of interesting set-comparisons from our sample scripts
```python
# We can now use these as inputs to the our venn_diagram scripts
quartz()
venn_10m_and_4000m <- venn_diagram2(pwys_10m, pwys_4000m,
                                    "10m", "4000m")
quartz()
venn_10m_70m_130m <- venn_diagram3(pwys_10m, pwys_70m, pwys_130m,
                                   "10m", "70m", "130m")
quartz()
venn_500m_770m_4000m <- venn_diagram3(pwys_500m, pwys_770m, pwys_4000m,
                                      "500m", "770m", "4000m")
quartz()
venn_10m_70m_130m_200m <- venn_diagram4(pwys_10m, pwys_70m, pwys_130m, pwys_200m,
                                        "10m", "70m", "130m", "200m")
quartz()
venn_200m_500m_770m_4000m <- venn_diagram4(pwys_200m, pwys_500m, pwys_770m, pwys_4000m,
                                           "200m", "500m", "770m", "4000m")
```

Notice that the `quartz()` function (OSX) or `x11()` is used to create a new plot for each Venn Diagram.

It should also be noted that `venn_diagram` functions return lists of members in each set defined by the text name arguments separated by underscore `_` characters:

`name1_name2` - contains a list of members unique to sets `name1` and `name2`
`name1_only` - contains a list of members unique to `set1`
`name1` - contains a list of members in the `name1` set

These lists are accessed from the returned `my_sets` object above by the dollar sign operator `my_sets$"name1_name2"`. These can be used in a further set-difference comparisons to find pathways common to the surface and the dark ocean. This time we'll set `euler=TRUE` to attempt to scale the relative volumes of the sets.
```python
# it can also be valuable to compare interesting pathway sets from the above venn_diagrams
# e.g. pathways common to 10m, 70m, and 130m, against pathways common to
# 500m, 770m, and 4000m
my_colors = c("#29A7A7", "#C000C0") # custom colors
# combine function 'c' turns arguments into vectors

# the euler option attempts to scale the relative sizes of the 
# cirles (not always possible for more complex diagrams)
compare_cores <- venn_diagram2(venn_500m_770m_4000m$"500m_770m_4000m", venn_10m_70m_130m$"10m_70m_130m",
                               "Deep", "Surface", colors=my_colors, euler=TRUE)
```

![venn6.png](../raw/master/downstream_analysis_r/images/venn6.png)

Here it is important to note that many functions in R accept a vector of color values to specify colors for plots using the combine function `c()`, e.g., `my_colors = c('red','green','blue')`.  Specific colors can be specified [in HEX](http://en.wikipedia.org/wiki/Web_colors) by their proportion of red, green, and blue, which is useful when specifying specific color sets perhaps via, [Color Brewer](http://colorbrewer2.org/), [iwanthue](http://tools.medialab.sciences-po.fr/iwanthue/), [Adobe Kuler](https://kuler.adobe.com/create/color-wheel/), [ColorSnapper](http://colorsnapper.com/), [ColorPic](http://www.iconico.com/colorpic/) (Windows), etc.

## 2. Distributions

### R Graphics
An important thing to get a handle on before doing any further analysis is to get handle on the distribution of the data and decide whether there needs to be any transformation or standardization. We will relativize (turn into percentage) the counts by sample using the `scale()` and `colSums()` functions, and visualize them using the `hist()` and `density()` functions.
```python
# relativeize counts by their column sums
pathways_wide.rel <- scale(pathways_wide, center=FALSE, scale=colSums(pathways_wide))

# take a look at the two distributions
par(mfrow=c(1,2))
hist(as.matrix(pathways_wide), xlab="Raw ORFs", main="Raw Counts", col="light blue")
hist(as.matrix(pathways_wide.rel), xlab="Relative ORFs", main="Relative Counts", col="light green")
par(mfrow=c(1,1)) # reset graph to 1x1
```

![](../raw/master/downstream_analysis_r/images/rgraphics_rel.png)

R's internal graphics functions like `plot()` and `hist()` have a number of internal options that control the line width, point size, margins, etc. We won't go into detail, but a common feature is to use `par(mfrow=c(1,2))` set a matrix to plot side-by-side. Its just important to note that each time the `quartz()` or `x11()` functions are used these internal plotting parameters are reset. It is also important to reset them to the 1x1 state when done `par(mfrow=c(1,2))`.

We can also do a similar thing with different data transforms like `log()` and `sqrt()`:
```python
par(mfrow=c(2,3))
hist(pathways_wide.rel, xlab="Relative ORFs", main="hist", col="dark blue")
hist(log(pathways_wide.rel+1), xlab="Relative ORFs (Log)", main="hist (log)", col="dark green")
hist(sqrt(pathways_wide.rel), xlab="Relative ORFs (Square Root)", main="hist (sqrt)",col="tomato")
plot(density(pathways_wide.rel), xlab="Relative ORFs", main="density", col="dark blue")
plot(density(log(pathways_wide.rel+1)), xlab="Relative ORFs (Log)", main="density (log)", col="dark green")
plot(density(sqrt(pathways_wide.rel)), xlab="Relative ORFs (Square Root)", main="density (sqrt)", col="tomato")
par(mfrow=c(1,1))
```

![venn6.png](../raw/master/downstream_analysis_r/images/rgraphics_dists.png)
Notice that the `xlab`, `ylab`, and `main` parameters allow you to change axis titles and a main title. The `col` parameter allows you to specify colors for a plot. This pattern is repeated across many functions in R and it is often helpful to try. One other nifty feature about R is that it has a number of internal color names that it keeps in memory. You can try the `colors()` function or `demo("colors")` to see all the possibilities.

We might also take this time to highlight another really useful function `pairs()` to compare all the environmental metadata. This is a quick way to visualize all the environmental data relative to each other.

```python
pairs(hot_metadata)
```

![](../raw/master/downstream_analysis_r/images/pairs_plot.png)


### ggplot() and qplot()

One visualization package I wanted to highlight in particular that is capable of producing high-quality plots is ggplot2. Based on the philosophy of [Grammar of Graphics](http://www.amazon.com/Grammar-Graphics-Statistics-Computing/dp/0387245448) by Leland Wilkinson, ggplot2 allows you to control all the primitives while creating a visualization. This increased control is, of course, counter acted by a steep learning curve. A [full introduction](http://www.mathtube.org/lecture/video/visualising-data-ggplot2) by its developer Hadley Wickham (Rice University) is highly recommended to get started. Here we will just detail some examples using it with the current dataset.

`qplot()` (aka 'quick plot') is a simplified conveniene function of the full `ggplot()` function. Here we outline how we can create the same histogram and density plots above in this new framework.

```python
# we can do the same using qqplot using the histgram and density geom patterns
try (library("ggplot2"), install.packages("ggplot2"))
library("ggplot2")

# since ggplot is a different visualization environment than the standard R graphics
# a separate function as been created to display plots together
source_url("http://raw.github.com/nielshanson/mp_tutorial/master/downstream_analysis_r/code/multiplot.r")

# in this case ggplot will expect our data as a vector of numbers
pathways_wide.vector <- as.vector(as.matrix(pathways_wide))
pathways_wide.rel.vector <- as.vector(pathways_wide.rel)

# same as above but in qplot
p1 <- qplot(pathways_wide.vector, 
            geom="histogram",
            xlab="Raw ORFs", main="Raw Counts")
p2 <- qplot(pathways_wide.rel.vector, 
            geom="histogram",
            xlab="Relative ORFs",
            main="Relative Counts")
quartz()
multiplot(p1, p2, cols=2)
```

![qplot_rel.png](../raw/master/downstream_analysis_r/images/qplot_rel.png)

Since `qplot()` operates in a way outside R graphics, it has its own multiple plot function `multiplot()`. Notice that each `qplot()` call is saved as an object and then plotted by calling it in `multiplot()`. Each plot can be put in its own window by just executing the object directly

```python
p1
p2
``` 
Continuing on, we can do the same with the other plot.
```python
# same as above but in qplot
p1 <- qplot(pathways_wide.rel.vector, xlab="Relative ORFs", main="hist", geom="histogram")
p2 <- qplot(log(pathways_wide.rel.vector + 1), xlab="Relative ORFs (Log)", main="hist (log)", geom="histogram")
p3 <- qplot(sqrt(pathways_wide.rel.vector), xlab="Relative ORFs (Square Root)", main="hist (sqrt)", geom="histogram")
p4 <- qplot(pathways_wide.rel.vector, xlab="Relative ORFs", main="density", geom="density")
p5 <- qplot(log(pathways_wide.rel.vector + 1), xlab="Relative ORFs (Log)", main="density (log)", geom="density")
p6 <- qplot(sqrt(pathways_wide.rel.vector), xlab="Relative ORFs (Square Root)", main="density (sqrt)", geom="density")
quartz()
multiplot(p1, p4, p2, p5, p3, p6, cols=3)
```

![qplot_dists.png](../raw/master/downstream_analysis_r/images/qplot_dists.png)

However, we are almost skipping entirely over the basic functionality of `qplot()` which allows you to specify two factors from a data frame and plot them. Here we did it and also fitted a regression line.

```python
library(MASS)
quartz()
qplot(x=depth, y=temp, data=hot_metadata) + stat_smooth(method=rlm, formula = y ~ log(x))
```

![qplot_dists.png](../raw/master/downstream_analysis_r/images/qplot_regress.png)

Though depreciated for the [GGally package](http://cran.r-project.org/web/packages/GGally/). The function `plotmatrix()` is a powerful method for comparing the environmental data with fitted linear regression lines.

```python
# though this is deprecated for GGally, its ability to quickly work with dataframes
# is still valuable
quartz()
plotmatrix(log(hot_metadata[2:length(hot_metadata)]), colour="gray20") + geom_smooth(method="lm")
```

![qplot_dists.png](../raw/master/downstream_analysis_r/images/plotmatrix_hot.png)

Here is the equivalent in the more mature `GGally` package.

```python
# the equivalent plot in GGally
try(install.packages("GGally"), library("GGally"))
library("GGally")
library(MASS) # robust linear regression
ggpairs(hot_metadata[2:length(hot_metadata)], 
        upper= list(continuous = "smooth", params = c(method = "rlm")), 
        lower = list(continuous = "smooth", params = c(method = "rlm")))
```

![qplot_dists.png](../raw/master/downstream_analysis_r/images/ggally_ggpairs.png)

### 3. Hierarchical Clustering

A common practice to determine that relative similarity of our samples is to hierarchically cluster them. This is the same procedure we applied in [[Taxonomic Analysis]] to our 16S, COG or RefSeq taxonomies. We won't go into too much detail here into the details and simply use the Bray-Curtis dissimilarity metric with Ward's clustering method which is known to be effective with ecological data.

```
# going forward we will look at the square root of relative counts
pathways_wide.hel <- sqrt(pathways_wide.rel)

source_url('http://raw.github.com/nielshanson/mp_tutorial/master/taxonomic_analysis/code/pvclust_bcdist.R')
# 1000 bootstraps usually good enough for p-values
pathways_wide.hel.pv_fit <- pvclust(pathways_wide.hel, method.hclust="ward", method.dist="bray–curtis", n=1000)
quartz()
plot(pathways_wide.hel.pv_fit, main="Pathway Clustering")
```

![](../raw/master/downstream_analysis_r/images/pvclust_path_hel.png)

Looking at the plot we decide on slicing at approximately 0.32 on the dendrogram to create three groups.

```
pathways_wide.hel.groups <- cutree(pathways_wide.hel.pv_fit$hclust, h=0.32) # slice dendrogram for groups
```

### 4. Dimensionality Reduction

This might also be a good point to apply a dimensionality reduction technique to our data, like Princile Component Analysis (PCA) or Non-metric Multidimensional Scaling (NMDS), to highlight clusters. Chris covered these in detail in his [[Canonical Analysis]] lecture, however, to make the results a little more presentable it is possible to use the `ggplot2` library, highlighting our clustering groups on the resulting plot.
```
library(vegan) # use the vegan

# a basic PCA analysis of pathways
pathways_wide.hel.pca <- rda(t(pathways_wide.hel))
p <- length(pathways_wide.hel.pca$CA$eig)
pathways_wide.hel.pca.sc1 <- scores(pathways_wide.hel.pca, display="wa", scaling=1, choices=c(1:p))
variance = (pathways_wide.hel.pca$CA$eig / sum(pathways_wide.hel.pca$CA$eig))*100

# plot scaling 1
quartz("Pathways Scaling 1: PCA")
qplot(pathways_wide.hel.pca.sc1[,1], 
      pathways_wide.hel.pca.sc1[,2], 
      label=rownames(pathways_wide.hel.pca.sc1), 
      size=2, geom=c("point"), 
      xlab= paste("PC1 (", round(variance[1],2) ," % Variance)"), 
      ylab= paste("PC2 (", round(variance[2],2) ," % Variance)"), 
      color=factor(pathways_wide.hel.groups)) + 
      geom_text(hjust=-0.1, vjust=0, colour="black", size=3) + theme_bw() + theme(legend.position="none") + xlim(-0.6, 0.6)
```

![](../raw/master/downstream_analysis_r/images/qplot_pca.png)

We can do the same with NMDS.

```
pathways_wide.hel.nmds <- metaMDS(t(pathways_wide.hel), distance = "bray")
quartz("Pathways NMDS - Bray")
qplot(pathways_wide.hel.nmds$points[,1], pathways_wide.hel.nmds$points[,2], label=rownames(pathways_wide.hel.nmds$points), size=2, geom=c("point"), 
      xlab="MDS1", ylab="MDS2", main=paste("NMDS/Bray - Stress =", round(pathways_wide.hel.nmds$stress,3)), color=factor(pathways_wide.hel.groups)) + 
  geom_text(hjust=-0.1, vjust=0, colour="black", size=3) + theme_bw() +theme(legend.position="none") + xlim(-0.5,1.0)
```

![](../raw/master/downstream_analysis_r/images/qplot_nmds.png)

### 5. Changing from Long table to Wide Table

Now in order to effectively use the `ggplot()` function, we need to effectively translate our pathway table in the Wide Table format (with factors on both the horizontal and vertical axes) to the Long Table format where each row represents one observation with factors on the columns.

##### Wide Table
The `sample` factor is represented along the columns, while the `pathway` factor is specified on the rows. The `value` is implied.
 | sample1 | sample2 | sample3
:--:|:--:|:--:|:--:
pwy1 | 2 | 5 | 4 
pwy2 | 4 | 6 | 9 
pwy3 | 2 | 5 | 7 

##### Long Table
Each row represents a separate observation, while each column represents a factor level.
pathway | sample | value
:--:|:--:|:--:
pwy1 | sample1 | 2 
pwy2 | sample1 | 5
pwy3 | sample1 | 4 
pwy1 | sample2 | 4 
pwy2 | sample2 | 6
pwy3 | sample2 | 9 
pwy1 | sample3 | 2 
pwy2 | sample3 | 5
pwy3 | sample3 | 7

In R there is a very convenient `melt()` function from the `reshape2` package which allows you to translate your table from wide to long.

```
try( library("reshape2"), install.packages("reshape2") )
library("reshape2") 

# add pathways from rowsnames to matrix
pathways_wide.hel <- cbind(pwy=rownames(pathways_wide.hel), pathways_wide.hel)
# go from wide to long table format
pathways_long <- melt(pathways_wide.hel)
colnames(pathways_long)[1] = "pwy"
colnames(pathways_long)[2] = "samp"
```

It is important to use the `head()` and `tail()` functions here to ensure the translation went smoothly. `melt()` has an option `id.vars` which allows you to specify explicitly which variables in your table are identifying factors, e.g., sample name or environmental conditions.

At this point it is important to provide a factor order for each of your variables as `ggplot` will use this order when it plots the different variables. This is particularly important for qualitative variables that often have categories instead of a numerical order, e.g., taxa, pathway, sample, cluster group, cluster order, etc. Here we set the samples to the clustering order we got in our hierarchical clustering above using the `factor()` function, where `levels=` takes a vector of values in a particular order. 

```python

# in this case we organize by samples the cluster order
samp_order <- pathways_wide.hel.pv_fit$hclust$labels[pathways_wide.hel.pv_fit$hclust$order]
pathways_long$samp <- factor(pathways_long$samp, levels = samp_order)
```

It is important to know that the `rev()` function here can reverse an order in case your plots do something backwards to what you want. Additionally, our cluster groups from the hierarchical clustering are numbers, `1`, `2`, and `3`, and R will treat them as quantitative variable by default. However, we want them to be treated as individual groups so we will use the `factor()` function again. Here we add the cluster group as a new factor `clust_group` to `pathways_long` organized by the sample vector `pathways_long$samp`.

```python
# add cluster groups
pathways_long$clust_group <- as.vector(pathways_wide.hel.groups[as.vector(pathways_long$samp)])
pathways_long$clust_group <- as.factor(pathways_long$clust_group) # set group numbers as factors
```

Now because MetaCyc pathways exist in a number of hierarchical classes, e.g., Activation, Biosynthesis, Degradation, Energy, etc., it is useful to ascribe factors for the different levels of the hierarchy. [meta_17.txt](../raw/master/downstream_analysis_r/files/meta_17.txt) contains a mapping list of the unique pathway short names used by Pathway Tools and a more human-readable long name. Here we add the long pathway name as a `pwy_long` factor:
```python 
# add long pathway names 
meta_17 <- read.table("../files/meta_17.txt", sep="\t", header=T, row.names=1)
pathways_long$pwy_long = meta_17[pathways_long$pwy,1]
```

We also have provided [meta_17_hierarchy.txt](../raw/master/downstream_analysis_r/files/meta_17_hierarchy.txt) which declines each pathway into its classes at multiple levels of the MetaCyc hierarchy. Here we two levels to the long pathway table as factors `pwy_level1` and `pwy_level2` and then apply a small correction for pathways that were missed by this version (MetaCyc 17.0), which SRI updates approximately every 6 months.

```
# download metacyc hierarchy & level the factors
meta_17_hier <- read.table("../files/meta_17_hierarchy.txt", sep="\t", header=F, row.names=1)
meta_17_hier$V3 <- factor(meta_17_hier$V3, levels=unique(meta_17_hier$V3))
meta_17_hier$V4 <- factor(meta_17_hier$V4, levels=unique(meta_17_hier$V4))
meta_17_hier$V5 <- factor(meta_17_hier$V5, levels=unique(meta_17_hier$V5))

# add additional pathway levels 
pwy_level1 <- meta_17_hier[pathways_long$pwy,2]
pwy_level2 <- meta_17_hier[pathways_long$pwy,3]
pathways_long <- cbind(pathways_long, pwy_level1)
pathways_long <- cbind(pathways_long, pwy_level2)

# small correction for pathways not found in hierarchy
missing <- setdiff(unique(pathways_long$pwy), rownames(meta_17_hier))
pathways_long <- pathways_long[!(pathways_long$pwy %in% missing),]
```

Finally we would like our pathways ordered by the levels of the hierarchy, remember that we have to use the same order for the factors `pwy` and `pwy_long`
```
# order pathways first by level V3 and then by V4
pwy_order <- intersect(rownames(meta_17_hier[order(meta_17_hier[,"V3"], meta_17_hier[,"V4"]),]), 
                       unique(pathways_long$pwy))
# factor pathways
pathways_long$pwy <- factor(pathways_long$pwy, levels = pwy_order)
pathways_long$pwy_long <- factor(pathways_long$pwy_long, levels = unique(pathways_long$pwy_long[order(pathways_long$pwy)]))
```

After all that you should now have your pathways in the Long Table format:

```
head(pathways_long)
                       pwy              samp      value clust_group
1               SUCSYN-PWY X1_upper_euphotic 0.00000000           1
2                 PWY-6733 X1_upper_euphotic 0.00000000           1
3                 PWY-5274 X1_upper_euphotic 0.00000000           1
4                 PWY-6728 X1_upper_euphotic 0.00000000           1
5                  PWY-241 X1_upper_euphotic 0.06514047           1
6 TOLUENE-DEG-CATECHOL-PWY X1_upper_euphotic 0.00000000           1
                                                 pwy_long   pwy_level1                        pwy_level2
1                                 caffeine biosynthesis I Biosynthesis SECONDARY-METABOLITE-BIOSYNTHESIS
2                               abietic acid biosynthesis Biosynthesis SECONDARY-METABOLITE-BIOSYNTHESIS
3                               cichoriin interconversion Biosynthesis SECONDARY-METABOLITE-BIOSYNTHESIS
4                           levopimaric acid biosynthesis Biosynthesis SECONDARY-METABOLITE-BIOSYNTHESIS
5 dimethylsulfoniopropionate biosynthesis I (Wollastonia) Biosynthesis SECONDARY-METABOLITE-BIOSYNTHESIS
6       D-myo-inositol (1,3,4)-trisphosphate biosynthesis Biosynthesis SECONDARY-METABOLITE-BIOSYNTHESIS
```

### 6. Using ggplot()

Now that we did all that work to get our table into the Long format, we are now have our pathway dataset compatible with the `ggplot()` function in the `ggplot2` library. ggplot is special in that it allows you to construct a plot from your dataset, controlling the position of axes and geometric encodings based on the factors and orders associated with your dataset, which can be very powerful.

The basic `ggplot()` call first sets up the Data Frame that is going to be used as well as the factors that are going to be used on the x- and y- axes with the asthetics function `aes()`
```
g <- ggplot(DataFrame, aes(x=samp,y=pwy_level1))
```
Note that we 'saved' the plot to a variable `g`.

We can add features driven by our data factors incrementally to the plot. For example, we can allow our data to be encoded by geometric points `geom_point()`, the size of which scales according to the `value` factor and their color by the `samp` factor.
```
g <- g + geom_point(aes(size=value, color=samp)) 
```
There are a large number of `geom` function to choose from which gives you the power to produce a variety of plots.
```
geom_abline, geom_bar, geom_boxplot, geom_density, geom_errorbar,
geom_histogram, geom_rect, geom_smooth, geom_tile, geom_violin
```
##### Faceting

Another powerful features is called faceting. This allows you to plot many small multiple subsets of your data based on some kind of category or data condition. The two main functions for this are the `facet_wrap() ` or `facet_grid()` functions. For example, the following would allow you to separate our plots by sample:
```
facet_wrap(~ samp)
```
![](../raw/master/downstream_analysis_r/images/ggplot_facet_ex.png)

#### ggplot2() in action

Here are a few examples of `ggplot()` in action on the pathway data just to show you some of the diversity of plots available.

```
g <- ggplot(subset(pathways_long, value >0), aes(x=samp,y=pwy_level1)) +
     geom_point(aes(size=value, color=clust_group)) + 
     theme_bw() + 
     theme(axis.text.x = element_text(angle = 90, vjust = 0.5, hjust = 1)) + 
     labs(x = "Samples", y = "Pathways")
g
```
![](../raw/master/downstream_analysis_r/images/ggplot_ex1.png)

```
g <- ggplot(subset(pathways_long, value >0), aes(x=samp,y=pwy_level2)) +
     geom_point(aes(size=value, color=clust_group)) + 
     theme_bw() + 
     theme(axis.text.x = element_text(angle = 90, vjust = 0.5, hjust = 1)) + 
     labs(x = "Samples", y = "Pathways")
g
```
![](../raw/master/downstream_analysis_r/images/ggplot_ex2.png)

```
g <- ggplot(pathways_long, aes(pwy_level1)) +
     geom_bar(aes(fill=samp)) + 
     theme_bw() + 
     coord_flip() + 
     facet_wrap(~ samp, ncol = 7)
g
```
![](../raw/master/downstream_analysis_r/images/ggplot_ex3.png)

```
g <- ggplot(pathways_long, aes(pwy_level2)) +
     geom_bar(aes(fill=samp)) + 
     theme_bw() + 
     coord_flip() + 
     facet_wrap(~ samp, ncol = 7) + 
     theme(legend.position="none")
g
```
![](../raw/master/downstream_analysis_r/images/ggplot_ex4.png)

```
g <- ggplot(pathways_long, aes(pwy_level2, fill=samp)) +
     geom_bar() + 
     theme_bw() + 
     coord_flip()
g
```
![](../raw/master/downstream_analysis_r/images/ggplot_ex5.png)

```
g <- ggplot(pathways_long, aes(value)) +
     geom_density( aes(fill=samp, alpha=0.6)) + 
     facet_wrap(~ clust_group, ncol=3) +
     theme_bw() + 
     theme(legend.position="none")
g
```
![](../raw/master/downstream_analysis_r/images/ggplot_ex6.png)

```
g <- ggplot(pathways_long, aes(value)) +
     geom_histogram( aes(fill=samp)) + 
     facet_wrap(~ clust_group, ncol=7) +
     theme_bw() + 
     theme(legend.position="none")
g  
```
![](../raw/master/downstream_analysis_r/images/ggplot_ex7.png)

### 7. Synthesis

Since all the above plots are created using vector graphic file types, SVG and or PDF, they can be put together in a publication-ready figure for integrative analysis, perhaps with a little dressing up in a graphic design software like Adobe Illustrator. An example is provided below:

![](../raw/master/downstream_analysis_r/images/analysis_synthesis.png)

### Readings & References
* [R Tutor: Introduction](http://www.r-tutor.com/r-introduction)
* [T. Hastie, StatLearn: Introduction to R and R-Studio Lecture](https://www.youtube.com/watch?v=jwBgGS_4RQA)
* [J. Leek, Data Analysis Coursera Course](http://blog.revolutionanalytics.com/2013/04/coursera-data-analysis-course-videos.html)
* [N. S. Matloff, The Art of R Programming (No Starch Press, 2011).](http://books.google.ca/books?id=4jL3sfm)
* [R. I. Kabacoff, Quick-R Statistics Blog](http://www.statmethods.net/)
* [H. Wickham, ggplot2](http://docs.ggplot2.org/current/)
* [D. Sarkar, Lattice:multivariate data visualization with R (Springer, 2008).](http://books.google.ca/books?id=gXxKFWkE9h0)
* [H. Chen, P. C. Boutros, 1471-2105-12-35, BMC Bioinformatics 12, 35 (2011).](http://www.biomedcentral.com/1471-2105/12/35)