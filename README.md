# ITCR 2025 ITN Activity - Acute Myeloid Leukemia RNA-seq Analysis

This repository contains a bioinformatics analysis workflow for exploring acute myeloid leukemia (AML) RNA-sequencing data. The analysis creates clustered heatmaps to visualize gene expression patterns in AML samples with different genetic mutations and treatments.

## Overview

This analysis uses the [SRP070849 dataset](https://www.refine.bio/experiments/SRP070849) from [Shih et al., 2017](https://pubmed.ncbi.nlm.nih.gov/28193779/) containing RNA-sequencing results from 19 AML model mice samples. The data includes samples with different genetic mutations (IDH2, TET2, WT) under various treatment conditions.

## Quick Start

Run the complete analysis pipeline with:

```bash
bash run_analysis.sh
```

Or run individual steps:

```bash
# Download data
python3 00-download-data.py

# Generate analysis report and heatmap
Rscript -e "rmarkdown::render('01-heatmap.Rmd', clean = TRUE)"
```

## Requirements

### Software Dependencies

- **Python 3.x** with pip
- **R 4.0.2** or later
- **Docker** (optional, for containerized execution)

### Python Packages

- `pyrefinebio` - For downloading processed datasets from refine.bio

Install with:
```bash
pip3 install pyrefinebio
```

### R Packages

The analysis uses the following R packages (managed via renv):

**Core Analysis:**
- `pheatmap` - Clustering and heatmap visualization
- `dplyr` - Data manipulation
- `readr` - Reading TSV files
- `magrittr` - Pipe operators
- `tibble` - Modern data frames

**Report Generation:**
- `rmarkdown` - R Markdown document rendering  
- `knitr` - Dynamic report generation

**Supporting Packages:**
- `RColorBrewer`, `colorspace` - Color palettes
- `ggplot2` dependencies (`gtable`, `scales`, `farver`, `labeling`, `munsell`, `viridisLite`)
- Various tidyverse dependencies

### Package Installation

**Option 1: Using renv (Recommended)**
```bash
# R will automatically prompt to install renv if needed
Rscript -e "renv::restore()"
```

**Option 2: Manual Installation**
```bash
Rscript -e "install.packages(c('pheatmap', 'dplyr', 'readr', 'magrittr', 'tibble', 'rmarkdown', 'knitr'))"
```

## Docker Usage

Build and run with Docker:

```bash
# Build the container
docker build -t aml-analysis docker/

# Run the container
docker run -it --rm -v $(pwd):/home/rstudio/work aml-analysis
```

The Docker image is based on `rocker/tidyverse:4.0.2` and includes all necessary dependencies.

## Analysis Workflow

1. **Data Download** (`00-download-data.py`)
   - Downloads SRP070849 dataset from refine.bio
   - Extracts to `data/SRP070849/` directory
   - Creates expression matrix and metadata files

2. **Heatmap Analysis** (`01-heatmap.Rmd`)
   - Reads gene expression data and sample metadata
   - Filters for high-variance genes (top 25%)
   - Creates annotated clustered heatmap
   - Saves results and visualizations

## Output Files

- `results/top_90_var_genes.tsv` - High-variance genes used for clustering
- `plots/aml_heatmap.png` - Annotated heatmap visualization  
- `01-heatmap.nb.html` - Complete analysis report

## Data Description

The dataset contains 19 AML samples with:
- **Genetic mutations:** IDH2, TET2, or wild-type (WT)
- **Treatments:** Vehicle control, AG-221 (IDH2 inhibitor), or 5-Azacytidine (hypomethylating agent)

## License

Data licensing information is available in `data/LICENSE.TXT`.
