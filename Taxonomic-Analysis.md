In this portion of the tutorial we will focus on the taxonomic output of MetaPathways. We are going to focus on three specific taxonomic outputs of MetaPathways and their use in conjunction with the [Metagenome Analyzer software (MEGAN)](http://ab.inf.uni-tuebingen.de/software/megan/), as well as downstream analyses in the R statistical environment. 

### Tutorial Goals:

1. Understand the basic background of the taxonomic signal related to the 16S rRNA, Clusters of Orthologous Genes (COGs), and MEGAN taxonomy.
2. Be able to prime taxonomic search results from MetaPathways for analysis in MEGAN via some convenient python scripts
3. Understand the declination of taxonomy in MEGAN and its ability to export samples
4. Basics of downstream hierarchical clustering in the R statistical environment.

### Prerequisites

* Python 2.x or greater
* Unix (or Unix-like) command-line (e.g. OSX Terminal)
* Install MEGAN - <http://ab.inf.uni-tuebingen.de/software/megan5/>
* Install R Studio - <http://www.rstudio.com/>

### Downloads

* Presentation Slides: MetaPathways_Tutorial_Taxonomic_Analysis.pdf
* MetaPathways output: Hawaii-ocean Time-series (HOT) Fosmid-ends - [HOT_Sanger.zip](../raw/master/taxonomic_analysis/code/HOT_Sanger.zip)
* metapathways_to_megan Python scripts: [metapathways_rRNA_to_megan.py](../raw/master/taxonomic_analysis/code/metapathways_rRNA_to_megan.py), [metapathways_COG_to_megan.py](../raw/master/taxonomic_analysis/code/metapathways_COG_to_megan.py), [metapathways_RefSeq_to_megan.py](../raw/master/taxonomic_analysis/code/metapathways_RefSeq_to_megan.py)
* Complete R Script:  [mp_tutorial_taxonomic_analysis.R](../raw/master/taxonomic_analysis/code/mp_tutorial_taxonomic_analysis.R)

#### Result Files
Here are results in case you get stuck at one point.
* MetaPathways (.megan.csv files): [HOT_Sanger_megan.csv.zip](../raw/master/taxonomic_analysis/asdf)
* MEGAN Output: [HOT_megan_table.txt](../raw/master/taxonomic_analysis/adsf)

### Taxonomic Annotation Methods

Within MetaPathways all three methods of taxonomic identification, rRNA genes, COGs, and Megan LCA Taxonomy, are implemented. 

**Ribosomal rRNA Genes**

Traditionally, phylogenomic studies in biology have relied on differences in morphology to classify species and taxa into evolutionary categories. Assuming that morphology and other phenotypes are correlated with the underlying inheritance of genetic information, they can be used to infer evolutionary relationships between species, enabling the construction of phylogenetic trees that detail likely evolutionary histories. Microorganisms are much less morphologically diverse than multicellular organisms, often limited to non-descript rod and cone shapes when viewed under the microscope. The development of culturing methods in the early 20th century allowed for further classification of bacteria based on their chemical and environmental growth requirements; however, even when these growth requirements and morphology are combined, the amount of taxonomic and evolutionary trends that can be inferred is limited. So it was initially thought that microorganisms were quite simple and that most of the genetic and functional diversity was constrained to the multicellular organisms within the ‘five kingdoms’ model of life.

However, with the ability to examine the DNA via the development molecular sequencing techniques, certain genes were discovered to be taxonomically relevant. The most prominent of which are Ribosomal rRNA genes, which were discovered to have hyper-variable regions that could be strongly associated with taxonomic identity (Figure 1a and 1b), and were highly-conserved in terms of sequence because of the essential nature of messenger mRNA into functional proteins. From the comparison of rRNA sequences between microorganisms, a novel phylogenetic ‘tree-of-life’ emerged showing the now generally accepted three domains of life: (1) Bacteria, (2) Archaea, and (3) Eukaryotes, usurping the previous ‘five kingdom’ model, and revealing a soberingly large unexplored taxonomic diversity existing within microorganisms (Figure 1c).

![../raw/master/taxonomic_analysis/images/figure_X_rRNA_tree_nh.png](../raw/master/taxonomic_analysis/images/figure_X_rRNA_tree_nh.png)

Figure 1: The small-subunit 16S rRNA gene is highly correlated with taxonomic signal. (a) The E. coli 16S rRNA transcript and its folding structure contains four main domains (5’, C, 3’M and 3’m) and nine hyper-variable regions (V1-V9) correspond to areas of higher mutation mutation rate relative to the rest of the molecule which can be highly correlated with taxonomy. (b) A linearized diagram of the 16S rRNA showing the relative position of the hyper variable regions and the domains. (c) By aligning rRNA sequences from multiple organisms a three-domain phylogenetic tree can be generated showing a large proportion of genetic diversity is representing by microorganisms.

Newly sequenced Ribosomal rRNA genes from metagenomic and targeted amplification studies (e.g., pyrotags), both small (16S and 18S) and large (23S and 28S) rRNA subunits, are now extensively cataloged and curated within specialized databases (GreenGenes, Silva, RDP2, etc.), ever growing the representative taxonomic databases available. Searching these databases is now the well-accepted way to generate a taxonomic profile from environmental sequences; however, because of variable amplification of ‘universal’ primers during a targeted rRNA sequencing experiment, e.g., the biases that occur during the polymerase chain reaction (PCR) step, the profiles obtained are often only semi-quantitative, leading some researchers to focus on the range and patterns of taxonomic diversity rather than the abundance of its members. With metagenomics, since sequencing is not targeted by primers, the reverse is true. The abundances of observed 16S are likely more quantitative (barring any natural copy number changes during the natural bacterial life cycle). But, since sequencing is untargeted, the range of taxonomic diversity observed may be limited to the most abundant taxa, leaving much of the ‘rare biosphere’ unrepresented in the sample. Combined pyrotag and metagenomic sequencing of samples is a common strategy to reconcile the limitations of each method.

**Clusters of Orthologous Genes (COGs)**

While the ribosomal rRNA genes are the most common and widely-accepted method for the generation of taxonomic profiles from environmental samples, there are alternative methods based on other collections of genes that orthologous transferred between taxa, again using differences in the protein sequences as a metric of taxonomic similarity, of major note are the Clusters of Orthologous Genes (COGs). COGs are constructed via triangle-homology method, the notion that any group of at least three proteins from distant genomes that are more similar to each other than they are to any other proteins are likely to form an orthologous set (**Figure 2a**). These results are then are then annotated and constructed manually by curators taking great care to detect instances of horizontal gene transfer (HGT) event, the ability of microorganisms to pass genes laterally to each other within the environment, and paralogous proteins confusing the taxonomic signal which assumes a stable linear disent of genes within a lineage of taxa. A secondary concern is the single copy number across taxa, which allows for quantitative interpretation of a taxonomic profile generated from a COG. COGs are often used to construct phylogenetic trees from an alignment of orthologous gene sequences using a number of tree-building methods (e.g., Neighbor Joining, Maximum Parsimony, Maximum Likelihood, and, most recently, Bayesian Methodologies).

**RefSeq Functional Taxonomy**

Some functional protein annotations are have enough specificity to a particular taxonomy. However, because of the coding variability that exists within functional protein sequences, this kind of taxonomy analysis is highly variable and prone to error. One metagenomic read is likely to have homology functional sequences from a variety of genomes.  However, because this method uses a large breadth of genes to infer taxonomy, its is possible detect a taxonomy in metagenomic samples outside of the specifically identified marker genes directly to metagenomes. To protect against its variability, the taxonomic signal of many hits to an individual read are collapsed to their lowest common ancestor (LCA) on the NCBI Taxonomy phylogenetic ‘tree-of-life.’ This LCA algorithm is the central method incorporated into the highly popular Metagenome Analyzer (MEGAN) software. A slightly tempered version of the LCA method based on similarity of the top-two BLAST hits is the default ‘MEGAN taxonomy’ method, and is currently one of the most popular ways to extract taxonomic signal from a metagenome (**Figure 2b**).

![../raw/master/taxonomic_analysis/images/figure_X_COGs_MEGAN.png](../raw/master/taxonomic_analysis/images/figure_X_COGs_MEGAN.png)

### Priming MetaPathways output for MEGAN
Within MetaPathways all three methods of taxonomic identification, rRNA genes, COGs, and Megan LCA Taxonomy, are implemented. The identification of rRNA genes from the GreenGenes and Silva databases is performed via a seed-and-extend sequence homology algorithm BLAST with parameters being controlled as modifiable parameters, parsed result files can be found in the results/rRNA/ folder. Search hits can be imported into MEGAN in the following comma-separated format
```
read, identity, score
read_001, Proteobacteria, 100
```
where the `read`, `identity`, and `score` positions represent the original DNA read identifier, the taxonomic annotation, and the search score, respectively.

#### Silva and Greengenes Outputs
The raw BLAST files from the Silva and Greengenes rRNA databases are processed and placed in the output `results/rRNA/` folder taking the form of: `<sample>.<database>.rRNA.stats.txt`

The script [metapathways_rRNA_to_megan.py](../tree/master/taxonomic_analysis/code/metapathways_rRNA_to_megan.py) has been implemented to reformat taxonomic files. Example usage is as follows:
```
metapathways_rRNA_to_megan.py -i [file_glob] -o output_directory --dsv
```
where the `-i`, `-o` specify multiple input files and an output directory, while the `--dsv` flag is used to append the `.dsv` suffix to the output files for use with MEGAN v5.0's new 'Delimiter Separated Value' standard. For example the command below would create MEGAN compatible input of the 16S hits found in Silva for each each Hawaii Ocean Time-series sample located in the pipeline output file HOT_Sanger/:
```bash
metapathways_rRNA_to_megan.py -i HOT_Sanger/*/results/rRNA/*silva* -o . --dsv
```

#### A Note on Unix Command-line file globs 
Often scripts will accept one or many files as input. On the unix command line, this is done via 'glob' pattern matching. The `*` character specifies any set of characters. So in a directory with files: `file1.txt`, `file2.txt`, and `file3.txt`, the following glob would select all three:
```
file*
```
finding all files that start file. You can actually be more specific. Say there was an image file in the directory, e.g., `file4.jpg`. Now the previous command will select the image file as well, but this might now work with our program. Thus the following command finds all files that start with `file` and end with `.txt`:
```
file*.txt
```
The `metapathways_rRNA_to_megan.py` example used: `HOT_Sanger/*/results/rRNA/*ssu*` showing files in different directories can be selected. `HOT_Sanger/*/` asks for all directories within `HOT_Sanger/`. Since MetaPathways' has a standard filename and directory structure, this can be exploited to write powerful scripts to find many samples. The latter part of the glob `results/rRNA/*ssu*` wants to find all files with text `silva` in the `results/rRNA/` directories. The `*ssu*` pattern means that the text `silva` could be found anywhere in the filename, not just at the front or end. Together with the first part this says look at all my MetaPathways output folders, and find all the files in the directory `results/rRNA/` with the text `ssu` in it. Which contain all our 16S rRNA hits from the Silva database.

Since globs can get quite complicated, it can be useful to use the list command `ls` to test them before you apply them to some other command as input. For instance, the following command will tell us which files are going to be used as input to the `metapathways_rRNA_to_megan.py` script:
```bash
ls HOT_Sanger/*/results/rRNA/*silva*
```

If you found this section a little tough because you have limited experience with Unix command line. There are [lots of tutorial videos on youtube.com](http://www.youtube.com/results?search_query=introduction%20to%20unix%20command%20line&sm=3) to get you started. Following that, the book _Think Unix_ by J. Lasser is helpful for additional details.

#### COG Taxonomy

With COG it is best to take the results from the parsed-BLAST or LAST output directly. These are located in the blast_results directory of the output and have the following file pattern
```
<sample_name>/blast_results/<sample>.cog.[blast/last]out.parsed.txt
```
Similar to the previous script, [metapathways_cog_to_megan.py](../tree/master/taxonomic_analysis/code/metapathways_cog_to_megan.py) extracts the taxonomic counts from the parsed results file. As an example, one could explot the above file pattern like so
```
python metapathways_cog_to_megan.py -i <output>/*/blast_results/*cog.lastout.*parsed.txt -o .
```
which can be though off as finding all the files containing `lastout` and ending in `.parsed.txt` and outputing `.megan.csv` files in my current directory (aka `.`). As a practical example, we can use the HOT data again:
```
python metapathways_cog_to_megan.py -i HOT_Sanger/*/blast_results/*cog.lastout.*parsed.txt -o .
```
placing all the `cog.megan.csv` results in the current directory `.`.

#### RefSeq Megan Taxonomy
Finally, we can use MEGAN in the traditional way with the [metapathways_last_to_megan.py](../tree/master/taxonomic_analysis/code/metapathways_last_to_megan.py) script, parse the RefSeq results `<sample>.refseq.[blast/last]out.parsed.txt` found in the `blast_results/` folder.
```
python metapathways_last_to_megan.py -i HOT_Sanger/*/blast_results/*refseq.lastout.*parsed.txt -o .
```

### Loading Results into MEGAN

Once you have generated the megan-compatible `.megan.csv` or `.megan.dsv` files by one of the above scripts you it is a relatively simple process to load these into megan:
```
head 1_upper_euphotic.refseq.blastout.parsed.txt.megan.csv
1_upper_euphotic_7770_0, Synechococcus sp. WH 8109, 1642
1_upper_euphotic_7770_0, Synechococcus sp. CC9605, 1635
1_upper_euphotic_7770_0, Synechococcus sp. WH 7803, 1615
1_upper_euphotic_7770_0, Synechococcus sp. RS9916, 1612
1_upper_euphotic_7770_0, Synechococcus sp. WH 7805, 1611
1_upper_euphotic_4919_0, Prochlorococcus marinus, 1586
1_upper_euphotic_4919_0, Prochlorococcus marinus, 1579
1_upper_euphotic_5758_0, Prochlorococcus marinus, 1570
1_upper_euphotic_4919_0, Prochlorococcus marinus, 1563
1_upper_euphotic_5255_0, alpha proteobacterium SCGC AAA298-K06, 1541
```

* Start MEGAN and select File > Import CSV Format...

![../raw/master/taxonomic_analysis/images/megan_import_1.png](../raw/master/taxonomic_analysis/images/megan_import_1.png)

* At the options window select "Read, Class, Score", ensure that the separator is set to "Comma", and that the Taxonomy classification is checked

![../raw/master/taxonomic_analysis/images/megan_import_2.png](../raw/master/taxonomic_analysis/images/megan_import_2.png)

* MEGAN will now ask you for LCA Parameters:

![../raw/master/taxonomic_analysis/images/megan_import_3.png](../raw/master/taxonomic_analysis/images/megan_import_3.png)

`Min Support` - refers to the minimum number of reads associated with a taxa before LCA is applied

`Min Score` - refers to the minimum BLAST/LAST score required to associate a read with a specific taxa

`Top Percent` - if two reads are found with the same taxonomy are within this percentage of each other LCA will be calculated just using these two reads

Note: When using with 16S data it might be advisable to set minimal Support but higher score due to the specificity of the taxonomy signal (Min Support:1, Min Score:[100-200]) compared to RefSeq annotations.

The read taxonomies will be extracted and placed on the NCBI Taxonomy using the specified LCA parameters. In order to compare **multiple samples** repeat the above process until all the samples you want to compare are loaded; you should have multiple windows cluttering up your screen:

![../raw/master/taxonomic_analysis/images/megan_import_4.png](../raw/master/taxonomic_analysis/images/megan_import_4.png)

* to create a combined tree, navigate to the menu options > compare

![../raw/master/taxonomic_analysis/images/megan_import_5.png](../raw/master/taxonomic_analysis/images/megan_import_5.png)

* select the samples you want to compare. Note that you can arrange, normalize, or merge samples at this point

![../raw/master/taxonomic_analysis/images/megan_import_6.png](../raw/master/taxonomic_analysis/images/megan_import_6.png)

* you should now have a combined tree with multiple samples being visualized at each node, there are a number of options to display which is worth your time exploring

![../raw/master/taxonomic_analysis/images/megan_import_7.png](../raw/master/taxonomic_analysis/images/megan_import_7.png)

There are many analytical features of MEGAN that you can explore (e.g. microbial charts, word maps, etc.) which are all described in the MEGAN4 paper (Huson et al., 2011) as well as the MEGAN software manual.

### Export Taxonomy Results from MEGAN

We will now describe how to extract results from MEGAN. This is particularly useful for declining the taxonomic tree before preforming a downstream analysis in a statistical environment like R.

* First, decline the taxonomy to your desired level using the the Tree > Collapse at Level (e.g., phylum or class) or right-click options to uncollapse a given node (e.g., expand _proteobacteria_ to the _alpha-_, _beta-_, _gamma-_, and _delta-_ subgroups).

* Select the nodes you want to extract reads from using the Select menu. Popular ideas are to select All leaves, to extract all reads from all samples the level of the tree you just declined.

![../raw/master/taxonomic_analysis/images/megan_export_1.png](../raw/master/taxonomic_analysis/images/megan_export_1.png)

* Next, use the File > Export > CSV Format... command

![../raw/master/taxonomic_analysis/images/megan_export_2.png](../raw/master/taxonomic_analysis/images/megan_export_2.png)

* Select the format taxon-name, count(s)

![../raw/master/taxonomic_analysis/images/megan_export_3.png](../raw/master/taxonomic_analysis/images/megan_export_3.png)

* Choose your separator (tab is preferred)

![../raw/master/taxonomic_analysis/images/megan_export_4.png](../raw/master/taxonomic_analysis/images/megan_export_4.png)

* Create an informative file name (perhaps labeled with the suffix `tsv.txt`) and save to convenient location on your hard disk, we will be accessing this file later for downstream analysis

![../raw/master/taxonomic_analysis/images/megan_export_5.png](../raw/master/taxonomic_analysis/images/megan_export_5.png)

* Check out your extracted file and note that it is a matrix of read counts for each sample, declined to the appropreate taxonomy on the vertical axis with values separated by tabs.
```
nielsh$ head HOT_megan_table.txt 
#Datasets	 1_upper_euphotic.refseq.blastout.parsed.txt	 6_upper_euphotic.refseq.blastout.parsed.txt	 2_chlorophyllmax.refseq.blastout.parsed.txt	 3_below_euphotic.refseq.blastout.parsed.txt	 5_uppermesopelagic.refseq.blastout.parsed.txt	 7_omz.refseq.blastout.parsed.txt	 4_deepabyss.refseq.blastout.parsed.txt
Actinobacteria <phylum>	 173	 271	 194	 181	 349	 299	 252
Aquificae <phylum>	 0	 0	 0	 0	 0	 7	 5
Armatimonadetes	 0	 0	 0	 7	 6	 0	 6
Bacteroidetes	 189	 129	 80	 103	 126	 237	 211
Chlorobi	 6	 0	 7	 9	 6	 18	 16
Ignavibacteriae	 0	 0	 0	 0	 9	 12	 10
Lentisphaerae	 6	 0	 0	 0	 0	 13	 9
Verrucomicrobia	 139	 245	 112	 159	 240	 252	 279
Chloroflexi <phylum>	 96	 11	 71	 331	 282	 284	 771
```
This format is called the **long table** format, where variables are placed both vertically and horizontally. We will discuss this in more detail later in the [[Introduction to Downstream Analysis in R]] tutorial.

* There is one small change that has to be made to this file to improve its read-ability in R. Remove the `#Datasets` tag in the corner and replace the text with `taxa` using your favourite text editor

e.g.
```
taxa	 1_upper_euphotic.refseq.blastout.parsed.txt	 6_upper_euphotic.refseq.blastout.parsed.txt	 2_chlorophyllmax.refseq.blastout.parsed.txt	 3_below_euphotic.refseq.blastout.parsed.txt	 5_uppermesopelagic.refseq.blastout.parsed.txt	 7_omz.refseq.blastout.parsed.txt	 4_deepabyss.refseq.blastout.parsed.txt
Actinobacteria <phylum>	 173	 271	 194	 181	 349	 299	 252
Aquificae <phylum>	 0	 0	 0	 0	 0	 7	 5
Armatimonadetes	 0	 0	 0	 7	 6	 0	 6
Bacteroidetes	 189	 129	 80	 103	 126	 237	 211
```
You should now have a file that can be loaded into an R Data Frame.

### Hierarchical Clustering in R

We will now go over the basis of hierarchical clustering your exported MEGAN file in the R Statistical Environment.

* The first thing to do is to set your working directory to the __convenient__ location where you saved your  exported MEGAN file using the `setwd()` function and then read in your file as a dataframe using the `read.table()` function.
```R
setwd("~/Desktop/HOT_R_analysis")
HOT_data <- read.table("HOT_megan_table.txt", header=TRUE, sep="\t")
```
Here the `header=TRUE` tells the `read.table()` function to use the text in the first line as variable names, while the `sep="\t"` helps with the parsing of tab characters.

* Even though your data loaded properly is its good practice to take a quick look the parsing job by using the `head()`, `tail()`, and `dim()` functions to check the first and last few lines, as well as the dimension of the loaded file.

```
head(HOT_data)
                     taxa X1_upper_euphotic X6_upper_euphotic X2_chlorophyllmax X3_below_euphotic X5_uppermesopelagic X7_omz
1 Actinobacteria <phylum>               173               271               194               181                 349    299
2      Aquificae <phylum>                 0                 0                 0                 0                   0      7
3         Armatimonadetes                 0                 0                 0                 7                   6      0
4           Bacteroidetes               189               129                80               103                 126    237
5                Chlorobi                 6                 0                 7                 9                   6     18
6         Ignavibacteriae                 0                 0                 0                 0                   9     12

tail(HOT_data)
                             taxa X1_upper_euphotic X6_upper_euphotic X2_chlorophyllmax X3_below_euphotic X5_uppermesopelagic X7_omz
22                  Synergistetes                 0                13                 6                 0                   0      0
23 Thermodesulfobacteria <phylum>                 0                 0                 0                 0                   0      5
24           Thermotogae <phylum>                 0                 0                 0                 0                   6      5
25                  Crenarchaeota                 0                 5                 6                 7                   6      0
26                  Euryarchaeota                89                97                73                77                  57     68
27                 Thaumarchaeota                29                 0                29               130                 334    363

dim(HOT_data)
[1] 27  8
```
Now that your data is successfully loaded into R, it is much more available for exploratory statistical analysis. However, R has a notorious learning curve.

* Next, we will compute a distance matrix on the vectors of ORF abundances for each sample, however the `dist()` function that calculates our distance matrix expects our vectors to be horizontal so we will first have to transpose the Data Frame using the `t()` function:
```
HOT_data.t <- t(HOT_data) # transpose HOT_data
HOT_data.t.dist <- dist(HOT_data.t) # calculate the euclidian distance between the rows
HOT_data.t.dist
                    X1_upper_euphotic X6_upper_euphotic X2_chlorophyllmax X3_below_euphotic X5_uppermesopelagic    X7_omz
X6_upper_euphotic            765.7101                                                                                    
X2_chlorophyllmax           1142.0981         1818.7837                                                                  
X3_below_euphotic           1111.6870         1763.4653          334.7357                                                
X5_uppermesopelagic          740.6281          673.0988         1523.3811         1379.8196                              
X7_omz                      1116.8384          757.1618         2037.5839         1900.8661            600.6963          
X4_deepabyss                1077.8265          875.1011         1917.5917         1719.1178            616.8630  644.1785
```
The `dist()` function computes the euclidian distance by default. 

* We are now ready to perform a hierarchical clustering on our sample's distances using the `hclust()` function, plotting our result with the `plot()` function:
```
HOT_data.euclid.fit <- hclust(HOT_data.t.dist)
plot(HOT_data.euclid.fit, main="Distance: Euclidian, Clustering:Complete")
```

![../raw/master/taxonomic_analysis/images/euclidian_clustering.png](../raw/master/taxonomic_analysis/images/euclidian_clustering.png)

Note that you can generally add a title to anything using the `main=` option.

* The default clustering method is called complete, but we will not labour upon the choice too much. It is an important and widely researched area within statistical analysis, and there exists a wide variety of distances, similarity metrics, and clustering methods to use for different occasions (See Chapters 3 and 4 of [_Numerical Ecology with R_](http://www.springer.com/statistics/life+sciences,+medicine+%26+health/book/978-1-4419-7975-9) or Chapter 8 of [_Numerical Ecology_](https://www.elsevier.com/books/numerical-ecology/legendre/978-0-444-53868-0), by Borcard et al. (2011) and Legendre et al. (2012), respectively. A long-time favourite of ecologists is known as the [Bray-Curtis similarity](http://en.wikipedia.org/wiki/Bray–Curtis_dissimilarity) and [Ward's_method](http://en.wikipedia.org/wiki/Ward's_method). However, these are not usually loaded into R by default but are contained in the `ecodist` package:

```python
try(library("ecodist"), install.packages("ecodist")) # try load, otherwise install
library("ecodist") # try to load again
HOT_data.t.bcdist <- bcdist(HOT_data.t)
HOT_data.bcdist.ward.fit <- hclust(HOT_data.t.bcdist, method="ward")
plot(HOT_data.bcdist.ward.fit, main="Distance: Bray-Curtis, Clustering:Ward's")
```

![../raw/master/taxonomic_analysis/images/bray_ward_clustering.png](../raw/master/taxonomic_analysis/images/bray_ward_clustering.png)

A good way to visualize and assess these distance matrices is via the `heatmap.2()` function in the `gplots` package:

```python
library("gplots")
library("RColorBrewer") # for colours
euclid_dend <- as.dendrogram(HOT_data.euclid.fit) # get ordering for heatmap
my_colours <- brewer.pal(8,"GnBu") # my colours
heatmap.2(as.matrix(HOT_data.t.dist), margin=c(14,14), Rowv=euclid_dend, Colv=euclid_dend, col=my_colours, trace="none", denscol="black")
```

![../raw/master/taxonomic_analysis/images/euclidian_clustering_heatmap.png](../raw/master/taxonomic_analysis/images/euclidian_clustering_heatmap.png)

Here is our first one of our complicated R calls. The function `heatmap.2()` has a bunch of features, and we are forced to use them because the defaults are not so great. We'll mention our changes here, but a full listing of all the options can be found by typeing `?heatmap.2` in the R terminal:

`as.matrix(HOT_data.t.dist)` - `heatmap.2` only accepts things in 'matrix' format, not Data Frames, so we have to do a quick cast using the `as.matrix()` function

`margin=c(14,14)` - the defaults don't plot well by default so we have to shift them by an amount in x and y directions (this could change depending on your machine's setup)

`Rowv` and `Colv` - by default Euclidian distance and complete clustering will be used, but if you want to override this functionality you can specify the clustering on both the x and y axes using the `as.dendrogram()` function on your fit object, e.g., `euclid_dend <- as.dendrogram(HOT_data.euclid.fit)` above.

`col` - many function in R use the `col` option to specify a colours as a vector of strings containing colour keywords, or to be more specific using hexadecimal keyword to specify the amount of red, green, and blue components. Cynthia Brewer has famously developed an excellent set of defaults called [ColorBrewer](http://colorbrewer2.org/) which we can take advantage of using the `brewer.pal` function from the `RColorBrewer` package.

`denscol` - the default colour is hard to see

`trace` - line statistic that is not immediately useful to the plot

We can also make a similar plot for the Bray-Curtis and Ward clustering. To differentate them I changed the colouring scheme.

```python
bc_dend <- as.dendrogram(HOT_data.bcdist.ward.fit) # get ordering for heatmap
my_bc_colours <- brewer.pal(8,"BuPu") # my colours
heatmap.2(as.matrix(HOT_data.t.bcdist), margin=c(14,14), Rowv=bc_dend, Colv=bc_dend, col=my_bc_colours, trace="none", denscol="black")
```

![../raw/master/taxonomic_analysis/images/bray_ward_clustering_heatmap.png](../raw/master/taxonomic_analysis/images/bray_ward_clustering_heatmap.png)

One other issue with clustering is its stability which can be assessed by a Monte Carlo subsampling technique known as bootstrapping in order to obtain empirical _p_-values. This can be done with the r package `pvclust`. You must also specify a number of bootstraps with the `n` parameter, usually 1000 is adequate, but it may take a few minutes for your computer to complete the clustering.
```python
library(pvclust)
HOT_data.pv_fit <- pvclust(HOT_data, method.hclust="complete", method.dist="euclidian", n=1000) # in this case no transform is need
plot(HOT_data.pv_fit)
```

![../raw/master/taxonomic_analysis/images/bray_ward_clustering_boot.png](../raw/master/taxonomic_analysis/images/bray_ward_clustering_boot.png)

P-values are reported at each node of the tree in two varieties Approximately Unbiased (AU) in Red and Bootstrapped P-values (BP) in green. Generally the AU values are preferred, but there are cases where this is not all ways the case (Suzuki, 2006).
Note that the `pvclust` function has a whole new set of defaults (see `?pvclust` in the R terminal). Unfortunately, there is no Bray-Curtis distance programmed in, but we have written a function `pvclust_bcdist.R` that quickly adds it as the function using `hclust` under the hood.

```python
library("devtools") # used to source functions from the internet
source_url('http://raw.github.com/nielshanson/mp_tutorial/master/taxonomic_analysis/code/pvclust_bcdist.R')
# alternatively, you might want to download the above function and load using source()
# e.g. source('/where/I/downloaded/pvclust_bcdist.R')
HOT_data.bcdist.pv_fit <- pvclust(HOT_data, method.hclust="ward", method.dist="bray–curtis", n=1000)
plot(HOT_data.bcdist.pv_fit)
```

![../raw/master/taxonomic_analysis/images/euclidian_clustering_boot.png](../raw/master/taxonomic_analysis/images/euclidian_clustering_boot.png)

Finally, we will look at a few methods of viewing the our taxonomic profile in relation to our clusterings. As a first attempt will use the previous `heatmap.2` function:
```python
my_colours <- brewer.pal(8,"Blues") # another colour scheme
HOT_data.log <- log(HOT_data+1) # log transform
HOT_heat <- heatmap.2(as.matrix(HOT_data.log), margin=c(14,14), col=my_colours, Colv=bc_dend, trace="none", denscol="black")
```
![../raw/master/taxonomic_analysis/images/HOT_heat_log_bray.png](../raw/master/taxonomic_analysis/images/HOT_heat_log_bray.png)

Note that here we applied a log transform to pull in in the large values found in _Proteobacteria_. Data transforms are another thing to think about in terms of scaling, centring and relativizing count data, the outcome is very case dependant. However, taking simple monotone transforms, like the log and square root,  are generally a good procedure to deal with overly large values. Chris will discuss some other transforms later in his talk on [[Canonical Analysis]].

Finally another visualization R package that is becoming popular is ggplot2 (http://ggplot2.org/, <http://docs.ggplot2.org/>), based on the principles outlined in the Grammar of Graphics (Wilkinson et al., 2006). This package is extremely powerful, but also very complicated to use. We will aspects of it in more detail in [[Introduction to Downstream Analysis in R]] on Wednesday.

```python
library(ggplot2)
library(reshape2) # transform our Data from wide to long format
HOT_data.log$taxa = rownames(HOT_data.log) # add taxa from rownames to Data Frame
HOT_data.log.m <- melt(HOT_data.log)
colnames(HOT_data.log.m)[2] = "sample" # rename variable column to sample

# in order to plot things in properly, the order of each variable has to be explicitly set
name_order <- HOT_data.bcdist.ward.fit$labels[HOT_data.bcdist.ward.fit$order] # get order of samples from clustering
HOT_data.log.m$sample <- factor(HOT_data.log.m$sample, levels=name_order) # set order of samples
HOT_data.log.m$taxa <- factor(HOT_data.log.m$taxa, levels=unique(HOT_data.log.m$taxa)) # set order of taxa

# cut bray-curtis clustering to get groups
bc_ward_groups <- cutree(HOT_data.bcdist.ward.fit, h=0.2) # slice dendrogram for groups (hight=0.2)
HOT_data.log.m$clust_group <- as.vector(bc_ward_groups[as.vector(HOT_data.log.m[,"sample"])])
HOT_data.log.m$clust_group <- as.factor(HOT_data.log.m$clust_group) # set group numbers as factors

# finally create the bubble plot
g <- ggplot(subset(HOT_data.log.m, value >0), aes(x=sample, y=taxa, color=clust_group))
g <- g + geom_point(aes(size=value)) # plot the points and scale them to value
g <- g + theme_bw() # use a white background
g <- g + theme(axis.text.x = element_text(angle = 90, vjust = 0.5, hjust = 1)) # rotate and centre labels
g # plot it, whew!
```
![../raw/master/taxonomic_analysis/images/HOT_bubble_log_bray.png](../raw/master/taxonomic_analysis/images/HOT_bubble_log_bray.png)

It is relatively simple for R to output plots in vector-based `.pdf` and `.svg` plots which can then be prepared in a graphic design program like Adobe Illustrator to be integrated together with other figures. For instance, the bubble plot above could integrated with the bootstrapped Bray-Curtis Wald-clustering dendrogram to create a dense figure of information.

### Readings & References
* [N. R. Pace, A Molecular View of Microbial Diversity and the Biosphere, Science 276, 734–740 (1997).](http://www.ncbi.nlm.nih.gov/pubmed/9115194) [pdf](../raw/master/taxonomic_analysis/papers/Science_1997_Pace.pdf)
* [Ciccarelli et al. Toward Automatic Reconstruction of a Highly Resolved Tree of Life. Science. (2006)](http://www.ncbi.nlm.nih.gov/pubmed/16513982) [pdf](../raw/master/taxonomic_analysis/papers/Science_2006_Ciccarelli.pdf)
* [D. H. Huson, A. F. Auch, J. Qi, S. C. Schuster, MEGAN analysis of metagenomic data, Genome Res 17, 377–386 (2007).](http://www.ncbi.nlm.nih.gov/pubmed/17255551) [pdf](../raw/master/taxonomic_analysis/papers/Genome_Res_2007_Huson.pdf)
* [T. Z. DeSantis et al., Greengenes, a chimera-checked 16S rRNA gene database and workbench compatible with ARB, Appl. Environ. Microbiol. 72, 5069–5072 (2006).](http://www.ncbi.nlm.nih.gov/pubmed/16820507) [pdf](../raw/master/taxonomic_analysis/papers/Appl_Environ_Microbiol_2006_DeSantis.pdf)
* [E. Pruesse et al., SILVA: a comprehensive online resource for quality checked and aligned ribosomal RNA sequence data compatible with ARB, Nucleic Acids Research 35, 7188–7196 (2007).](http://nar.oxfordjournals.org/content/35/21/7188.abstract) [pdf](../raw/master/taxonomic_analysis/papers/Nucleic_Acids_Research_2007_Pruesse.pdf)
* [D. H. Huson, S. Mitra, H.-J. Ruscheweyh, N. Weber, S. C. Schuster, Integrative analysis of environmental sequences using MEGAN4, Genome Res 21, 1552–1560 (2011).](http://www.ncbi.nlm.nih.gov/pubmed/21690186) [pdf](../raw/master/taxonomic_analysis/papers/Genome_Res_2011_Huson.pdf)
* D. H. Huson, User Manual for MEGAN V5.1.4, (2014). [pdf](../raw/master/taxonomic_analysis/papers/megan5_manual.pdf)
* [D. Borcard, F. Gillet, P. Legendre, Numerical Ecology with R (Springer, 2011).](http://www.amazon.ca/Numerical-Ecology-R-Daniel-Borcard/dp/1441979751/ref=sr_1_1?s=books&ie=UTF8&qid=1391895419&sr=1-1&keywords=Numerical+Ecology+in+R)
* [P. Legendre, L. Legendre, Numerical Ecology (Elsevier, 2012).](http://www.amazon.ca/Numerical-Ecology-Pierre-Legendre/dp/0444538682/ref=dp_ob_title_bk)
* [R. Suzuki, H. Shimodaira, Pvclust: an R package for assessing the uncertainty in hierarchical clustering, Bioinformatics 22, 1540–1542 (2006).](http://bioinformatics.oxfordjournals.org/content/22/12/1540.full) [pdf](../raw/master/taxonomic_analysis/papers/Bioinformatics_2006_Suzuki.pdf)
* [B. Efron, E. Halloran, S. Holmes, Bootstrap confidence levels for phylogenetic trees, Proceedings of the National Academy of Sciences 93, 13429–13434 (1996).](http://www.pnas.org/content/93/23/13429.full) [pdf](../raw/master/taxonomic_analysis/papers/Proceedings_of_the_National_Academy_of_Sciences_1996_Efron.pdf)
* [L. Wilkinson, D. Wills, D. Rope, A. Norton, R. Dubbs, The Grammar of Graphics (Springer, 2006).](http://www.amazon.com/Grammar-Graphics-Statistics-Computing/dp/0387245448)
* [J. Lasser, Think UNIX (Que Publishing, 2000).](http://books.google.ca/books?id=_ZF2CJ0XfGoC&pg=P)