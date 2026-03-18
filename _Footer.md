# Group 3 Harmonize GWAS Summary Statistics for S-Predixcan

## Overview

### 
Genome-wide association studies (GWAS) are widely used to identify genetic variants associated with complex traits and diseases by testing many single nucleotide polymorphisms (SNPs) across the genome for a statistical association with a phenotype. These studies can produce large sets of GWAS summary statistics that describe the estimated effect of each SNP on a trait. However, many SNPs can occur in non-coding regions, making it difficult to interpret how they influence biological mechanisms. PrediXcan offers a solution to this problem, as it integrates GWAS results with transcriptome datasets to predict genetically regulated gene expression and test whether this predicted gene expression is associated with a certain disease or trait. This transcriptome-wide association helps bridge the gap between genetic variation and gene function, which can help improve the interpretation of GWAS findings. 

GWAS datasets have specific standardized core information they must all contain. The mandatory information includes chromosome, base-pair position, p-value, risk allele, other allele, risk allele frequency, odds ratio, and standard error. There are also other additional fields that are often encouraged to include such as sample size, variant ID, and case vs. control size. According to Kontou  et al , various studies however may omit some fields, label columns differently, and even encode alleles differently. Small inconsistencies in how variants are reported can lead to completely incorrect biological conclusions, so it is very important to harmonize GWAS data to make sure genetic variants from different datasets are consistent and comparable before analysis. Inconsistency issues in how the data is formatted especially comes up in older GWAS studies that often do not follow modern standards, which can create problems like missing allele frequencies, inconsistent SNP naming, and incomplete metadata.

This pipeline provides steps and guidance for users, including information on harmonizing GWAS summary statistics from various sources for use in S-PrediXcan. GWAS summary statistics vary across tools, including orientation, genome build, and column names, which makes them difficult to link with S-PrediXcan. This pipeline allows users to use any cleaning and reformatting source for easy access. Furthermore, individuals will be provided information on how to download and use the application.


**References**

 Kontou, Panagiota I, and Pantelis G Bagos. “The goldmine of GWAS summary statistics: a systematic review of methods and tools.” BioData mining vol. 17,1 31. 5 Sep. 2024, doi:10.1186/s13040-024-00385-x


## Context
### 
Currently, Dr. Wheeler's lab uses a clunky script to harmonize data in a way that takes up time and storage, and is not the most effective. They have also not tried out many of the harmonization tools that exist, which may be more efficient than their current methods.


## Goals
### 
* Identify GWAS harmonization too that is easy to install and use
* Evaluate and compare tools objectively to determine the tool most compatible with S-PrediXcan
* Assess each tools ability to handle diverse GWAS summary statistic formats
* Develop a pipeline that allows users to input GWAS summary statistics from multiple databases and automatically produce harmonized (outputs for PrediXcan



## Proposed Solution
### Dataset
<img width="227" height="250" alt="image" src="https://github.com/user-attachments/assets/abec776d-285d-41a1-8f3c-d9e39c199789" />

The dataset contains GWAS summary statistics used to identify genetic variants associated with a specific trait. The input features describes location, allele information, and statistical significance. The output provides the best harmonization results used for S-PrediXcan.

chromosome - which chromosome the SNP is located
base-pair position - exact location of the SNP within the chromosome
p-value - statistical significance of SNP and the trait. Lower p-value means stronger evidence
risk allele - allele associated with increase or decrease with trait
other allele - allele at the SNP used as a reference
risk allele frequency - number of individuals within the population carrying the allele
odds ratio - strength o the SNPs effect on trait
standard error - uncertainty of the effect

### Workflow

1. Obtain GWAS summary statistics from the class server to use as an initial test dataset.
2. Process the summary statistics using four different harmonization tools:
> * MungeSumstats
> * GWASlab
> * GWASInspector
3. Run the harmonized output produced by each tool through S-PrediXcan to determine whether the harmonized summary statistics function correctly.
4. Compare the performance of each harmonization tool using objective criteria such as:
> * Ease of installation
> * Runtime efficiency
> * Storage requirements
> * Successful execution with PrediXcan
5. Based on these comparisons, select the harmonization tool that performs the best overall.
6. Obtain GWAS summary statistics in a variety of formats from external databases (e.g., GWAS Catalog, Pan-UK Biobank, and published datasets).
7. Run these external summary statistics through the selected harmonization tool to evaluate how well the tool handles diverse inputs formats.
8. If certain datasets are not fully compatible with the tool, develop additional preprocessing scripts to standardize the input data in order to improve compatibility.
9. Build a final automated pipeline using Snakemake that:
10. Takes GWAS summary statistics as input
11. Harmonizes data using selected tool
12. Outputs files formatted for use with PrediXcan


<img width="732" height="415" alt="image" src="https://github.com/user-attachments/assets/177a5787-54f5-4eab-875a-e9c205b8a14e" />


# Milestones



***


| Week | Date | Notable Deadlines |Nikko | Christina | Mohammad|
| --- | --- | --- | --- | --- | --- |
| 1 | Friday Mar. 13 | | Write 3rd paragraph for overview in design doc | Write 2nd paragraph for overview in design doc | Write 1st paragraph for overview in design doc|
| 2 | Wednesday 3/18 | Design Doc due @ 2:30 pm Initial Presentation | Finish Presentation Work on dataset portion of design doc | Finish Presentation/ putting design doc onto Repo Make flowchart | Finish Presentation Work on workflow portion of design doc |
|2 | Friday 3/20 | | Run/Research on GWASlab | Run/Research on MungeSumStats | Run/ Research on GWASInspector |
| 3 | Wed 3/25 | | Run PrediXcan for GWASlab | Run PrediXcan for MungeSumStats | Run PrediXcan for GWASInspector|
| 3 | Fri 3/27 | Repo Check #1 due @ 4pm | Compare results and work on presentation | Compare results and work on presentation | Compare results and work on presentation|
| 4 | Wed 4/1 | 5-min Progress Presentation | Presentation | Presentation | Presentation |
| 4 |Fri 4/3 | | Easter Break | Easter Break | Easter Break |
|5 | Wed 4/8 | | Find Summary Stats from GWAS | Find Summary Stats from Pan-UK | Find Summary Stats from other pubs |
|5 | Fri 4/10 | Repo Check #2 due @ 4pm | Run PrediXcan on our data and work on Presentation | Run PrediXcan on our data and work on Presentation | Run PrediXcan on our data and work on Presentation|
| 6 | Wed 4/15 | 5-min Progress Presentation |  Presentation and work App note | Presentation and work App note | Presentation and work App note |
| 6 | Fri 4/17| App Note Rough Draft due @ 10 pm | Work on App note and compare results | Work on App note and compare results | Work on App note and compare results |
| 7 | Wed 4/22 | Repo Check #3 due @ 4pm | Start final Pipeline and work on final presentation | Start final Pipeline and work on final presentation | Start final Pipeline and work on final presentation |
| 7 | Fri 4/24 | Final Presentation | Final Presentation | Final Presentation | Final Presentation |
| Finals Week | 5/1 | Final Project code due @ 4 pm Final Application Note due @ 4 pm | Final Snakefile and Application Note | Final Snakefile and Application Note | Final Snakefile and Application Note |