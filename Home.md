# State of the art single-cell analyses wiki
## Table of content
- [General overview](#general-overview)
- [Demultiplexing](#demultiplexing)
  * [Techno dedicated tools](#techno-dedicated-tools)
  * [Flexible tools](#flexible-tools)
    + [Alevin](#alevin)
    + [UMI-tools](#umi-tools)
    + [Others](#others)
- [Quality control (filtering out bad signal)](#quality-control--filtering-out-bad-signal-)
  * [Read/UMI count per BC](#read-umi-count-per-bc)
  * [Gene count per BC](#gene-count-per-bc)
  * [Fraction of mitoRNA / ERCC / spike-in RNA](#fraction-of-mitorna---ercc---spike-in-rna)
  * [Tools](#tools)
  * [Methods](#methods)
  * [Doublet detection](#doublet-detection)
  * [Pitfall & recommendations](#pitfall---recommendations)
- [Normalization (equalizing kept signal)](#normalization--equalizing-kept-signal-)
  * [Library size normalization](#library-size-normalization)
  * [Deconvolution normalization](#deconvolution-normalization)
  * [Spike-ins normalization](#spike-ins-normalization)
  * [Downsampling](#downsampling)
  * [Dropout](#dropout)
  * [Log(x + 1) transform](#log-x---1--transform)
  * [Gene normalization](#gene-normalization)
- [Data correction](#data-correction)
  * [Biological variability](#biological-variability)
  * [Technical variability](#technical-variability)
- [Data integration](#data-integration)
  * [Pitfalls & recommendations](#pitfalls---recommendations)
- [Feature selection](#feature-selection)
  * [Highly variable genes (HGVs)](#highly-variable-genes--hgvs-)
- [Dimensionality reduction](#dimensionality-reduction)
  * [PCA](#pca)
  * [NMF (non-negative matrix factorization)](#nmf--non-negative-matrix-factorization-)
  * [t-SNE](#t-sne)
  * [UMAP](#umap)
<hr>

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

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/sc_errors_introduction.png">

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
By the end, we expect to have a matrix of counts (usually cells as columns and genes as rows).

### Read/UMI count per BC
Reads with the same UMI and BC are PCR duplicates (except at very large depth, tools such as alevin work at transcript-level). They are, most of the times, not of interest for downstream analyses and should be deduplicated. For further discussion, we'll consider UMI counts instead of read counts.

For different reasons, a BC can have a low UMI count. It is thus considered low-quality and should be filtered out. A threshold on the UMI count / BC can be chosen based on:
- the histogram of weighted UMI counts (number of UMIs per BC vs. total sum of UMIs for this cardinality)
- the "knee" plot where the population above the knee represents "true signal"

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/UMI_per_BC.png">
<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/UMI_per_BC.knee.png">

### Gene count per BC
Most of the times, cells with a low unique gene count have suffered from a problem during the sequencing process and we want to filter them out. A threshold can be decided based on the frequency plot of cell unique gene counts.

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/Genes_per_BC.png">

### Fraction of mitoRNA / ERCC / spike-in RNA
Several "external markers" can be used to detect low quality cells:
* mitochondrial RNA: cells with a high fraction of mitoRNA can be perforated cells that lost cytoplasmic RNA or cells with a very high metabolic activity.
* ERCC: exogenous RNA spike-in controls in different abundance developed by the External RNA Controls Consortium (ERCC). ERCC are supposed to be in constant (small) quantity compared to cell RNA. Though [10X doesn't recommend](https://kb.10xgenomics.com/hc/en-us/articles/217263926-Can-ERCC-spike-ins-be-used-for-normalization-) to use them for normalization or at least to follow several recommandations if os.
* Spike-in: same as above for user defined sequences.

### Tools
* [scater] perCellQCMetrics(), isOutlier(), etc.
* [cellranger] cellranger reanalyze
* Seurat

### Methods
* Visual inspection
* A priori knowledge (e.g. expected number of cells)
* Data-driven: with MADs (median absolute deviations)

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/MADs.png">

There are also more advanced methods but they are less obvious to interpret:
* PCA-based approaches
* support vector machines

### Doublet detection
- [DoubletDecon, DePasquale et al. 2018](https://www.sciencedirect.com/science/article/pii/S2211124719312860): combination of deconvolution analysis
- [Scrublet, Wolock et al. 2019](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6625319/): simulation of multiplets from data and building a nearest neighbor classifier
- [Doublet Finder, Mc Ginnis et al. 2019](https://www.cell.com/cell-systems/fulltext/S2405-4712(19)30073-0): actual cell data comparison to artificial pair cell average

### Pitfall & recommendations
- Perform QC for the number of genes, the count depth and the fraction of mitoRNA. Consider these covariates jointly instead of separately.

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/Mito_fraction.png">

- Be as permissive of QC thresholding as possible, and revisit QC if downstream clustering cannot be interpreted.
- QC thresholds should be determined separately for each sample to account for sample quality differences.

## Normalization (equalizing kept signal)
The goal is to eliminate counts sampling effect (cell-specific biases: cDNA capture or PCR amplification efficiency attributable to the difficulty of creating a consistent library from minimal starting material) and obtain correct relative gene expression abundance between cells driven by biology and not technical noise.

Depending on the study, either we want all genes to be weighted equally for downstream analyses or the magnitude of expression of a gene is an informative proxy for the importance of the gene and we want to keep this information.

Depending on the kind of data, full length or 3'-enrichment, the gene length might be taken into consideration in the normalization process (e.g. TPM).

There is no perfect method and this step should be done carefully. Normalization is a very important step regarding downstream analyses. There is a tool, [scone](https://bioconductor.org/packages/release/bioc/vignettes/scone/inst/doc/sconeTutorial.html), that propose to help the normalization workflow to choose:
"scone supports a rational, data-driven framework for assessing the efficacy of various normalization workflows, encouraging users to explore trade-offs inherent to their data prior to finalizing their data normalization strategy. We provide an interface for running multiple normalization workflows in parallel, and we offer tools for ranking workflows and visualizing study-specific trade-offs.".

### Library size normalization
This consists in having all cells with the same total UMI count (for example to the median cell UMI count). The library size factor is defined such as the mean size factor across all cells is 1. It assumes that any up-regulation in a DE group of genes is compensated by a down-regulation in another one. Though library size normalization is usually sufficient to exploratory analyses where the aim is to cluster and identify clusters marker genes.

### Deconvolution normalization
A compositional bias is often present when imbalance exists between groups of DE genes. If a gene X is up-regulated in a cell A compared to the cell B, then either (i) more sequencing resources are devoted to X than to others non-DE genes or (ii) more reads from X are inflating the library size . In both cases, the non-DE genes expression value is decreased (in the 2nd case, the scaling factor will be more important and decrease more the non-DE genes).

The assumption is that most of the genes are non-DE. Thus, any differences across the expression of the non-DE majority of genes can be used to decipher technical noise. To overcome the zero and low counts abundance, these methods pool counts from many similar cells for a more accurate size factor estimation. Pool-based size factors are then "deconvolved" into cell-based factors and applied.

### Spike-ins normalization
Spike-ins (especially ERCCs) have supposedly been added to the cell in a constant quantity. Their detection per cell can then be used to determine the scaling factor. The differences in library sizes (independent of sampling) are preserved and no assumption is made about the absence of many DE genes. Though the assumption is that spike-ins suffer from biases in the same relative manner as endogenous genes. Spike-ins normalization should be used when different total counts per cell is an information that has to be preserved for downstream analyses. the compositional.

### Downsampling
If we assume that all cell initially contain an equal number of mRNA molecules and count depth differences only stem from sampling, downsampling is a solution. However, it increases technical dropout. Thus, downsampling can deliver a more realistic representation of what cellular expression profiles would look like at similar count depths.

### Dropout
Fighting dropout aims at replacing zero counts with appropriate values. Some people showed that it improves gene-gene correlations. This step can be integrated with normalization or batch correction steps.

Be careful with the expected data, some methods require normalized ones whereas others expect data following a negative binomial distribution (raw data). There is a high risk of over or under-correcting so the decision to tackle dropout should be well considered.

Approaches:
* pool-based size factors (MAGIC, scImpute)
* negative binomial model parameter estimations (SAVER)
* neural network (DCA, scVI)

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/DCA.png">

Tools:
* MAGIC (van Dijk et al. 2018): input raw data
* DCA (Eraslan et al. 2019): a deep count autoencoder network (DCA), input raw data
* scVI (Lopez et al. 2018): stochastic optimization and deep neural networks to aggregate information across similar cells and genes and to approximate the distributions that underlie observed expression values
* SAVER (Huang et al. 2018): SAVER assumes that the count of each gene in each cell follows a Poisson-Gamma mixture, also known as a negative binomial model. Instead of specifying the Gamma prior, we estimate the prior parameters in an empirical Bayes-like approach with a Poisson Lasso regression using the expression of other genes as predictors. Once the prior parameters are estimated, SAVER outputs the posterior distribution of the true expression, which quantifies estimation uncertainty, and the posterior mean is used as the SAVER recovered expression value. Input both raw or normalized data but better with the latter.
* scImpute (Li et al. 2018): input normalized data

### Log(x + 1) transform
After normalization, count matrices are typically log(x + 1)-transformed which has 3 important effects:
* distances between expression values are log fold changes ("10 vs 50" is more interesting than "1100 vs 1000"), this is important in downstream procedures based on Euclidean distances, which includes many forms of clustering and dimensionality reduction
* mitigates (but not remove) the mean-variance relationship
* reduces the skewness of data to approximate the fact that there are normally distributed (they are actually log-normally distributed)

In [this video](https://www.youtube.com/watch?v=IOe0X-q7FtE), it is recommended to use Freeman-Tuckey transformation (√x + √(x+1)) which crushes less the highly expressed genes.

### Gene normalization
In the same way that cell are normalized, gene counts can also be if we want them to be equally weighted for downstream analysis (not if the magnitude of expression is important). The principle is to scale gene counts to have zero mean and unit variance. There is currently no consensus on this question.

## Data correction
While normalization tackles count sampling effect, data still contain some unwanted biological and technical variability.

### Biological variability
The main biological effect is related to cell cycle. Scanpy and Seurat propose a simple linear regression against a cell cycle score (from a list of marker genes). There also are more complex mixture models like [f-scLVM](https://pythonhosted.org/fscLVM/index.html). These methods can also be applied to other known biological variability such as mitochondrial gene expression.

It is recommended to regress out for this effect mainly for trajectory inference analyses. This, as usual, highly depend on the goal of the study and should be processed with care. For example, it has been argued that variation in cell size accounts for the transcriptomic effect attributed to cell cycle.  Thus, cell cycle can be already partially corrected by normalization.

### Technical variability
The batch effect is a technical variation among samples or cells in the same experiment. Usually, it's corrected in a linear way where the batch contribution in both mean and variance is taken into account. The tool [ComBat](https://rdrr.io/bioc/sva/man/ComBat.html), that was designed for bulk sequencing has been shown to perform well for single-cell.

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/Batch_correction.png" width="800">

## Data integration
Data integration combines datasets from different origins. It is usually performed through non-linear methods with tools like:
* CCA
* MNN
* Scanorama
* RISC
* scGen
* LIGER
* BBKNN
* Harmony
* etc.

### Pitfalls & recommendations
* Correct biological effect for trajectory inference and if other biological phenomenon of interest are not masked by the process
* Regress out technical and biological effects jointly rather than serially.
* Luecken et al. 2019 recommend performing batch correction via ComBat if cell type and state compositions between batches are consistent.
* Data integration and batch correction should be performed by different methods. Data integration tools may over-correct simple batch effects.
* Users should be cautious of signals found only after expression recovery. Exploratory analysis may be best performed without this step.
* Be careful with expected input data (normalized or raw counts).

## Feature selection
To go further in the analysis, it is often necessary to select genes of interest in order to keep useful information about biology and remove random noise. Moreover, working on a smaller number of genes will lower the computation time and resources needed and ease vizualisation.

There are several approaches to select the genes to keep further in the analysis.

### Highly variable genes (HGVs)
Highly variable genes, usually between 1k and 5k, should be chosen after technical data correction. The assumption is that the expression profile of most genes  is dominated by technical noise. But one should keep in mind that there can be exceptions:
* there can also be uninteresting biological variations (e.g. transcriptional bursting)
* case of a strong up-regulation of cell-type specific genes at a particular abundance (when gene expression is binned)
* etc.

There are several methods to determine the HGVs:
* In Scanpy and Seurat, genes are binned according to their mean expression and, in each bin, genes with the highest variance-to-mean ratio are selected as HGVs.
* The variance of log counts have the benefit of arise from the values that will be used downstream (clustering, dimensionality reduction). The total variance of each gene is broken into technical and biological components.
* It is also possible to define them thanks to the squared coefficient of variation which is closely related to the dispersion parameter of the negative binomial distribution in packages like edgeR and DESeq2. In practice, it is the quantification of the deviation from the trend in terms of the ratio of its CV² to the fitted value of the trend at its abundance.
* When we face very heterogeneous populations (possibly across merged datasets), we can keep all the genes above the trend if we fear to ignore marker genes for low-abundance subpopulations. This gives the chance to secondary structures to show up but is less predictable in terms of geneset size.
* It's also possible to keep an a priori genes of interest list to focus on specific aspects of biology heterogeneity that may be hidden when using unsupervised methods. With the downside of a limited capacity to novel/unexpected variations.

Variance of log-counts vs squared coefficient of variation:
* CV² tends to give higher rank to low-abundance HVGs driven by upregulation in rare subpopulations (variance increase on the raw scale > log-scale).
* However, the variation described by the CV² is less directly relevant to downstream procedures operating on the log-counts, and the reliance on the ratio can assign high rank to uninteresting genes with low absolute variance.
* “Orchestrating” generally prefer the use of the variance of log-counts.

## Dimensionality reduction
Dimensionalty reduction identifies the few dimensions (which are very less numerous than the gene count) describing the expression profiles. This will lower the computational needs and ease visualization. The goal is either to visualize (restricted to 2-3 dimensions) or to summarize the dataset. There a lot of manners to do it, some of which are linear, others non-linear:
* A: PCA
* B: t-SNE
* C: Diffusion maps
* D: UMAP
* E: Force-directed graph

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/Visualizations.png">

### PCA
PCA is a linear method which means that is allow a consistent interpretation across all regions. It will not introduce artificial structure but is usually unsatisfactory to visualize complex populations on the two first components only. Looking at the few first components pairwise can sometimes help.

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/zeisel-pca-1.png" width="500">
<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/zeisel-pca-multi-1.png" width="500">

To identify the interesting number of components, it is possible to:
* using technical noise, keeping the top set that explain 80% of the variance
* find the elbow point (plot of the variance explained by successive PCs)

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/elbow-1.png" width="500">

PCA can be used as a pre-processing for non-linear dimensionality reduction methods.

### NMF (non-negative matrix factorization)
There is also the NMF method that is less visual but still does dimensionality reduction. The principle is to approximate the count matrix but the product of two lower-rank matrices W and H. The main benefice over PCA is that the individual factors can be directly interpreted based on the identity of the highly weighted genes in the basis matrix W and the affected cells in the coordinate matrix H. The top ranking genes for each factor may be assigned a biological meaning. It provides a fast alternative to characterize population heterogeneity compared to clustering and marker gene detection. But there is no guarantee that each factor represents on orthogonal biological process. It tends to assign higher weight to high-abundance genes. "Orchestrating" tends to prefer PCA for general-purpose dimensionality reduction given that the interpretability is usually not a critical feature. But NMF can provide another perspective for a sanity check. For example, we would hope that any identified clusters and marker genes would correspond to large values in the W and H matrices for the relevant factors.

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/heat-nmf-zeisel-1.png" width="800">

### t-SNE
t-SNE, a non-linear method, stands for t-distributed neighbor embedding and focuses on local similarity at the expense of global structure. Despite its great interest, it has several issues:
* computationally intensive
* it needs to be repeated several times to ensure that the results are representative
* it is advisable to test different perplexity values
* it inflates the dense clusters and compress sparse ones (size is not an accurate subpopulation heterogeneity measure)

<img src="https://github.com/single-cell-OPEN-group/State-of-the-art-analyses/blob/main/Wiki_images/tsne-perplexity-1.png">

### UMAP
UMAP stands for Uniform Manifold Approximation and Projection and is another non-linear method, alternative to the force-directed graph layout. It's the one advised by Luecken for exploratory visualization. In comparison with t-SNE:
* it's much faster
* it tends to have more compact visual clusters
* it attempts to preserve more the global structure
* it also has its own hyperparameters that affects the visualization (e.g. n_neighbors or min_dist)