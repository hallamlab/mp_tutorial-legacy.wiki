This section will focus on the use of the features of Pathway Tools to analyize predicted MetaCyc pathways metagenomic samples. As Pathway Tools was designed with model organisms in mind, not all of its features are applicable for metagenomes; however, the integrated structure of genomic data with pathways is extremely useful when trying to establish a metabolic overview of your samples.

### Tutorial Goals

1. Give a brief overview of the Pathway Tools and the Pathologic Algorithm
2. Load processed Environmental Pathway Genome Databases (ePGDBs) into Pathway Tools
3. Explore predicted Pathways in Pathway Tools in the Cellular Overview, Pathway, and Reaction pages.
4. Highlight predicted pathways on the cellular overview and compare samples
5. Extract pathways and associated ORFs into long and wide table formats
6. Understand how the 'Omics Tools' feature to overlay quantitative metadata about pathways, e.g., ORF abundance.

### Prerequisites

* Install Pathway Tools <http://biocyc.org/download-bundle.shtml>
* Perl v5.0 <http://www.perl.org/>

### Downloads

* Presentation Slides: [MetaPathways_Tutorial_Pathway_Analysis.pdf](../raw/master/pathway_analysis/files/MetaPathways_Tutorial_Pathway_Analysis.pdf), [MetaPathways_Tutorial_Pathway_Analysis.pptx](../raw/master/pathway_analysis/files/MetaPathways_Tutorial_Pathway_Analysis.pptx)
* HOT Fosmid-end ePGDBs: [HOT_Sanger_ePGDBs.zip](https://dl.dropboxusercontent.com/u/551265/HOT_Sanger_ePGDBs.zip)  **(Large File ~ 80MB)**
* Perl Pathway Extractor Script: [extract_pathway_table_from_pgdb.pl](../raw/master/pathway_analysis/code/extract_pathway_table_from_pgdb.pl) and [extract_pathways_demo.sh](../raw/master/pathway_analysis/code/extract_pathways_demo.sh)
* ORF Files: [1_upper_euphotic_rxn.wide.txt](../raw/master/pathway_analysis/files/1_upper_euphotic_rxn.wide.txt), [HOT_Sanger_rxn_log.wide.txt](../raw/master/pathway_analysis/files/HOT_Sanger_rxn_log.wide.txt)

### Extract pathways and associated ORFs into long and wide table formats

Once the HOT ePGDBs are extracted from [HOT_Sanger_ePGDBs.zip](../raw/master/pathway_analysis/files/HOT_Sanger_ePGDBs.zip) and placed in the `ptools-local/pgdbs/user/` directory (and the `<sample>cyc/1.0/input/organism.dat` file edited), pathways can be extracted via the [extract_pathway_table_from_pgdb.pl](../tree/master/pathway_analysis/code/extract_pathway_table_from_pgdb.pl)

```python
# Niels Hanson
# MetaPathways Tutorial: Pathway Analysis

# 1. Move processed ePGDBs to the ptools-local/pgdbs/user/ directory
# - in each, make sure /1.0/input/organism.dat file is updated
# to avoid the unclassified sequences problem

# 2. In another terminal start Pathway Tools in -api mode
~/pathway-tools/pathway-tools -api

# 3. List Available ePGDBs in Pathway Tools
perl extract_pathway_table_from_pgdb.pl -l

# 4. Extract pathways from pathway tools 
perl extract_pathway_table_from_pgdb.pl -f 1_upper_euphotic -out 1_upper_euphotic.lookup.txt -t lookup
# look at the file
head 1_upper_euphotic.lookup.txt

# - extract but excude coverage within a certain coverage -c  and support -s 7
# e.g half the reaction covered -c 0.5 and at least 7 ORFs in pathway overall -s 7
perl extract_pathway_table_from_pgdb.pl -f 1_upper_euphotic -out 1_upper_euphotic.lookup.c05.s7.txt -t lookup -c 0.5 -s 7
head 1_upper_euphotic.lookup.c05.s7.txt

# - long table format displays pathways and reactions for each each ORF
perl extract_pathway_table_from_pgdb.pl -f 1_upper_euphotic -out 1_upper_euphotic.long.txt -t long 
head 1_upper_euphotic.long.txt

# - long table can also link to the functional_and_taxonomic_table.txt with the --ft_table option
perl extract_pathway_table_from_pgdb.pl -files 1_upper_euphotic -out -out long_functional_and_pathway_table.txt -t long -ft_table [mp_out]/1_upper_euphotic/results/annotation_table/functional_and_taxonomic_table.txt

# - wide table format of pathways from multiple samples
perl extract_pathway_table_from_pgdb.pl -f 1_upper_euphotic 6_upper_euphotic 2_chlorophyllmax 3_below_euphotic 5_uppermesopelagic 7_omz 4_deepabyss -out HOT_Sanger_pwy.wide.txt -t wide 
head HOT_Sanger_pwy.wide.txt

# - wide table format of rxns 1_upper_euphotic
perl extract_pathway_table_from_pgdb.pl -f 1_upper_euphotic -out 1_upper_euphotic_rxn.wide.txt -t wide -rxn
head 1_upper_euphotic_rxn.wide.txt

# - wide table format of rxns from multiple samples
perl extract_pathway_table_from_pgdb.pl -f 1_upper_euphotic 6_upper_euphotic 2_chlorophyllmax 3_below_euphotic 5_uppermesopelagic 7_omz 4_deepabyss -out HOT_Sanger_rxn.wide.txt -t wide -rxn
head HOT_Sanger_rxn.wide.txt
```

### Readings & References

* [P. D. Karp, S. Paley, P. Romero, The pathway tools software, Bioinformatics 18, S225–S232 (2002).](http://www.ncbi.nlm.nih.gov/pubmed/12169551)
* [P. D. Karp, M. Latendresse, R. Caspi, The pathway tools pathway prediction algorithm, Stand Genomic Sci 5, 424–429 (2011).](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3368424/)
* [Biocyc Webinars](http://biocyc.org/webinar.shtml)
* P. D. Karp, The Pathway Tools Version 17.5: User Guide, (2014). [pdf]()
