More information
----------------

## ♣ Short read-Long read Aligner

LSCplus uses [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) as the short read aligner. Default aligners setting are:  
**bowtie2\_options = --end-to-end -a -f -L 15 --mp 1,1 --np 1 --rdg 0,1 --rfg 0,1 --score-min L,0,-0.12 --no-unal  
**You can change these settings in configuration file. Please refer to their manuals for more details.

## ♣ Homopolymer Compression (HC)

It has been shown that compression leads to little sacrifice in sensitivity in mapping and the compressed sequences retain the ability to allow identification of a genomic location. There has been a difference between LSC and LSCplus on Homopolymer Compression. LSC records the compressed positions and corresponding HC counts. LSCplus records all the ‘HC’ counts corresponding to the compressed sequence. ![](images/hc.png)