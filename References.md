## Bibliography
- [Feature selection and dimension reduction for single-cell RNA-Seq based on a multinomial model](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1861-6), Townes et al. Genome Biology 2019
  - Interesting control datasets
## Links
### Talk
- [How to perform PCA on single-cell RNA-Seq data in three simple steps](https://www.youtube.com/watch?v=IOe0X-q7FtE)
  - Recommended library scaling factor: cell median transcript count
  - Recommended data transformation method (instead of `log(x + 1)`): Freeman-Tuckey (`√x + √(x + 1)`)