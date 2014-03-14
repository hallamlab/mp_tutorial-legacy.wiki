# Installation
Here the installation process and dependencies are outlined. Below, usage notes and further installation steps universal to all operating systems are described. Note that MetaPathways2 is comprised of two components - a graphical user interface in C++, and separate Python code. In many ways, the MetaPathways2 application is a driver for the underlying Python libraries which compose the pipeline.

# Sample Input/Output
You may find sample input and output files at [here](https://www.dropbox.com/home/Public/MetaPathways2/demo) .

##  Dependencies :
All versions require Python 2.7, a version of the Perl interpreter, and the latest version of Pathway Tools to be installed on the system in order for the pipeline to function as intended.

## Upgrading?
If you have previously ran MetaPathways2 on your system, you must purge your settings to start fresh on the first time the program is executed for an updated installation. You can do so by running MetaPathways from the command line with the additional parameter of "purge". On linux, this looks like `./MetaPathways2 purge`, and on MacOSX, you will have to navigate to `/Applications/MetaPathways2/MetaPathways2.app/Contents/MacOS/` and then similarly, execute `./MetaPathways2 purge`. On Windows, you will have to do so through the command prompt, simply navigate to the folder with MetaPathways2.exe, and execute `MetaPathways2.exe purge`. You do not have to repeat this step after the initial upgrade.

##  For Mac OS/X

### Download : 
1. [Click here for an archive](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/mac/mac.zip).
2. Mount the MetaPathways2.dmg file and drag and drop the MetaPathways2 app to your Applications to install it. 
3. Move the contents of the extracted archive, which contains the Python codebase, to a location of your choice (eg ~/MetaPathways2)
4. Launch the MetaPathways2 application through finder to begin. 

## For Linux-based systems :
### Download : 

**LINUX VERSIONS UPDATED WITH PROPER LIBRARIES**

1. [Click here for an archive.](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/linux/linux_v1.1.tar)
2. Uncompress to a location of choice.
3. If you have run MetaPathways2 before on the system, and are upgrading, you must run execute the bash script with the parameter of purge, like './MetaPathways2.sh purge' to force settings to be cleared and reset.
3. Otherwise, run `./MetaPathways2.sh` to begin. The libraries required for MetaPathways2 will not load if you attempt to launch via the executable 'MetaPathways2' directly. The bash script is required.

## For Windows-based systems :
*NOTE* : There is a bug on the windows version of the executable which does not allow the GUI start runs with the pipeline. However, results can still be visualized using the GUI. Therefore, the pipeline must be run through the command line, and results can be subsequently viewed with the GUI. See section below [Running the Pipeline By Hand](#wiki-running-the-pipeline-by-hand), and '[Visualization of Results](#wiki-visualization-of-results)'.

### Download : 
**UPDATED WINDOWS PACKAGE WITH THE PROPER LIBRARIES.**

1. [Click here.](https://dl.dropboxusercontent.com/u/165423087/MetaPathways2/win/win_v2.rar)
2. Unzip to a folder of your choosing and execute `MetaPathways2.exe` to begin using.

# Reference Databases
There is a folder named 'blastDB' within the top level of the python codebase. It should be set up with the following example structure :

![Imgur](http://i.imgur.com/o31yQ4R.png)

To use a database for ORF Annotation, it must be placed within the `functional` folder. If it is unformatted, MetaPathways2 will automatically format the database and place the formatted database files into the `functional/formatted` folder. (So, if you have already formatted database files, you simply have to place the formatted files into the `functional/formatted` folder, and ensure that the original database file sits within the `functional` folder for MetaPathways2 to pick it up and begin using it immediately without formatting it again).

To use a database for rRNA Annotation, it must be placed within the `taxonomic` folder. If it is unformatted, MetaPathways2 will automatically format the database and place the formatted database files into the `taxonomic/formatted` folder. (So, if you have already formatted database files, you simply have to place the formatted files into the `taxonomic/formatted` folder, and ensure that the original database file sits within the `taxonomic` folder for MetaPathways2 to pick it up and begin using it immediately without formatting it again).

*Note:* This `blastDB` folder does not have to sit with the python code, as long as you've specified a folder for the setup , it will happily work (in case you like to keep your databases in one particular hard drive and the like).

# Running the Pipeline With the GUI

![Initial Startup (with a less messy desktop)](http://i.imgur.com/Wt3NFMz.png?1)

On your first time using the application, you will be prompted to provide the paths to the binaries of Python, Perl, and Pathway Tools. On most unix-based systems, the locations of these executables can be discovered by typing `which python`, and `which perl` into your terminal. The results of these commands can be pasted directly into the relevant fields. 

MetaPathways also needs to know where the Python driver code sits, and will complain if it cannot detect the presence of the file `MetaPathways.py` within the location you've specified.

Hint: You can use the `which` command on the terminal to find the locations of `python` and `perl`:
```
$ which perl
/usr/bin/perl
$ which python
/usr/bin/python
```
![Imgur](http://i.imgur.com/D5i2z6b.png?1)

It also requires that the location of the reference database folder `blastDB` is specified correctly and setup, otherwise there will be no databases listed within the settings tab. See section [reference databases.](#wiki-reference-databases)

Once these have been specified, you may proceed to the next stage, which includes parameter setup. These parameters essentially reflect what is contained within the `template_param.txt` file.

![Imgur](http://i.imgur.com/hgDIO2i.png?1)

Then come input and output folder specifications. Click on `Stages` at the top to proceed.

![Imgur](http://i.imgur.com/Q9eKI61.png)

You can simply place all the samples you wish to process into one folder, and select this folder as input. MetaPathways will automatically determine which samples to run based on the sample type you specify additionally (default fasta). Output will be placed in different folders for each sample in the output folder you've specified.

Then, pipeline stages can be specified with either a `run`, `redo`, or `skip` option. To purge existing data, click the checkbox below. Grids can also be setup through the `Grid Setup` window.

![Imgur](http://i.imgur.com/ArfaGFm.png?1)

When you have determined your parameters and specifications for the pipeline are correct, click on`Run`.

![Imgur](http://i.imgur.com/v7kHCAY.png?1)

Note that there is a drop down menu at the top right - this allows you to switch between samples to inspect their status. The left table below the progress bar denotes which stages of the pipeline have already run, and the right table denotes the steps taken from the log file of that sample. The bottom denotes the pipeline raw output (what is usually given to `stdout`).

Once all pipeline stages have finished to desired to completion, you may proceed to the `Results` page.

# Running the Pipeline By Hand
MetaPathways does not explicitly require the GUI to run the underlying code. You may run the pipeline directly by configuring your template_config.txt and template_param.txt files with desired parameters, and then issue the following commands at the folder where MetaPathways.py sits : 

`python MetaPathways.py -c template_config.txt -p template_param.txt -i /path/to/input/folder -o /path/to/output/folder -v -r overlay/overwrite`

Veterans of MetaPathways may be familiar with this format, as it hasn't changed at all. If this all seems rather abstract, please visit [this document](https://github.com/hallamlab/MetaPathways/wiki/MetaPathways-v1.0-Installation#wiki-5-configuring-the-template_configtxt).

# Visualization of Results
Note : Samples which already have their data pre-computed, either by hand, or by the GUI in a previous run can directly be visualized. You do not need to specify anything except the `file input` and `file output` directories as shown below.

![Imgur](http://i.imgur.com/Q9eKI61.png)

If you have just completed a run, you can also proceed to the `Results` page. Click on `Load Results`, which will prompt the GUI to load the sample names within the drop down menu. From here, you can then select which sample to visualize, which will refresh the data view.

![Imgur](http://i.imgur.com/CqnwOnU.png?1)

Once a sample has been selected, there will be five tables presented - `KEGG`, `COG`, `METACYC`, `SEED`, and `FUNCTIONAL AND TAXONOMIC`. We'll begin by examining the `FUNCTIONAL AND TAXONOMIC` table.

## Functional and Taxonomic Annotation Table

![Imgur](http://i.imgur.com/FC1Zfzc.png?1)

This table displays all the functional and taxonomic annotations that were made for this sample. Note that all columns can be sorted in any particular order. 

This table can be exported to a file format of your choice by clicking `Export` on the bottom right. You can even specify the order of the columns of the exported file by ticking off desired columns in that order. File formats can be chosen as desired.

![Imgur](http://i.imgur.com/jcqgSYF.png)

Clicking the `contig_name` for any given sample will bring up the reads that are associated. Further, clicking "Show ORFs" will actually give a graphical representation of the contig with all its ORFS. Hovering over each strip will give information about that ORF.

![Imgur](http://i.imgur.com/PZ9ctH7.png)
![Imgur](http://i.imgur.com/qDZRYG0.png)

## KEGG, COG, METACYC, and SEED Tables

These tables all display results by their respective `function`, `categories`, and `pathways/reactions`. You can browse the subsections by double clicking any cell on a particular row. 

![Imgur](http://i.imgur.com/WVMsopd.png?1)

And you can navigate through different levels of results, to dive into more specific functions, categories, or pathway/reactions with each database.

![Imgur](http://i.imgur.com/WVMsopd.png?1)

Alternatively, you can simply manipulate the `level` ticker on the bottom to display different data hierarchies without having to open up a new window.

![Imgur](http://i.imgur.com/8YUoKTp.png)

## Comparative Analysis

But we didn't just stop there. The real slick thing about this GUI is the 'comparative' part. Remember everything that was mentioned in [KEGG, COG, METACYC, and SEED Tables]([Imgur](http://i.imgur.com/8YUoKTp.png))?

That can now be done with multiple samples. To begin, tick off `Comparative Mode` on the top left of the `Results` page, and then press the `Select Samples` button.

![Imgur](http://i.imgur.com/Aqm32j4.png)

In this dialog, tick off the samples you want to view. SHAZZAM! 

![Imgur](http://i.imgur.com/lAcA45V.png?1)

You now have a way to visualize KEGG, COG, and METACYC results in both a hierarchal view within one window, or by a level-by-level, window-by-window basis.

![Imgur](http://i.imgur.com/KbKeo6m.png?1)
![Imgur](http://i.imgur.com/7nSaWaK.png?1)

Furthermore, all functionality that exists for one table still exists for multiple tables - you can still export, and search on these tables.

This essentially enables the user to delve as deep as they wish into the information that each reference database can provide - on a sample-by-sample, or level-by-level basis.

These features described concludes a basic description of some of the abilities of this pipeline. Many features, such as a MEGAN-like tree viewer are currently still being ironed out and tested, and may make their way into future releases.

# Known Issues
* If there are spaces in paths, the GUI and Python code may break. For now, please ensure there are no spaces in your paths.
* The Windows version is unable to drive the Python codebase.
* It is not recommended that the users attempt to use MLTreeMap with this version of MetaPathways released. A better revision is currently in development, and pipeline stages that involve it in this version may be broken.

# Support
Please file bug reports under the [issues](https://github.com/nielshanson/mp_tutorial/issues) section of the github page.