## ♣ System Requirements

*   Operating system: Linux or Mac OS !
*   Python 2.6 or 2.7 is required and should be installed in system !
*   64GB RAM or higher is recommended !
*   20 times the amount of input data hard drive space for temporarily output, and at last, these space can be recycled by deleting the temp folder.

## ♣ Example Data
     Download the [Example Data](files/data_example.tar.gz).

## ♣ Prepare Datasets
**♦ File Format**
*   Long reads should be in FASTA format.
*   Single-end short reads are supported (Blank line is not allowed).
*   fasta/fa format are supported for Short Reads.
*   Length of short reads should be greater or equal to 50bp !
*   **'Q' is used as a key word in LSCplus**, There should be no any 'q' or 'Q' in reads files, including sequence tags.

**♦ File Path**

     For a convient using and less configurations, we have set some limitions on LSCplus.
*   LSCplus package contain an executable file: **LSCplus** and Four necessary folders: **bowtie2, data, script**.
*   The names of four necessary folders should not be changed.
*   [Configuration file](files/run.cfg) should be kept in the data folder, named run.cfg.  
    The position and name of Configuration file should not be changed.
*   Reads files are recommended to using the default settings：data/LR.fa and data/SR.fa, but you can change these settings in Configuration file.

## ♣ Configuration file

     This is the most important file. It is a text file that contains the path to your sequencer reads and the configuration settings. It is simple to edit and you will need to edit it once for each data-set.

**♦ Example [run.cfg](files/run.cfg) file**
```
###################################################
#
# This cofiguration file contains all settings for a run
# of LSCplus.
#
# lines begining with '#' are comments
#
###################################################
##
## Required Settings

##
# Long reads file
# (single value)
LR\_pathfilename = data/LR.fa

##
# Short reads file
# (single value)
SR\_pathfilename = data/SR.fa

## 
# Short-reads Coverage  Frequency(SCF)
SCF = 60

##
# Number of threading for short reads alignment to long reads
# (single value)
Nthread = 20

##
# Min. number of non'N' after compressing 
# (single value)
MinNumberofNonN = 39

##
# Max 'N' are allowed after compressing
# (single value)
MaxN = 1

##
# Maximum error rate percentage to accept a compressed LR-SR alignment 
# (single value)
max\_error\_rate = 12

##
# Aligner command options   
# Note: Do not specify number of threads in the command options, it is set through Nthread
bowtie2\_options = --end-to-end -a -f -L 15 --mp 1,1 --np 1 --rdg 0,1 --rfg 0,1 --score-min L,0,-0.12 --no-unal

```