In this portion of the tutorial we will focus on the taxonomic output of MetaPathways. We are going to focus on three specific taxonomic outputs of MetaPathways and their use in conjunction with the [Metagenome Analyzer software (MEGAN)](http://ab.inf.uni-tuebingen.de/software/megan/), as well as downstream analyses in the R statistical environment. 

Goals of this section are:

1. Understand the basic background of the taxonomic signal related to the 16S rRNA, Clusters of Orthologous Genes (COGs), and MEGAN taxonomy.
2. Be able to prime taxonomic search results from MetaPathways for analysis in MEGAN via some convenient python scripts
3. Understand the declination of taxonomy in MEGAN and its ability to export samples
4. Basics of downstream hierarchical clustering in the R statistical environment.

## Reading List
* [N. R. Pace, A Molecular View of Microbial Diversity and the Biosphere, Science 276, 734–740 (1997).](http://www.ncbi.nlm.nih.gov/pubmed/9115194) [pdf]
* [Ciccarelli et al. Toward Automatic Reconstruction of a Highly Resolved Tree of Life. Science. (2006)](http://www.ncbi.nlm.nih.gov/pubmed/16513982) [pdf] 
* [D. H. Huson, A. F. Auch, J. Qi, S. C. Schuster, MEGAN analysis of metagenomic data, Genome Res 17, 377–386 (2007).](http://www.ncbi.nlm.nih.gov/pubmed/17255551) [pdf]

## Taxonomic Annotation Methods

**Ribosomal rRNA Genes**

Traditionally, phylogenomic studies in biology have relied on differences in morphology to classify species and taxa into evolutionary categories. Assuming that morphology and other phenotypes are correlated with the underlying inheritance of genetic information, they can be used to infer evolutionary relationships between species, enabling the construction of phylogenetic trees that detail likely evolutionary histories. Microorganisms are much less morphologically diverse than multicellular organisms, often limited to non-descript rod and cone shapes when viewed under the microscope. The development of culturing methods in the early 20th century allowed for further classification of bacteria based on their chemical and environmental growth requirements; however, even when these growth requirements and morphology are combined, the amount of taxonomic and evolutionary trends that can be inferred is limited. So it was initially thought that microorganisms were quite simple and that most of the genetic and functional diversity was constrained to the multicellular organisms within the ‘five kingdoms’ model of life.



