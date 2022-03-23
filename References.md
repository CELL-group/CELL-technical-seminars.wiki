This page aims at keeping track of quality references regarding single-cell analysis.

## Bibliography
- [Tutorial: guidelines for the computational analysis of single-cell RNA sequencing data](https://www.nature.com/articles/s41596-020-00409-w), Andrews et al. Nature protocols 2021
- [Current best practices in single-cell RNA-seq
analysis: a tutorial](https://www.embopress.org/doi/pdf/10.15252/msb.20188746), Luecken et al. Molecular Systems Biology 2019
- [Feature selection and dimension reduction for single-cell RNA-Seq based on a multinomial model](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1861-6), Townes et al. Genome Biology 2019
  - Interesting control datasets

## Single-cell group talks
- 21/03/22: Single-nucleus Multiome (joint RNA-seq + ATAC-seq) analyses of frozen hepatoblastoma tissues, Amélie Roehrig
- 21/09/21: [Spatial exploration of the tumor microenvironment in renal cell cancer](https://github.com/CELL-group/CELL-technical-seminars/blob/main/Presentations/210921_Meylan_Spatial.pdf), Maxime Meylan
- 29/06/21: Single Cell Approaches in Immunometabolism, Jason Cosgrove
- 13/04/21: [Single-nucleus RNA sequencing of longitudinal hepatoblastoma samples to explore phenotypic plasticity](https://github.com/CELL-group/CELL-technical-seminars/blob/main/Presentations/210413_Roehrig_snRNA-seq.pdf), Amélie Roehrig
- 16/03/21: [Analysis of scATACseq using the R package ArchR](https://github.com/CELL-group/CELL-technical-seminars/blob/main/Presentations/210316_Richer_ArchR.pdf), Wilfrid Richer
- 26/01/21: [Batch correction methods for scRNAseq](https://github.com/single-cell-OPEN-group/CELL-technical-seminars/blob/main/Presentations/210126_Becht_Data_integration.pptx), Etienne Becht
- 19/11/20
  - Identification of cell cycle phase for each cell (python package), Clarice Groeneveld
  - Using cell cycle phases as a confounding factor in statistical models – motivation, how to and illustration, Andrei Zinovyev
- 06/11/20
  - [Demultiplexing from FASTQ files to count matrix](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Presentations/201106_Blivet_Demultiplexing.pdf), Gaël Blivet
  - [Pre-processing of scRNAseq data: steps, motivations and limitations](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Presentations/201106_Becht_Pre-processing.pptx), Etienne Becht
- 29/10/20: [Reproducible Research in Computational Biology](https://github.com/single-cell-OPEN-group/CELL-technical-seminars/blob/main/Presentations/201029_Servant_Reproducible_research.pdf), Nicolas Servant
- 24/09/20
  - [Overview of scRNA-seq typical analytical steps with emphasize on known difficulties](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Presentations/200924_Blivet_QC.pdf), Gaël Blivet
  - [Single-cell trajectories reconstruction: ideas, methods and problems](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Presentations/200924_Zinovyev_Trajectory.pdf), Andrei Zinovyev
  - [Integration of single-cell transcriptome in retinoblastoma](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Presentations/200924_Jing_Data_integration.pdf), Jing Liu
  - [Challenges in single-cell data analysis](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Presentations/200924_Fouche_Data_integration.pdf), Aziz Fouché

## Links
### Documentation
- [Orchestrating Single-Cell Analysis with Bioconductor](https://osca.bioconductor.org/)
  - Very complete and illustrated documentation on single-cell analysis through R
- [List of software packages (and the people developing these methods) for single-cell data analysis](https://github.com/seandavi/awesome-single-cell)
### Talk
- [How to perform PCA on single-cell RNA-Seq data in three simple steps](https://www.youtube.com/watch?v=IOe0X-q7FtE)
  - Recommended library scaling factor: cell median transcript count
  - Recommended data transformation method (instead of `log(x + 1)`): Freeman-Tuckey (`√x + √(x + 1)`)
### Dataset resources
- Portals
  - [Broad Institute single cell portal](https://singlecell.broadinstitute.org/single_cell)
- Individual datasets
  - [10X 1k droplets ERCC, 2017](https://support.10xgenomics.com/single-cell-gene-expression/datasets/1.1.0/ercc?)
    - ~250M reads
    - ~1k droplets
    - 92 ERCCs in various dilution in each droplet