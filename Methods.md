# Basic analyses

* ## **Metagenome assembly:**

For the development of this project two subset of DNA and their correspondent RNA where used from Thrash et al. 2017: Metabolic roles of uncultivated bacterioplankton lineages in the Northern Gulf of Mexico “dead zone”


**Metagenomics of GOM dead zone: site D1**  

|             | DNA                 | RNA                 |
|-------------|---------------------|---------------------|
|             | SRR4342129          | SRR4342137          |
| Name        | Site-D1-DNA         | Site-D1-RNA         |
| Instrument  | Illumina HiSeq 2000 | Illumina HiSeq 2000 |
| Run         | 1                   | 1                   |
| # of Sports | 25,076,971          | 1,304,686           |
| #of Bases   | 5.1G                | 263.5M              |
| Size        | 3Gb                 | 178.1Mb             |
| Published   | 09/10/2016          | 09/10/2016          |               



**Metagenomics of GOM dead zone: site D3**	

|             | DNA                 | RNA                 |
|-------------|---------------------|---------------------|
|             | SRR4342133          | SRR4342139          |
| Name        | Site-D1-DNA         | Site-D1-RNA         |
| Instrument  | Illumina HiSeq 2000 | Illumina HiSeq 2000 |
| Run         | 1                   | 1                   |
| # of Sports | 31,220,743          | 1,213,040           |
| #of Bases   | 6.3G                | 245M                |
| Size        | 3.8Gb               | 164.6Mb             |
| Published   | 09/10/2016          | 09/10/2016          |

###  **>Reads quality control**
Before the assembly could be performed a quality control of the raw data is necessary. This analysis determinates if the data is good enough for the following methods as well as indicates which parts could be remove, so the quality of the raw data can be improved. 

For the quality control of the raw data _FastQC_ was used. 
                      
* **FastQC**
     [Script](https://github.com/sbahena/Genome_Analysis/blob/master/code/FastQC.sh)
  
   **DNA_trimmed:**

   >fastqc SRR4342129_1.paired.trimmed.fastq.gz  SRR4342129_2.paired.trimmed.fastq.gz 
    SRR4342133_1.paired.trimmed.fastq.gz  
    SRR4342133_2.paired.trimmed.fastq.gz -o /home/silvi/results/results_fastqc/DNA_fastqc_result

   **RNA_trimmed:**
   >fastqc SRR4342137_out_1P.fastq.gz  SRR4342137_out_2P.fastq.gz  SRR4342139_out_1P.fastq.gz  SRR4342139_out_2P.fastq.gz 
    SRR4342137_out_1U.fastq.gz  SRR4342137_out_2U.fastq.gz  SRR4342139_out_1U.fastq.gz  SRR4342139_out_2U.fastq.gz -o 
    /home/silvi/results/results_fastqc/RNA_fastqc_results/RNA_trimmed

* **Trimming RNA**

  Due the [result] obtained by FastQ for the RNA samples, trimming was done as follows: 

   >trimmomatic PE -threads 4 SRR4342137.1.fastq.gz  SRR4342137.2.fastq.gz -baseout 
    /home/silvi/results/results_trimming_RNA/SRR4342137_out.fastq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:50

   >trimmomatic PE -threads 4 SRR4342139.1.fastq.gz  SRR4342139.2.fastq.gz -baseout 
    /home/silvi/results/results_trimming_RNA/SRR4342139_out.fastq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:50

_Set values, as define in the Trimmomatic Manual:_


**LEADING:** Remove all bases with a basequality lower than 3 beginning from the 5' end.

**TRAILING:** Remove all bases with a basequality lower than 3 beginning from the 3' end.

**SLIDINGWINDOW:** If the average quality of 4 bases side-by-side falls below 15 trimm the read 

**MINLEN:** DIscards reads that have less the 50 bases 

_+The article specifies these values._


###  **>DNA assembly: Megahit** 

Megahit is an assembler especially for large and complex metagenomic reads.

[Script- SRR4342129](https://github.com/sbahena/Genome_Analysis/blob/master/code/Megahit_2119.sh)

[Script- SRR4342133](https://github.com/sbahena/Genome_Analysis/blob/master/code/Megahit_2133.sh)


>megahit -1 ~input_1.paired.trimmed.fastq.gz -2 ~/input_2.paired.trimmed.fastq.gz --kmin-1pass --k-min 65 --k-max 105  
    --k-step 10 -o  ~/output

Set values:

--kmin-1pass to reduce memory usage.

_+The article specifies these values: k-min,k-max and k-step._


###  **>Assembly evaluation: MetaQuast** 

MetaQuast is a variant of Quast which evaluates the quality of new generated assemblies. One characteristic of Quast is that it does not require reference genome. This is useful in metagenomic analysis because most of the genomes are from uncultivated microorganism.

[Script- SRR4342129](https://github.com/sbahena/Genome_Analysis/blob/master/code/Metaquast_2119.sh)

[Script- SRR4342133](https://github.com/sbahena/Genome_Analysis/blob/master/code/Metaquast_2133.sh)

>metaquast.py  ~/input/final.contigs.fa -o ~/output -t 2 -1 ~/raw_data/DNA_trimmed_1 -2 ~/raw_data/DNA_trimmed_2