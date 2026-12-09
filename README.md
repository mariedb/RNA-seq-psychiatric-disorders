# Post-mortem brain RNA-seq in psychiatric disorders (GSE80655)

Group project for the course *Large-Scale Analysis of Biomedical Data* (Ghent University, academic year 2026–2027).

**Group:** 23
**Authors:** Marie De Bruycker, Irma Van Parys, Liv Cuyckens, Hannah Czorniczek

## Project overview

We analyse bulk RNA-seq data of post-mortem brain tissue from 96 donors (24 schizophrenia, 24 bipolar disorder, 24 major depressive disorder, 24 controls). Tissue was taken from up to three brain regions per donor (anterior cingulate cortex (AnCg), dorsolateral prefrontal cortex (DLPFC) and nucleus accumbens (nAcc)), for 281 samples in total.

The project has four parts:

| Part | Question / goal | Notebook |
|---|---|---|
| 1 | Explore, preprocess and quality-control the data | `[notebook name]` |
| 2 | Multivariable hypothesis: does *SLC17A7* expression differ between psychiatric diagnosis groups after accounting for brain region? | `[notebook name]` |
| 3 | Multiple testing study | `[notebook name]` |
| 4 | Machine learning application | `[notebook name]` |

## Data

The data come from Ramaker *et al.* (2017) and are publicly available in the Gene Expression Omnibus under accession [GSE80655](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE80655). The two input files were provided through the course:

| File | Content |
|---|---|
| `GSE80655_counts.csv` | Raw read counts: 57,905 Ensembl genes (rows, column `gene_id`) × 281 samples (columns `SL…`) |
| `GSE80655_metadata.csv` | Sample information: 281 samples × 11 variables (GEO accession, sample ID, brain region, diagnosis, age, sex, ethnicity, post-mortem interval, brain pH, donor ID) |

**The data files are not included in this repository**. Obtain them from GEO (GSE80655) or from the course materials and place them in the same folder as the notebooks before running.

The column `description` in the metadata matches the sample columns of the count matrix. The input files are never modified; all processing is done in the notebooks.

## Repository structure

```
.
├── README.md
├── GSE80655_*.csv         # input files (not in the repository, see Data)
├── processed/             # prepared data written by Part 1 (created when the notebook runs)
├── results/               # figures and tables (created when the notebook runs)
└── *.ipynb                # analysis notebooks, run in the order of the parts
```

## How to run

1. Install Python (we used 3.13) and the required packages:

   ```
   pip install numpy pandas scipy matplotlib seaborn scikit-learn statsmodels
   ```

   Package versions used in our run (printed in the first code cell of each notebook): numpy 2.4.6, pandas 2.2.3, scipy 1.16.3, matplotlib 3.10.0, seaborn 0.13.2, scikit-learn 1.6.1, statsmodels 0.15.0.

2. Place `GSE80655_counts.csv` and `GSE80655_metadata.csv` in the same folder as the notebooks.
3. Run all cells from top to bottom, in the order of the parts. 

**Google Colab.** Every notebook runs in its own Colab session, so files must be uploaded per notebook (file panel on the left → Upload). Uploaded files are removed when the session ends.

- **Part 1 + 2:** upload `GSE80655_counts.csv` and `GSE80655_metadata.csv`. After running, download the two prepared files from the `processed/` folder in the file panel (right-click → Download):
  - `GSE80655_log2_tmm_cpm_filtered.csv.gz`
  - `GSE80655_metadata_qc.csv`
- **Part 3 (and 4):** upload these two prepared files. The raw data are not needed.

## Main processing choices

All choices and their justification are documented in the notebooks.

## Reference

Ramaker RC, Bowling KM, Lasseigne BN, *et al.* Post-mortem molecular profiling of three psychiatric disorders. *Genome Medicine* 2017;9:72. https://doi.org/10.1186/s13073-017-0458-5

## Use of AI tools

Claude (Anthropic) was used to review code and text; all analyses were checked and are the responsibility of the authors....
