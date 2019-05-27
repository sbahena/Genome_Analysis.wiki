# Basic analyses

* ## **Metagenome assembly**
###  **>Reads quality control**

**What is the structure of a FASTQ file?**

  
    FASTQ files contain information for all reads passing through a quality filter.  The file contains four lines: 
    
    •	Sequence identifier.
    •	Sequence
    •	Quality score identifier line.
    •	Quality score.
    

Example:

![Fig. 1 FASTQ format](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/FastQC1.jpg)
   
    @SIM:1:FCX:1:15:6329:1045 1:N:0:2
    TCGCACTCAACGCCCTGCATATGACAAGACAGAATC
    +
    <>;##=><9=AAAAAAAAAA9#:<#<;<<<????#=

**How are paired reads identified?**

![FASTQ paired sequence](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/FastQC2.jpg)

**How is the quality of your data?**


**>Basic Statistics: trimmed DNA**

|              Measure              |          Value          |          Value          |
|:---------------------------------:|:-----------------------:|:-----------------------:|
| Filename                          |        SRR4342129       |        SRR4342133       |
| File type                         | Conventional base calls | Conventional base calls |
| Encoding                          |  Sanger / Illumina 1.9  |  Sanger / Illumina 1.9  |
| Total Sequences                   |         24055346        |         29977094        |
| Sequences flagged as poor quality |            0            |            0            |
| Sequence length                   |          50-101         |          50-101         |
| %GC                               |            45           |            46           |

**>Basic Statistics: untrimmed RNA**

|              Measure              |          Value          |          Value          |
|:---------------------------------:|:-----------------------:|:-----------------------:|
| Filename                          |   SRR4342137   |   SRR4342139   |
| File type                         | Conventional base calls | Conventional base calls |
| Encoding                          |  Sanger / Illumina 1.9  |  Sanger / Illumina 1.9  |
| Total Sequences                   |         2609372         |         2426080         |
| Sequences flagged as poor quality |            0            |            0            |
| Sequence length                   |           101           |           101           |
| %GC                               |            44           |            44           |

One of the outputs which gives a good interpretation about the quality of the sample is the "Per base sequence quality". 
As define in the FastQ manual:
>Per Sequence Quality Scores: allows you to see if a subset of your sequences have universally low quality values.

The following graph represent the Sequence Quality Score of the DNA samples:
 
* SRR4342129

![Per base sequence quality 2129](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/Fast_DNA19.jpg)

* SRR4342133

![Per base sequence quality 2133](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/Fast_DNA33.jpg)

The minimum quality value is 20. For these samples all the reads passed the quality control and they can be used for the following steps of the analyses. 

In the case of the untrimmed RNA samples (A1:SRR4342137,B1:SRR4342139), they show various reads that do not pass the quality control and for this reason they were trimmed. The second graphs (A2:SRR4342137,B2:SRR4342139) show the result of FastQC after the trimmer, improving their quality and allowing them to be use for the analyses, in this case the mapping.

![FastQC RNA](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/Fast_RNA.jpg)

As well as the following basic statistic table was obtained were the number of reads was reduced from the original RNA table.

|              Measure              |          Value          |          Value          |
|:---------------------------------:|:-----------------------:|:-----------------------:|
| Filename                          |        SRR4342137       |        SRR4342139       |
| File type                         | Conventional base calls | Conventional base calls |
| Encoding                          |  Sanger / Illumina 1.9  |  Sanger / Illumina 1.9  |
| Total Sequences                   |         1092718         |         1018269         |
| Sequences flagged as poor quality |            0            |            0            |
| Sequence length                   |          50-101         |          50-101         |
| %GC                               |            44           |            44           |

###  **>DNA assembly: Megahit** 
###  **>Assembly evaluation: MetaQuast** 
***

* ## **Binning**
###  **>Binning: MetaBAT** 
###  **>Binning evaluation:CheckM** 
***

* ## **Annotation**
###  **>Annotation:Prokka** 
***

* ## **Phylogenetic placement**
###  **>Phylogenetic Tree: Phylophan** 
###  **>Phylogenetic Tree Visualization: iTOL** 
***
* ## **Mapping**
###  **>Mapping: BWA** 
###  **>Post-mapping analyses: Samtools**

***

* ## **Read counting**
###  **>Read counting: HTSeq** 

***
* ## **Expression analyses**
###  **>Expression analyses: R** 