The R Statistical environment is a extremely useful and powerful framework for data exploration and analysis, being widely adopted by academia and industry alike. Many statistical and visualization packages have been developed by the open source community, giving users of R access to cutting edge frameworks. However, the openness and flexibility, variety of package behaviours, obscure internal data structures, and scattered pedagogical documentation give the environment a notoriously steep learning curve. Here we will outline a few useful procedures for loading, manipulating, and visualizing metagenomic data in R.

### Tutorial Goals:

1. Understand general problems when trying to load tabular formats in R.
2. Re-ordering data & Subsetting Data Frames
3. Understanding the 'wide' and 'long' table formats
5. Using Visualization Frameworks: `ggplot2` and `lattice`

### Prerequitites

* Install R Studio <http://www.rstudio.com/>
* Perl v5.x <http://www.perl.org/>

### Downloads

* Presentation Slides: [MetaPathways_Tutorial_Downstream_Analysis_R.pdf](../raw/master/downstream_analysis_r/files/MetaPathways_Tutorial_Downstream_Analysis_R.pdf), [MetaPathways_Tutorial_Downstream_Analysis_R.pptx](../raw/master/downstream_analysis_r/files/MetaPathways_Tutorial_Downstream_Analysis_R.pptx)
* Perl Pathway Extractor Script: [extract_pathway_table_from_pgdb.pl](../raw/master/pathway_analysis/code/extract_pathway_table_from_pgdb.pl)
* Pathway Classification Files: [meta_17.txt](../raw/master/downstream_analysis_r/files/meta_17.txt), [meta_17_hierarchy.txt](../raw/master/downstream_analysis_r/files/meta_17_hierarchy.txt)
* HOT Fosmid-end Pathway Master-table: [HOT_Sanger_pwy.wide.txt](../raw/master/downstream_analysis_r/files/HOT_Sanger_pwy.wide.txt)
* Compete R Script: [mp_tutorial_downstream_analysis.R](../raw/master/downstream_analysis_r/code/mp_tutorial_downstream_analysis.R)

### 1. Loading Data into R

There are a number of ways to load data in to R, but one of the most common is via tab-separated (.tsv) or comma-separated (.csv) text file. This generally involves two steps: (1) navgating to your current working directory to the location that your data file sits with the `setwd()` command and (2) loading data into a Data Frame format using the `read.table()` command.

```
## 1. Loading Data into R 

# set working directory to where your data is
# e.g. the downstream_analysis_r/code/ directory
setwd("~/mp_tutorial/downstream_analysis_r/code/")
pathways_wide <- read.table("../files/HOT_Sanger_pwy.wide.txt", sep="\t", header=T, row.names=1)
hot_metadata <- read.table("../files/HOT_Sanger_ex_var.csv.txt", sep="\t", header=T)
```

When using the read.table command it is important to specify the file path to your data, the separator character (in this case a tab `sep="\t"`), whether there is a header (`header=T` or `header=TRUE`), and the row to be used as a unique identifier if applicable (`row.names=1`). Rownames of a file can not have duplicates and so much uniquely identify in a line. In our case the MetaCyc Base Pathways IDs serve this purpose, but in the case of the metadata containing experimental and environmental information about the files we left this out.

There are a number of ways this loading procedure. The most simple is that the path to the file is incorrect, so it is important to double check the location of the files. Another case relevant to the MetaCyc pathways is that some long pathway names contain characters that can confuse the parser (e.g. `';$%&<>`). The parser expects every row to have the same number of entries and will fail if it thinks otherwise. These are often removed by the find and replace functions of your favourite text editor.

A common cause of this that a field contains HTML characters which are notorious in causing the R parser to fail. The tab character `\t` in tab-separated allows for some resilience here. None the less, it is possible for the parer to fail silently, so it is a good idea to check the dimensions, the top, and the bottom of your parsed file using the `head()`, `tail()`, and `dim()` functions, respectively, making sure the number of entries match with your original file. 

```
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




### Readings & References
* [R Tutor: Introduction](http://www.r-tutor.com/r-introduction)
* [J. Leek, Data Analysis Coursera Course](http://blog.revolutionanalytics.com/2013/04/coursera-data-analysis-course-videos.html)
* [N. S. Matloff, The Art of R Programming (No Starch Press, 2011).](http://books.google.ca/books?id=4jL3sfm)
* [R. I. Kabacoff, Quick-R Statistics Blog](http://www.statmethods.net/)
* [H. Wickham, ggplot2](http://docs.ggplot2.org/current/)
* [D. Sarkar, Lattice:multivariate data visualization with R (Springer, 2008).](http://books.google.ca/books?id=gXxKFWkE9h0)

