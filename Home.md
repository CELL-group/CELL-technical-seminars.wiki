# State of the art single-cell analyses wiki
This wiki aims at documenting the several single-cell common analysis steps and keep it as much as possible up to date. The objectives are:
- to share consensual know-how: choose the appropriate method for each objective
- to warn about pitfalls

Disclaimer:
- This is impossible to list all tools.
- Recommendations can be highly context dependent and have to be rational within the biological context.

Good resources:
- [Current best practices in single‐cell RNA‐seq analysis: a tutorial, Luecken _et al._ Molecular Systems Biology 2019](https://www.embopress.org/doi/10.15252/msb.20188746)
- [Orchestrating Single-Cell Analysis with Bioconductor](https://osca.bioconductor.org/index.html)

## General overview
Errors and non-linearity are introduced at different steps and in different ways during library preparation and sequencing. These errors has to be corrected _in silico_ afterwards.

![General overview](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/sc_errors_introduction.png)

## Demultiplexing
There are two steps of demultiplexing. The first one is to demultiplex the different lanes that might have been multiplexed during Illumina sequencing. This is adressed by Illumina bcl2fastq tool.

The second one aims at identifying barcodes to link reads to their cell of origin.

### Techno dedicated tools
- [10X] [Cellranger](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/what-is-cell-ranger)
  - Not open source (black box)
  - Resource greedy (time, memory and space)
* [CEL-seq(2)] [CEL-seq(2)](https://github.com/campbio/scruff)
* [inDrop] [inDrop pipeline](https://github.com/indrops/indrops)

### Flexible tools

#### [Alevin](https://salmon.readthedocs.io/en/latest/alevin.html)
- integrated from [salmon](https://salmon.readthedocs.io/en/latest/index.html) software, a RNA-seq transcript quantification tool
- natively Drop-seq and 10X but can be parameterized for other read structures
- based on UMI-tools UMI correction (recommended by them)
- work at transcript-level
- resolve multimappers

#### [UMI-tools](https://umi-tools.readthedocs.io/en/latest/index.html)

#### Others
- [scater](https://bioconductor.org/packages/release/bioc/html/scater.html)
- [scPipe](https://bioconductor.org/packages/release/bioc/html/scPipe.html)
- [zUMIs](https://github.com/sdparekh/zUMIs)
 
## Quality control (filtering out bad signal)
The goal is to remove low-quality cells at an early stage to clean downstream analyses. But "sufficient data quality" can only be assessed based on downstream analyses. There should be some kind of circular process from quality control to downstream analyses back and forth for exploratory analyses. By the end, we expect to have 1 BC corresponding to 1 clean cell expression. We want to filter out:
- Empty droplet/well
- Damaged/perforated/dying cells
- Cells affected by failure in lib prep (inefficient RT or PCR)
- Doublets
Some simple metrics are usually used.

### Read/UMI count per BC
Reads with the same UMI and BC are PCR duplicates (except at very large depth, tools such as alevin work at transcript-level). They are, most of the times, not of interest for downstream analyses and should be deduplicated. For further discussion, we'll consider UMI counts instead of read counts.

For different reasons, a BC can have a low UMI count. It is thus considered low-quality and should be filtered out. A threshold on the UMI count / BC can be chosen based on:
- the histogram of weighted UMI counts (number of UMIs per BC vs. total sum of UMIs for this cardinality)
- the "knee" plot where the population above the knee represents "true signal"

![Weighted UMI per BC](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/UMI_per_BC.png)
![UMI per BC (knee plot)](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/UMI_per_BC.knee.png)

### Gene count per BC
Most of the times, cells with a low unique gene count have suffered from a problem during the sequencing process and we want to filter them out. A threshold can be decided based on the frequency plot of cell unique gene counts.

![Genes per BC](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/Genes_per_BC.png)

### Fraction of mitoRNA / ERCC / spike-in RNA
Several "external markers" can be used to detect low quality cells:
* mitochondrial RNA: cells with a high fraction of mitoRNA can be perforated cells that lost cytoplasmic RNA or cells with a very high metabolic activity.
* ERCC: exogenous RNA spike-in controls in different abundance developed by the External RNA Controls Consortium (ERCC). ERCC are supposed to be in constant (small) quantity compared to cell RNA.
* Spike-in: same as above for user defined sequences.

### Tools
* [scater] perCellQCMetrics(), isOutlier(), etc.
* [cellranger] cellranger reanalyze
* Seurat

### Methods
* Visual inspection
* A priori knowledge (e.g. expected number of cells)
* Data-driven: with MADs (median absolute deviations)

![MADs](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/MADs.png)

There are also more advanced methods but they are less obvious to interpret:
* PCA-based approaches
* support vector machines

### Doublet detection
- [DoubletDecon, DePasquale et al. 2018](https://www.sciencedirect.com/science/article/pii/S2211124719312860): combination of deconvolution analysis
- [Scrublet, Wolock et al. 2019](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6625319/): simulation of multiplets from data and building a nearest neighbor classifier
- [Doublet Finder, Mc Ginnis et al. 2019](https://www.cell.com/cell-systems/fulltext/S2405-4712(19)30073-0): actual cell data comparison to artificial pair cell average

### Pitfall & recommendations
- Perform QC for the number of genes, the count depth and the fraction of mitoRNA. Consider these covariates jointly instead of separately.

![Joint plot](https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/Mito_fraction.png)

- Be as permissive of QC thresholding as possible, and revisit QC if downstream clustering cannot be interpreted.
- QC thresholds should be determined separately for each sample to account for sample quality differences.

## Normalization (equalizing kept signal)