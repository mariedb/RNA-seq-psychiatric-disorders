# Post-mortem brain RNA-seq in psychiatric disorders (GSE80655)

Group project for the course *Large-Scale Analysis of Biomedical Data* (Ghent University, academic year 2026–2027).

**Group:** 23
**Authors:** Marie De Bruycker, Irma Van Parys, Liv Cuyckens, Hannah Czorniczek

## Project overview

We analyse bulk RNA-seq data of post-mortem brain tissue from 96 donors (24 schizophrenia, 24 bipolar disorder, 24 major depressive disorder, 24 controls). Tissue was taken from up to three brain regions per donor (anterior cingulate cortex (AnCg), dorsolateral prefrontal cortex (DLPFC) and nucleus accumbens (nAcc)), for 281 samples in total.

| Part | Question / goal | Notebook |
|---|---|---|
| 1 | Explore, preprocess and quality-control the data | `Part 1 & 2 Final_Version.ipynb` |
| 2 | Does *SLC17A7* expression differ between diagnosis groups after accounting for brain region? | `Part 1 & 2 Final_Version.ipynb` |
| 3 | Which genes differ between schizophrenia and controls in the DLPFC (limma-voom, Benjamini–Hochberg)? | `Part 3_Final_Version.ipynb` |
| 4 | Can gene expression in the AnCg predict the diagnosis of unseen donors? | `Part 4_Final_Version.ipynb` |

## Data

The data come from Ramaker *et al.* (2017) and are publicly available in the Gene Expression Omnibus under accession [GSE80655](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE80655). The two input files were provided through the course:

| File | Content |
|---|---|
| `GSE80655_counts.csv` | Raw read counts: 57,905 Ensembl genes × 281 samples |
| `GSE80655_metadata.csv` | Sample information: 281 samples × 11 variables |

**The raw input files are not included in this repository.** Obtain them from GEO or from the course materials.

The folder `processed/` contains the prepared data written by Part 1, so Parts 3 and 4 can be run without running Part 1 first:

| File | Content | Used in |
|---|---|---|
| `GSE80655_log2_tmm_cpm_filtered.csv.gz` | Filtered and normalized expression, log2(TMM-CPM + 1), 18,693 genes × 278 samples | Parts 3 and 4 |
| `GSE80655_counts_filtered.csv.gz` | Raw counts of the same genes and samples | Part 3 |
| `GSE80655_metadata_qc.csv` | Metadata of the 278 samples with imputed pH and QC variables | Parts 3 and 4 |
| `gene_symbols.csv` | Gene names and chromosomes (Ensembl GRCh37, from the annotables package) | Part 4 |

## Repository structure

```
.
├── README.md
├── Part 1 & 2 Final_Version.ipynb
├── Part 3_Final_Version.ipynb
├── Part 4_Final_Version.ipynb
├── processed/      # prepared data (see Data)
└── results/        # figures and tables (created when the notebooks run)
```

## How to run

Run the notebooks from top to bottom, in the order of the parts.

**Google Colab.** Every notebook runs in its own Colab session, so files must be uploaded per notebook.

- **Part 1 + 2:** upload `GSE80655_counts.csv` and `GSE80655_metadata.csv`.
- **Part 3:** upload the three files of `processed/` used in Part 3.
- **Part 4:** upload `GSE80655_log2_tmm_cpm_filtered.csv.gz`, `GSE80655_metadata_qc.csv` and also the raw `GSE80655_counts.csv` (needed for the check with preprocessing on the training donors only).

## Main processing choices

All choices and their justification are documented in the notebooks.

## Reference

Ramaker RC, Bowling KM, Lasseigne BN, *et al.* Post-mortem molecular profiling of three psychiatric disorders. *Genome Medicine* 2017;9:72. https://doi.org/10.1186/s13073-017-0458-5

## Use of AI tools

Claude (Anthropic) and ChatGPT (OpenAI) were used to help write, review and debug code and text. All analyses were checked by the authors, who take full responsibility for the work.
