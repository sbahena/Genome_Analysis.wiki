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
Before the assemble can be performed it is necessary to perform quality control of the raw data, this analysis is going to determinate if the data is good enough for the following methods as well as indicate which parts to remove so the quality of the raw data can improve. 
For the quality control of the raw data FastQC was used. 
                      
* **FastQC**