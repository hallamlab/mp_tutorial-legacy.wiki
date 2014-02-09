# Installation
Here the installation process and dependencies are outlined. Below, usage notes and further installation steps universal to all operating systems are described. Note that MetaPathways2 is comprised of two components - a graphical user interface in C++, and separate Python code. In many ways, the MetaPathways2 application is a driver for the underlying Python libraries which compose the pipeline.

## Dependencies :
All versions require a Python interpreter of version 2.7, a Perl interpreter, and Pathway Tools to be installed on the system in order for the pipeline to function as intended.

## For Mac OS/X

### Download : 
Click here for an archive. 
1. Mount the dmg file and drag and drop the MetaPathways2.app to your applications to install it. 
2. Unzip MetaPathways2.zip, which contains Python drivers, to a location of your choice (eg ~/MetaPathways2)
Launch the MetaPathways2 application through finder to begin. 

## For Linux-based systems :
Click here for an archive. Uncompress to a location of choice, and simply ./MetaPathways2 to begin.

## For Windows-based systems :

### Download : 
Click here for an archive. Unzip to a folder of your choosing and execute MetaPathways2.exe to begin using.

# Setup
On your first time using the application, you will be prompted to provide the paths to the binaries of Python, Perl, and Pathway Tools. On most unix-based systems, the locations of these executables can be discovered by typing 'which python', and 'which perl' into your terminal. The results of these commands can be pasted directly into the relevant fields. 

MetaPathways also needs to know where the Python driver code sits, and will complain if it cannot detect the presence of the file 'MetaPathways.py' within the location you've specified. It also requires that the reference database folder is specified, a topic deserving of its own section.

# Reference Databases
There is a folder named 'blastDB' within the top level of the python codebase. It has the following structure :

`\MetaPathways2 `
  `\blastDB`
     `\taxonomic`
        `- LSURef_111_tax_silva`
        `- formatted`
           `- LSURef_111_tax_silva.nhr`
           `- LSURef_111_tax_silva.nin`
           `- LSURef_111_tax_silva.nsq`
     `\functional`
        `- CAZy_2013-07-13`
        `- formatted`
           `- CAZy_2013-07-13.phr`
           `- CAZy_2013-07-13.pin`
           `- CAZy_2013-07-13.prj`
           `- CAZy_2013-07-13.psq`
           `... etc`
     `\functional_categories`

**Note:** This 'blastDB' folder does not have to sit with the python code, as long as you've setup MetaPathways2 to point to something with this folder structure, it will happily work.