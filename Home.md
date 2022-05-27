# Metagenomic Intra-Species Diversity Analysis 2.0

Metagenomic Intra-Species Diversity Analysis ([MIDAS](https://genome.cshlp.org/content/26/11/1612)) is an integrated pipeline for profiling strain-level genomic variations in shotgun metagenomic data. The standard MIDAS workflow harnesses a reference database of 5,926 species extracted from 30,000 genomes (MIDAS DB v1.2).

MIDAS 2.0 used the same analysis workflow as the original [MIDAS tool](https://github.com/snayfach/MIDAS), and is engineered to work with more comprehensive MIDAS Reference Databases (MIDAS DBs), and to run on  collections of thousands of samples in a fast and scalable manner. This page is focused specifically on the analysis steps, and for information about the MIDAS DB, including the target layout of MIDAS DB, how to build a new database, users should refer to  MIDASDB can refer to [this page](https://github.com/czbiohub/MIDAS2.0/wiki/4.-MIDAS-2.0-Database). 


## MIDAS 2.0 Workflow

MIDAS 2.0 contains two strain-level reads-to-table analysis modules: population SNVs analysis (SNV module) and pan-genome CNVs analysis (CNV module).  Each module includes two sequential steps: single-sample analysis and across-samples analysis. 


![Figure 1: MIDAS 2.0 Analysis Modules](https://github.com/czbiohub/MIDAS2.0/blob/master/docs/images/Fig.Modules.png?raw=true "Title")

## MIDASDB

![Figure 1: MIDAS 2.0 Analysis Modules](https://github.com/czbiohub/MIDAS2.0/blob/master/docs/images/Fig.DB.Layout.png?raw=true "Title")
