# Single-cell RNA-seq reanalysis: Kang et al. 2018 (IFN-β stimulated PBMCs)

Reproducing the main findings of Kang et al., multiplexed droplet single-cell RNA-sequencing
using natural genetic variation, Nature Biotechnology 36:89–94 (2018)

## Goals
Reproduce:
- **Figure 3a**: cell populations in control vs IFN-β-stimulated PBMCs
- **Figure 3b**: cell-type-specific IFN-β response genes per donor
- **Figure 3d**: cell type proportions per donor and condition

## The experiment (short)
PBMCs from 8 lupus patients were split in two; one half was treated with IFN-β for 6 hours.
Cells from all 8 donors were pooled into one 10x run per condition, and each cell was assigned
to its donor from genetic variants (demuxlet), which also flags most doublets.

## Data
GEO accession **GSE96583**, batch 2 only. Download into `data/` (not tracked by Git):
| File | Contents |
| `GSE96583_RAW.tar` → `GSM2560248_2.1.mtx.gz`, `GSM2560248_barcodes.tsv.gz` | Control counts + barcodes (14,619 cells) |
| `GSE96583_RAW.tar` → `GSM2560249_2.2.mtx.gz`, `GSM2560249_barcodes.tsv.gz` | IFN-β counts + barcodes (14,446 cells) |
| `GSE96583_batch2.genes.tsv.gz` | Gene list (Ensembl ID + symbol), 35,635 genes |
| `GSE96583_batch2.total.tsne.df.tsv.gz` | Per-cell metadata: donor, condition, doublet flag, authors' cell type |

## Environment
```bash
conda env create -f environment.yml
conda activate scrna
pre-commit install
```
`environment.lock.yml` records the exact versions used (Windows).

## How to run
Run the notebooks in order (each reads the previous one's output from `data/`):
1. `02_load_kang.ipynb`: build one AnnData from raw files → `kang_batch2_combined.h5ad`
2. `03_qc.ipynb`: QC filtering → `kang_batch2_qc.h5ad`
3. *(week 2+: normalisation, clustering, annotation, differential expression)*

## Differences from the paper (so far)
- **QC thresholds:** the paper states none beyond demuxlet; mine are listed above.
- **Mitochondrial QC impossible:** MT counts are all zero in the deposited data.
- **Singlet count:** metadata has 24,679 singlets vs 24,305 reported in the paper.
- **Cell type labelling (planned):** the authors transferred labels from the pbmc3k dataset by correlation; I plan to cluster and annotate from scratch.
- **Fold-change cutoff:** inconsistent in the paper (text logFC > 2, Figure 3b legend |logFC| > 1).

## Reproducibility
- Random seed: 0 (set at the top of every notebook)
- Package versions: see `environment.lock.yml`
- Pre-commit hooks strip notebook outputs and block large files

## Project structure
```
data/        downloaded and intermediate files (not tracked)
notebooks/   analysis notebooks, run in order
figures/     exported figures
```
