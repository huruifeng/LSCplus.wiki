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
*   Single-end and paired-end short reads are supported (Blank line is not allowed).
*   fastq, fa and fasta format are supported for Short Reads.
*   Length of short reads should be greater or equal to 50bp !
*   'Q' is used as a key word in LSCplus, There should be no any 'q' or 'Q' in reads files, including sequence tags.

**♦ File Path**

     For a convient using and less configurations, we have set some limitions on LSCplus.

*   LSCplus package contain an executable file: **LSCplus** and Four necessary folders: **bowtie2, data, script**.
*   The names of four necessary folders should not be changed.
*   [Configuration file](files/run.cfg) should be kept in the data folder, named run.cfg.  
    The position and name of Configuration file should not be changed.
*   Reads files are recommended to using the default settings：data/LR.fa and data/SR.fa, but you can change these settings in Configuration file.