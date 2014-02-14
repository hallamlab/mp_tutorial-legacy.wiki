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

### Readings & References
* [R Tutor: Introduction](http://www.r-tutor.com/r-introduction)
* [J. Leek, Data Analysis Coursera Course](http://blog.revolutionanalytics.com/2013/04/coursera-data-analysis-course-videos.html)
* [N. S. Matloff, The Art of R Programming (No Starch Press, 2011).](http://books.google.ca/books?id=4jL3sfm)
* [R. I. Kabacoff, Quick-R Statistics Blog](http://www.statmethods.net/)
* [H. Wickham, ggplot2](http://docs.ggplot2.org/current/)
* [D. Sarkar, Lattice:multivariate data visualization with R (Springer, 2008).](http://books.google.ca/books?id=gXxKFWkE9h0)

