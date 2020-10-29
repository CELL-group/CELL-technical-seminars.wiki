This page aims at keeping track of quality references regarding single-cell analysis.

## Bibliography
- [Current best practices in single-cell RNA-seq
analysis: a tutorial](https://www.embopress.org/doi/pdf/10.15252/msb.20188746), Luecken et al. Molecular Systems Biology 2019
- [Feature selection and dimension reduction for single-cell RNA-Seq based on a multinomial model](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1861-6), Townes et al. Genome Biology 2019
  - Interesting control datasets
## Links
### Documentation
- [Orchestrating Single-Cell Analysis with Bioconductor](https://osca.bioconductor.org/)
  - Very complete and illustrated documentation on single-cell analysis through R
### Talk
- [How to perform PCA on single-cell RNA-Seq data in three simple steps](https://www.youtube.com/watch?v=IOe0X-q7FtE)
  - Recommended library scaling factor: cell median transcript count
  - Recommended data transformation method (instead of `log(x + 1)`): Freeman-Tuckey (`√x + √(x + 1)`)
### Dataset
- [10X 1k droplets ERCC, 2017](https://support.10xgenomics.com/single-cell-gene-expression/datasets/1.1.0/ercc?)
  - ~250M reads
  - ~1k droplets
  - 92 ERCCs in various dilution in each droplet