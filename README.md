# scRNAseq-system-immunology-demo-2026100041

## Project overview

This repository contains R scripts for a basic scRNA-seq analysis workflow using Seurat.

The project is designed for medical omics and systems immunology research, especially for immune cell heterogeneity analysis, quality control, clustering and marker gene visualization.

## Author

- Name: 杨佳欣
- Student ID: 2026100041
- Course assignment: 作业_04

## Research field

Medical omics and systems immunology.

## Analysis workflow

This demo contains two R scripts:

1. `01_create_seurat_object.R`
   Load 10X Genomics scRNA-seq data and create a Seurat object.

2. `02_qc_cluster_marker.R`
   Perform quality control, normalization, dimensional reduction, clustering, UMAP visualization, marker gene analysis and immune marker visualization.

## Directory structure

```text
scRNAseq-system-immunology-demo-2026100041/
│
├── README.md
├── .gitignore
│
├── scripts/
│   ├── 01_create_seurat_object.R
│   └── 02_qc_cluster_marker.R
│
├── data/
│   ├── raw/
│   └── metadata/
│
├── results/
│   ├── objects/
│   └── tables/
│
├── figures/
│   └── figure1/
│
└── docs/
    └── analysis_notes.md
```

## Input data

The expected input data are 10X Genomics formatted files stored locally in:

```text
data/raw/filtered_feature_bc_matrix/
```

This folder usually contains:

```text
barcodes.tsv.gz
features.tsv.gz
matrix.mtx.gz
```

## Running order

```bash
Rscript scripts/01_create_seurat_object.R
Rscript scripts/02_qc_cluster_marker.R
```

## Output files

Main output files include:

```text
results/objects/01_raw_seurat_object.rds
results/objects/02_processed_seurat_object.rds
results/tables/cluster_markers.csv
figures/figure1/QC_violin_before_filtering.pdf
figures/figure1/UMAP_clusters.pdf
figures/figure1/marker_dotplot.pdf
figures/figure1/featureplot_marker_genes.pdf
```

## Notes

Large sequencing data and large Seurat objects are not uploaded to GitHub.

This repository is used to store code, documentation and small result files only.

## Version history

| Version | Branch | Date | Notes |
| --- | --- | --- | --- |
| v1.0 | `main` | 2026-12-21 | Initial workflow: Seurat object creation, QC, clustering, marker analysis |
| v1.1 | `revision_1` → `main` (Pull Request #1) | 2026-12-21 | QC threshold tightened: `percent.mt < 15` → `percent.mt < 10` |

## Branch conventions

- `main`: keeps the stable, reproducible version only.
- `revision_1`: revision branch used for parameter adjustment, reviewed and merged into `main` through Pull Request #1.

## Git workflow used in this project

```bash
git status
git add .
git commit -m "Tighten mitochondrial filtering threshold to 10% in QC script"
git push

git checkout -b revision_1
git push -u origin revision_1
# then open a Pull Request on GitHub and merge it into main
```

Commit messages in this repository follow the pattern "Verb + object + context", for example:

```text
Initial commit for scRNA-seq analysis workflow
Update mitochondrial filtering threshold in scRNA-seq QC script
```
