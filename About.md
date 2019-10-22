## ♣ Short read-Long read Aligner

LSCplus uses [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) as the short read aligner. Default aligners setting are:  
~~~bash
**bowtie2\_options = --end-to-end -a -f -L 15 --mp 1,1 --np 1 --rdg 0,1 --rfg 0,1 --score-min L,0,-0.12 --no-unal**
~~~
You can change these settings in configuration file. Please refer to their manuals for more details.

## ♣ Homopolymer Compression (HC)

It has been shown that compression leads to little sacrifice in sensitivity in mapping and the compressed sequences retain the ability to allow identification of a genomic location. There has been a difference between LSC and LSCplus on Homopolymer Compression. LSC records the compressed positions and corresponding HC counts. LSCplus records all the ‘HC’ counts corresponding to the compressed sequence. ![](https://github.com/huruifeng/LSCplus/blob/master/files/hc.png)

## ♣ Error Correction

In this step, the decompression is performed while selecting the base. Error correction is the last step but the core step. We have adopted a different algorithm from LSC. We parsed the sam files, retrieved the useful information and generated the LR-SR mapping file. (Figure below). For uncovered regions of a raw long read (rLR), the rLR sequence will be kept in an error-corrected long read (ecLR). For rLR regions covered by SRs, we assume that the SRs are correct. In a specific position, one of the covered bases with the corresponding idx information will be selected, and we calculate the frequency of this base in the entire candidate base list. The frequency of the selected base can be set in the configuration file as the Short-Reads Coverage Frequency (SCF) value (the default is 60, which means that the frequency of the selected base should be more than 60 percent). If no base is selected, the base with the highest frequency will be selected, and then the selected base will be used as the correct base and appended to the end of the ecLR (Pseudo code). For example, position A is covered by two compressed SR sequences, and one of the two bases is selected as the corrected base with the corresponding HC count. Position B is covered by three compressed SR sequences, so the correct base with its HC count will be the base in one of these sequences, if they are different from each other, or the most frequent base. Position C is covered by only one compressed SR sequence, so it is the correct sequence. Thus, if a position is only covered by two or three SRs and they differ from each other, it is impossible to tell which one is real. By increasing the coverage depth, there will be more true positives, and the true positive rate will be increased. In most cases, the base callings in a specific position are the same. Position B of the SRs may all be the base T. Thus, we do not use the parameter Short-Reads Coverage depth (SCD) introduced in LSC or set SCD to 0, which means that all mapped SRs are used to correct the rLR. If the mapped SRs exceed the end of the rLR, we use the SRs to extend the LR.  
![](https://github.com/huruifeng/LSCplus/blob/master/files/ec.png)  
_Figure. Outline of error correction. Here, rLR is the raw long read for correction, and ecLR corresponds to rLR. There may be many short reads mapped to the rLR. L’ is the length of a region covered by SRs, and L is the length of a corrected region of an ecLR corresponding to SRs mapped to the rLR. Due to the indels in rLRs, L may not be equal to L’. Positions A, B, and C are three example positions covered by 2 SRs, 3 SRs, and 1 SR, respectively. The subsequence between the left-most SR-covered point (left) and the right-most SR-covered point (right) of the ecLR is defined as lrLR, which will be stored in the file corrected\_LR.fa, and the full length ecLR will be written in the file corrected\_LR\_full.fa._

### Pseudo code   
~~~
    N = [‘A’, ‘A’, ‘A’, ‘A’, ‘A’, ‘A’, ‘A’, ‘A’, ‘A’, ‘T’, ‘T’];
    // N is the candidate list of bases for a position
    i = 0;
    // selected from the first one
    while ( i < Length_of_N ){
        // choose the first candidate
        N_base = N[i];
        //Get the number of the N_base
        N_count = count( N, N_base);
        //Calculate the Frequency of the N_base in N
        Frequency = N_count / total number of all candidates contained in N list;
        //if the Frequency is greater than SCF, then the N_base will be selected and break the loop
    If ( Frequency*100 >= SCF ){
        selected_base _i= i;
        break;
    }
    //We note the most frequently appearing base in N; in the case in which no base reaches the SCF value, the most frequent base will be used.
    If ( N_count > max_count ){
        max_count = N_count;
        selected_base_i = I;
    }
    i = i+1; //next candidate
    }
    selected_base = N[selected_base_i];
    ecLR.append(selected_base*HC_count)
~~~

## ♣ Statistics

Table 1. The quality of lrLRs and comparison between LSCplus and LSC (Threads=20; LSCplus:SCF=60, LSC:SCD=20). 

![](https://github.com/huruifeng/LSCplus/blob/master/files/t1.png)  
Table 2. lrLR quality and time consumption of Error Correction（EC） step under different SCF Values (Threads=20; LSC:SCD=20).

![](https://github.com/huruifeng/LSCplus/blob/master/files/t2.png)

## ♣ Contact

We welcome any comments, suggestions, questions or bug reports.

*   Ruifeng Hu: [huruifeng.cn@hotmail.com](mailto:huruifeng.cn@hotmail.com)
