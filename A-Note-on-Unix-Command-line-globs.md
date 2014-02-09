### A Note on Unix Command-line file globs 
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