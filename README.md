# RNA-seq Differential Expression Analysis with `purrr::map()`

An R-based RNA-seq analysis exploring differential gene expression and
pathway enrichment using `DESeq2`, `clusterProfiler`, and `purrr::map()`.

This project follows along with the [Chatomics tutorial by Ming Tang](https://divingintogeneticsandgenomics.com/post/list-column-rnaseq/)
on using list-columns and `purrr::map()` to efficiently perform multiple
RNA-seq comparisons without repeatedly copying and pasting analysis code.

---

## Project Overview

This project uses the publicly available **GSE197576** RNA-seq dataset from
NCBI GEO.

The dataset contains RNA-seq measurements from **SW480 colorectal cancer
cells** under different gene knockout and oxygen conditions.

The experimental conditions include:

- `sgCTRL` — control guide RNA
- `sgITPR3` — ITPR3 knockout
- `sgRELB` — RELB knockout
- `Normoxia` — normal oxygen conditions
- `Hypoxia` — low oxygen conditions

The analysis initially examines a single comparison:

> **Hypoxia vs. Normoxia in sgCTRL cells**

The workflow is then generalized to perform multiple differential-expression
comparisons using a tibble containing contrasts and `purrr::map()` /
`purrr::map2()`.

---

## Dataset

**GEO accession:** [GSE197576](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE197576)

The raw count matrix used in this analysis is:

```text
GSE197576_raw_gene_counts_matrix.tsv.gz
