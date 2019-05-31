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


What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?
>In the case of RNA, it possible contains adaptors at the end of the sequence, and this is congruent with the FastQ graph where the quality of the sample decreases at the end of the sequence. 

How many reads have been discarded after trimming?
>SRR4342137:  1516654
SRR4342139: 1407811
In both cases is the 58% of the original sample. 

How can this affect your future analyses and results?
>It will improve the quality of the following step, especially the mapping because It will decrease the number of reads but will improve the degree of mappable reads.

How is the quality of your data after trimming?
>All the sequences have a value grater that Q>20, which is the Phred quality score, defining the probability that the base is incorrect. It means that Q=20 means that P=0.01, which is the minimum accepted probability. 



###  **>DNA assembly: Megahit** 

**What information can you get from the plots and reports given by the assembler?**

The following table shows the information given by MegaHit about the assemblies. 

| Filename           | SRR4342129 | SRR4342133 |
|--------------------|------------|------------|
| Total length       | 119393312  | 143624124  |
| N50                | 797        | 1136       |
| Mean               | 732        | 879        |
| number of contigs  | 162958     | 163210     |
| Maximum length     | 128464     | 173476     |

**How many contigs do you expect? How many do you obtain?**

>For  the assembly in the article they utilized all the reads  producing 28,080 contigs > 3 kbp totaling 217,715,956 bp.

**What is the difference between a ‘contig’ and a ‘unitig’?**

>Contig: There are segments of DNA overlapped and together they represent a DNA region. They are important because they give the opportunity of studying a complete genome especially if specific genes want to be analyzed.
>Unitigs: They are special kind of contigs and they are fully consistent with all the data: reads, overlaps and mate constraints. 

**What is the difference between a ‘contig’ and a ‘scaffold’?**

>Scaffolds is a single sequence integrated for one or more contigs but it is ordered and oriented with distances assigned to the gaps between the contigs. 

**What are the kmers? What kmer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big kmer?**

>The structure od an assembly is higly based on the k-mer size. Small k-mers produce short contigs with lots of connections and large k-mers result in longer contig with fewer connections.
For this reason, the ideal k-mer size depends on the sequence length in this case 50-101 pb as is shown in table [#FastQC]. As Bandage information page stablish, a good k-mer size for sequence with 100 pb can be k-mer ~ 60 . Megahit can conduct the assembly multiple times with different k-mers. For these assemblies 65, 75, 85,95 and 105 where used.
As show in the following images obtained by Bandage:

A)	Shows k-mer. 65, There is a long list of short reads which is normal for metagenomics but still the graph shows few dead ends.  [Imagen k mer 65](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/graph65.png)

B)	K-mer 105 , Mostly consist on disconnected nodes  but still some dead ends. And these were the default values used in the article. [Imagen k mer 105](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/graph105.png)


###  **>Assembly evaluation: MetaQuast** 

What do measures like N50, N90, etc. mean? 
>N50: It is the amount of all contigs from this length to greater that can cover at least half of the assembly, N90 is the same concept but for the cover of the 90% of the assembly.

The tables show the total amount of contigs of each assembly that did aligned to a reference genome:

![2129 ](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/MetaQ29.png)

![2133 ](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/MetaQ33.png)



When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes. Does that mean your assembly is bad? Why?
>As it can be observed in the graph most of the contigs do not align to any reference genome, this is normal in metagenomics because the assembly contains genomes of uncultivated microorganism. In this case MetaQuast just used 20 reference genomes as the following tables show: 


|                     SRR4342129                    |       |
|:-------------------------------------------------:|-------|
| # contigs                                         | 85355 |
| Synechococcus_sp._WH_7803                         | 21    |
| Formosa_algae                                     | 18    |
| marine_gamma_proteobacterium_HTCC2080             | 15    |
| Rhodobacteraceae_bacterium_HIMB11                 | 11    |
| Flavobacterium_subsaxonicum_WB_4.1-42___DSM_21790 | 5     |
| Sulfitobacter_sp._NAS-14.1                        | 5     |
| Dasania_marina_DSM_21967                          | 4     |
| Vibrio_sinaloensis                                | 4     |
| endosymbiont_of_Ridgeia_piscesae                  | 3     |
| Gimesia_maris                                     | 2     |
| Ilumatobacter_fluminis                            | 2     |
| Ilumatobacter_nonamiensis_YM16-303                | 2     |
| Planctomyces_maris_DSM_8797                       | 2     |
| Syntrophus_aciditrophicus                         | 1     |
| Gamma_proteobacterium_BDW918                      | 1     |
| Not_aligned                                       | 85262 |

|                 SRR4342133                |       |
|:-----------------------------------------:|-------|
| # contigs                                 | 82290 |
| Luminiphilus_syltensis_NOR5-1B            | 18    |
| Ilumatobacter_fluminis                    | 15    |
| Ilumatobacter_coccineus_YM16-304          | 12    |
| Leisingera_caerulea_DSM_24564             | 12    |
| Roseovarius_sp._A-2                       | 11    |
| marine_gamma_proteobacterium_HTCC2080     | 11    |
| Marivita_cryptomonadis                    | 9     |
| Ilumatobacter_nonamiensis_YM16-303        | 7     |
| Nitrospina_sp._SCGC_AAA288-L16            | 7     |
| Aquimarina_sp._22II-S11-z7                | 6     |
| Marixanthomonas_ophiurae                  | 6     |
| Formosa_sp._LMG_28520                     | 5     |
| Spongiibacter_tropicus_DSM_19543          | 4     |
| gamma_proteobacterium_SCGC_AB-629-P17     | 4     |
| Photobacterium_frigidiphilum              | 3     |
| Geobacter_pickeringii                     | 2     |
| Polaribacter_sp._MED152                   | 2     |
| Desulfuromonas_acetoxidans_DSM_684        | 1     |
| Porticoccus_hydrocarbonoclasticus_MCTG13d | 1     |
| Shewanella_amazonensis_SB2B               | 1     |
| bacterium_DY22613                         | 1     |
| not_aligned                               | 82171 |

All reference genomes that MetaQuast choose are marine bateria which is congruent with the type of sample.


***

* ## **Binning**
###  **>Binning: MetaBAT** 
The following tables summarize the results from MetaBAT.
For the sample SRR4342129, 11 Bins were found and for SRR4342133, 21 bins were found.
Each bin is a possible genome for an specific microorganism. 


| Bin         | Genome Size | # Contigs |
|-------------|-------------|-----------|
| Bin_2133_1  | 3237833     | 603       |
| Bin_2133_2  | 1322133     | 54        |
| Bin_2133_3  | 820804      | 216       |
| Bin_2133_4  | 4787494     | 1022      |
| Bin_2133_5  | 2565201     | 342       |
| Bin_2133_6  | 1200416     | 186       |
| Bin_2133_7  | 1012766     | 282       |
| Bin_2133_8  | 3763267     | 554       |
| Bin_2133_9  | 1153536     | 221       |
| Bin_2133_10 | 1708450     | 248       |
| Bin_2133_11 | 2102073     | 314       |
| Bin_2133_12 | 224679      | 69        |
| Bin_2133_13 | 2281412     | 546       |
| Bin_2133_14 | 222160      | 67        |
| Bin_2133_15 | 1984405     | 335       |
| Bin_2133_16 | 1690097     | 55        |
| Bin_2133_17 | 839650      | 206       |
| Bin_2133_18 | 2486698     | 57        |
| Bin_2133_19 | 3582413     | 317       |
| Bin_2133_20 | 4212174     | 897       |
| Bin_2133_21 | 950496      | 238       |
| Total       |             | 6829      |

|     Bin     | Genome Size | # Contigs |
|:-----------:|-------------|-----------|
| Bin_2129_1  | 255326      | 76        |
| Bin_2129_2  | 623602      | 170       |
| Bin_2129_3  | 920844      | 195       |
| Bin_2129_4  | 263808      | 80        |
| Bin_2129_5  | 833704      | 204       |
| Bin_2129_6  | 1281674     | 241       |
| Bin_2129_7  | 993108      | 220       |
| Bin_2129_8  | 1490072     | 57        |
| Bin_2129_9  | 2077637     | 367       |
| Bin_2129_10 | 2285004     | 496       |
| Bin_2129_11 | 2144246     | 364       |
| Bin_2129_12 | 5375988     | 1224      |
| Total       |             | 3694      |

If the total number of contigs from the bins it's compared to the number of contigs in the assembly the number reduces significatly and this is because in Metagenomics the assemblies tend to have a great number of short contigs.

###  **>Binning evaluation:CheckM** 

Results of CheckM can be found in:
[CheckM 2133](https://github.com/sbahena/Genome_Analysis/blob/master/code/CheckM_2133.out)
[CheckM 2129](https://github.com/sbahena/Genome_Analysis/blob/master/code/CheckM_2129.out)

From this results, contamination and completness were evaluated. In the article a completeness < 80% was required as well as a contamination >10% to keep the analysis of the bins. 

In case of  SRR4342129, just one bin completes these parameters, and it Bin_2.

![2129](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/CheckM29.png)

In case of  SRR4342133, five bins complete these parameters. Bin 19, has the best score.
![2129](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/CheckM33.png)

***

* ## **Annotation**
###  **>Annotation:Prokka** 


The tables show the results of the selected bins for both assemblies. Prokka,  predict genes by functional and structural annotation. And then these outputs can be used to determinate more specific taxonomic classification and metabolic processes.



| Prokka Output  2133 |         |         |         |         |         |
|---------------------|---------|---------|---------|---------|---------|
| Bin                 | 5       | 10      | 16      | 18      | 19      |
| Contigs             | 342     | 248     | 55      | 57      | 317     |
| Bases               | 2565201 | 1708450 | 1690097 | 2486698 | 3582413 |
| Repeat Region       | 1       | 0       | 0       | 1       | 0       |
| rRNA                | 0       | 1       | 2       | 1       | 2       |
| Gene                | 2389    | 1613    | 1558    | 2466    | 2837    |
| CDS                 | 2357    | 1578    | 1516    | 2426    | 2787    |
| tRNA                | 31      | 1       | 39      | 1       | 47      |

| Prokka Output 2129 |         |
|--------------------|:-------:|
| Bin                |    2    |
| Contigs            |    57   |
| Bases              | 1490072 |
| Repeat Region      |    1    |
| rRNA               |    1    |
| Gene               |   1300  |
| CDS                |   1256  |
| tRNA               |    43   |



***

* ## **Phylogenetic placement**
###  **>Phylogenetic Tree: Phylophan** 
Phylophan placed the selected bins in the tree of life so close related microorganism could be identify. 
![tree](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/Phylophan.png)

The results are congruent with the possible taxonomic identification that CheckM gives. 

![checkM29](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/Phylo29.png)
![checkM29](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/Phylo33.png)
***

* ## **Mapping**
###  **>Mapping: BWA** 
|     Bin    | Genes | Hypotetical Proteins | Recognize Proteins |
|:----------:|:-----:|:--------------------:|:------------------:|
| SRR4342133 |       |                      |                    |
|      5     |  2357 |         1267         |         702        |
|     16     |  1558 |          895         |         413        |
|     18     |  2466 |         1878         |         448        |
|     19     |  2787 |         2524         |         170        |
| SRR4342129 |       |                      |                    |
|      2     |  1300 |          872         |         208        |

Both RNA samples were aligned to the reference bin genome and the results are shown in the table above. For example for bin 19 , it had a total #Genes of 2787 from which RNA just aligned to 1090 genes. This indicates the genes that are active as well of it's expresion level.


***

* ## **Read counting and Expression analyses**
###  **>Read counting: HTSeq** 

For the obtained output from Htseq, the EC identification of the recognize protein was obtained and KEGG was used to get possible pathways.

Protein Mapping for bin 2, of SRR4342129:

![](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/Pathway29.png)

Protein Mapping for bin 19, of SRR4342133:

![](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/Pathway33.png)

After this, a more specific metabolic process was mapped.
Nitrogen metabolism

Bin 2:

![](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/meta29.png)

Bin 19:

![](https://github.com/sbahena/Genome_Analysis/blob/master/Results/Imagenes/meta33.png)

For Bin 19, more proteins are expressed, and this could be related to the location the sample was taken. In an area were oxygen is limited, other metabolic pathways must be used for the microorganisms.

To determinate this more in-depth analysis needs to be done because proteins can be used to better locate the phylogenetic placement of the uncultured microorganisms and define their metabolic activity.


***
