# L4137_HBEC_EV_Transcriptomics
Transcriptomic Profiling of Extracellular Vesicles Released by Human Bronchial Epithelial Cells Following Exposure to Various Common Allergens

## Quick use

Test data has been pre-loaded into the workflow file paths to allow functionality testing. N.B. This will not generate the same results presented in the study.

**1. Create environments:**

```
conda env create -f environments/L4137.yaml
conda env create -f environments/L4137_cutadapt.yaml
conda env create -f environments/L4137_mirdeep2.yaml
```

**2. Run the high-performance computer (HPC) component of the workflow:**

```
cd scripts/workflow

sbatch run.sh
```

**3. Sequentially run the R scripts from the directory containing the script:**

```
cd scripts/workflow/*   

Rscript my.script
```

Table of Contents
=================

   * [Introduction](#introduction)
   * [Installation](#installation)
   * [Scripts](#scripts)
   * [Input data](#input-data)
   * [Methods](#methods)
   * [Citations](#citations)



## Introduction

This repository contains the code used to obtain the results in the study *Transcriptomic analysis of EV miRNA cargo derived from allergen-exposed airway epithelial cells using open-access software*.

The repository contains the following code:

1. Scripts to re-create the workflow: `cd scripts/workflow/*`
2. Scripts to re-create the figures: `cd scripts/figures/*`
3. Supplementary material: `cd supplementary_material`
4. Custom-made template bash script: `./bash_template.sh`


## Installation

### Getting the repository

Clone the github:

```
git clone https://github.com/CJ770411/L4137_HBEC_EV_Transcriptomics.git
```

### Environments

This workflow uses the following Conda environments:

- L4137.yaml
- L4137_cutadapt.yaml
- L4137_mirdeep2.yaml


## Scripts

This pipeline processes raw small-RNA sequencing data, performs miRNA differential expression and finally pathway enrichment analysis.

N.B. Pathway enrichment analysis was only performed on primary human bronchial epithelial cells (HBECs).

The following scripts are used for primary HBEC and Calu-3 analysis:

1. 01_raw_read_trimming.sh
2. 02_reads_qc.sh
3. 03_download_mirna_references.sh
4. 04_collapse_reads.sh
5. 04_collapse_reads.sh
6. 06_create_count_matrix.sh
7. 07_DE_analysis.sh

The following scripts are used for **only** primary HBEC analysis:

8. 08_FE_indirect.sh
9. 09_FE_direct.sh


## Input data

### Primary HBEC dataset

| Condition | Replicate | Sequencing ID | File type |
|-----------|-----------|---------------|-----------|
| PBS | 1 | NGS-110-028_S28_R1_001 | gzipped FASTQ |
| PBS | 2 | NGS-110-016_S16_R1_001 | gzipped FASTQ |
| PBS | 3 | NGS-110-007_S7_R1_001 | gzipped FASTQ |
| 0_005_ug_cm2_Protease | 1 | NGS-110-029_S29_R1_001 | gzipped FASTQ |
| 0_005_ug_cm2_Protease | 2 | NGS-110-017_S17_R1_001 | gzipped FASTQ |
| 0_005_ug_cm2_Protease | 3 | NGS-110-011_S11_R1_001 | gzipped FASTQ |
| 0_08_ug_cm2_Protease | 1 | NGS-110-012_S12_R1_001 | gzipped FASTQ |
| 0_08_ug_cm2_Protease | 2 | NGS-110-025_S25_R1_001 | gzipped FASTQ |
| 0_08_ug_cm2_Protease | 3 | NGS-110-006_S6_R1_001 | gzipped FASTQ |
| 2_ug_cm2_Protease | 1 | NGS-110-004_S4_R1_001 | gzipped FASTQ |
| 2_ug_cm2_Protease | 2 | NGS-110-026_S26_R1_001 | gzipped FASTQ |
| 2_ug_cm2_Protease | 3 | NGS-110-003_S3_R1_001 | gzipped FASTQ |
| 24_ug_cm2_Protease | 1 | NGS-110-030_S30_R1_001 | gzipped FASTQ |
| 24_ug_cm2_Protease | 2 | NGS-110-019_S19_R1_001 | gzipped FASTQ |
| 24_ug_cm2_Protease | 3 | NGS-110-008_S8_R1_001 | gzipped FASTQ |

### Calu-3 dataset

| Condition | Replicate | Sequencing ID | File type |
|-----------|-----------|---------------|-----------|
| Untreated | 1 | NGS-110-021_S21_R1_001 | gzipped FASTQ |
| Untreated | 2 | NGS-110-018_S18_R1_001 | gzipped FASTQ |
| Untreated | 3 | NGS-110-002_S2_R1_001 | gzipped FASTQ |
| Der_p_1_active | 1 | NGS-110-027_S27_R1_001 | gzipped FASTQ |
| Der_p_1_active | 2 | NGS-110-005_S5_R1_001 | gzipped FASTQ |
| Der_p_1_active | 3 | NGS-110-023_S23_R1_001 | gzipped FASTQ |
| Der_p_1_inactive | 1 | NGS-110-020_S20_R1_001 | gzipped FASTQ |
| Der_p_1_inactive | 2 | NGS-110-009_S9_R1_001 | gzipped FASTQ |
| Der_p_1_inactive | 3 | NGS-110-001_S1_R1_001 | gzipped FASTQ |
| Can_f_1 | 1 | NGS-110-024_S24_R1_001 | gzipped FASTQ |
| Can_f_1 | 2 | NGS-110-015_S15_R1_001 | gzipped FASTQ |
| Can_f_1 | 3 | NGS-110-013_S13_R1_001 | gzipped FASTQ |


## Methods

### 1. Sequencing read trimming

Raw sequencing data (FASTQ format files) is trimmed using Cutadapt to remove adapter contamination and isolate reads that are the approximate length of an miRNA molecule.

### 2. Quality control / RNA composition analysis

Quality of raw reads and trimmed reads (FASTQ format files) is determined using FastQC and the composition of RNA within the library is established using miRTrace. The outputs are compiled into a single HTML report using MultiQC.

### 3. Download miRNA reference files

Known precursor (hairpin) and mature *Homo sapiens* miRNA sequences are downloaded from miRBase for subsequent read mapping.

### 4. Read mapping and quantification

Trimmed reads FASTQ files are collapsed and then reads are mapped to known mature miRNA sequences and quantified. miRNA read counts are compiled into a TSV file to enable differential expression analysis using edgeR. 

### 5. Differential expression analysis

miRNA counts are used to establish differentially expressed (DE) miRNAs between untreated and treated conditions. This outputs a CSV file containing signifacntly DE miRNAs.

### 6. Pathway enrichment analysis (primary HBECs only)

Significant DE miRNAs are subjected to target-gene level and miRNA-level enrichment.

- Target-gene level - All data processing is performed within RStudio.
- miRNA-level - Lists of DE miRNAs (and background miRNAs) are generated in RStudio and outputted as a TXT file. The text was then copied and pasted into the relevant box on the miEAA 2.0 website to perform over-representation analysis and miRNA-set enrichment analysis.


## Citations

### Software tools

| Software  | Version | Reference |
|---------------------|---------|-----------|
| Cutadapt | 5.2 | Martin M (2011). *Cutadapt removes adapter sequences from high-throughput sequencing reads.* **EMBnet.journal**, 17(1), 10–12. https://doi.org/10.14806/ej.17.1.200 |
| FastQC | 0.12.1 | Andrews S (2010). *FastQC: A Quality Control Tool for High Throughput Sequence Data.* Available from: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/ |
| miRTrace | 1.0.1 | Koster J, et al. (2019). *miRTrace: a quality control tool for small RNA sequencing data.* **BMC Bioinformatics**, 20, 520. https://doi.org/10.1186/s12859-019-3093-7 |
| MultiQC | 1.34 | Ewels P, et al. (2016). *MultiQC: summarize analysis results for multiple tools and samples in a single report.* **Bioinformatics**, 32(20), 3047–3048. https://doi.org/10.1093/bioinformatics/btw354 |
| miRDeep2 | 2.0.1.3 | Friedländer MR, et al. (2012). *Discovering microRNAs from deep sequencing data using miRDeep2.* **Nature Biotechnology**, 30, 339–342. https://doi.org/10.1038/nbt.2144 |
| miRBase | 22.1 | Kozomara A, Birgaoanu M, Griffiths-Jones S (2019). *miRBase: from microRNA sequences to function.* **Nucleic Acids Research**, 47(D1), D155–D162. https://doi.org/10.1093/nar/gky1141 |
| miRTarBase | 9 | Huang HY, et al. (2022). *miRTarBase update 2022: an informative resource for experimentally validated miRNA–target interactions.* **Nucleic Acids Research**, 50(D1), D222–D230. https://doi.org/10.1093/nar/gkab1079 |
| miEAA | 2.1 | Kern F, et al. (2021). *miEAA 2.0: integrating multi-species microRNA enrichment analysis and functional annotation.* **Nucleic Acids Research**, 49(W1), W173–W180. https://doi.org/10.1093/nar/gkab383 |
| miRPathDB | Accessed 10th July 2026 | Kehl T, et al. (2020). *miRPathDB 2.0: a comprehensive database for miRNA pathway analysis.* **Nucleic Acids Research**, 48(D1), D481–D487. https://doi.org/10.1093/nar/gkz897 |
| Reactome Pathway Database | 1.56.0 | Gillespie M, et al. (2022). *The Reactome pathway knowledgebase 2022.* **Nucleic Acids Research**, 50(D1), D687–D692. https://doi.org/10.1093/nar/gkab1028 |
| PubMed | Accessed 12 July 2026 | National Library of Medicine. *PubMed: a database of biomedical literature.* Available from: https://pubmed.ncbi.nlm.nih.gov/ |

### R Packages

| Package             | Version | Reference                                                                                                                                                                                                                                                                                     |
| ------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **clusterProfiler** | 4.18.4  | Yu G, Wang LG, Han Y, He QY (2012). *clusterProfiler: an R package for comparing biological themes among gene clusters.* **OMICS**, 16(5), 284–287. [https://doi.org/10.1089/omi.2011.0118](https://doi.org/10.1089/omi.2011.0118)                                                            |
| **edgeR**           | 4.8.2   | Robinson MD, McCarthy DJ, Smyth GK (2010). *edgeR: a Bioconductor package for differential expression analysis of digital gene expression data.* **Bioinformatics**, 26(1), 139–140. [https://doi.org/10.1093/bioinformatics/btp616](https://doi.org/10.1093/bioinformatics/btp616)           |
| **multiMiR**        | 1.32.0  | Ru Y, et al. (2014). *The multiMiR R package and database: integration of microRNA–target interactions along with their disease and drug associations.* **Nucleic Acids Research**, 42(Database issue), D133–D141. [https://doi.org/10.1093/nar/gkt1014](https://doi.org/10.1093/nar/gkt1014) |
| **org.Hs.eg.db**    | 3.22.0  | Carlson M. (2026). *org.Hs.eg.db: Genome-wide annotation for Human.* R package version 3.22.0. Bioconductor.                                                                                                                                                                                  |
| **ReactomePA**      | 1.54.0  | Yu G, He QY (2016). *ReactomePA: an R/Bioconductor package for Reactome pathway analysis and visualization.* **Molecular BioSystems**, 12(2), 477–479. [https://doi.org/10.1039/C5MB00663E](https://doi.org/10.1039/C5MB00663E)                                                               |
| **R**               | 4.5.3   | R Core Team (2025). *R: A Language and Environment for Statistical Computing.* R Foundation for Statistical Computing, Vienna, Austria.                                                                                                                                                       |
| **dplyr**           | 1.2.1   | Wickham H, François R, Henry L, Müller K, Vaughan D. *dplyr: A Grammar of Data Manipulation.* R package version 1.2.1.                                                                                                                                                                        |
| **ggplot2**         | 4.0.3   | Wickham H. (2016). *ggplot2: Elegant Graphics for Data Analysis.* Springer, New York. [https://doi.org/10.1007/978-3-319-24277-4](https://doi.org/10.1007/978-3-319-24277-4)                                                                                                                  |
| **ggplotify**       | 0.1.3   | Yu G. *ggplotify: Convert Plot to 'ggplot' Object.* R package version 0.1.3.                                                                                                                                                                                                                  |
| **ggpubr**          | 1.0.0   | Kassambara A. *ggpubr: 'ggplot2' Based Publication Ready Plots.* R package version 1.0.0.                                                                                                                                                                                                     |
| **ggrepel**         | 0.9.8   | Slowikowski K. *ggrepel: Automatically Position Non-Overlapping Text Labels with 'ggplot2'.* R package version 0.9.8.                                                                                                                                                                         |
| **patchwork**       | 1.3.2   | Pedersen TL. *patchwork: The Composer of Plots.* R package version 1.3.2.                                                                                                                                                                                                                     |
| **pheatmap**        | 1.0.13  | Kolde R. *pheatmap: Pretty Heatmaps.* R package version 1.0.13.                                                                                                                                                                                                                               |
| **RColorBrewer**    | 1.1-3   | Neuwirth E. *RColorBrewer: ColorBrewer Palettes.* R package version 1.1-3.                                                                                                                                                                                                                    |
| **readr**           | 2.2.0   | Wickham H, Hester J, Bryan J. *readr: Read Rectangular Text Data.* R package version 2.2.0.                                                                                                                                                                                                   |
| **scales**          | 1.4.0   | Wickham H, Pedersen TL, Seidel D. *scales: Scale Functions for Visualization.* R package version 1.4.0.                                                                                                                                                                                       |
| **stringr**         | 1.6.0   | Wickham H. *stringr: Simple, Consistent Wrappers for Common String Operations.* R package version 1.6.0.                                                                                                                                                                                      |
| **tidyr**           | 1.3.2   | Wickham H, Vaughan D, Girlich M. *tidyr: Tidy Messy Data.* R package version 1.3.2.                                                                                                                                                                                                           |
| **viridis**         | 0.6.5   | Garnier S. *viridis: Colorblind-Friendly Color Maps for R.* R package version 0.6.5.                                                                                                                                                                                                          |
