# Quickstart Guide

> **Goal:** From GFF3 files to a pan-genome matrix and core-gene alignment you can plot or use to infer a tree.

This guide will get you up and running with Roary in under 10 minutes.

## Prerequisites

You'll need:
- Annotated assemblies in **GFF3** format (ideally from [Prokka](https://github.com/tseemann/prokka))
- A Linux or macOS system with sufficient RAM (at least 2GB for small datasets)

## Installation

### Option 1: Conda (Recommended)

```bash
# Create a new environment with Roary and dependencies
conda create -n roary-env roary prokka mafft fasttree prank mcl blast perl-bioperl -c bioconda -c conda-forge

# Activate the environment
conda activate roary-env

# Verify installation
roary -w
```

### Option 2: Docker

```bash
# Pull the Docker image
docker pull sangerpathogens/roary

# Test the installation
docker run --rm -it sangerpathogens/roary roary -w
```

### Option 3: Bioconda (Quick Setup)

```bash
conda config --add channels r
conda config --add channels defaults
conda config --add channels conda-forge
conda config --add channels bioconda
conda install roary
```

## Prepare Your Input Files

Roary requires **GFF3** files (one per isolate). These should be generated from assemblies using Prokka with consistent parameters.

**Example: Annotate with Prokka**
```bash
# Annotate each assembly
prokka --outdir sample1_prokka --prefix sample1 sample1.fasta
prokka --outdir sample2_prokka --prefix sample2 sample2.fasta
# ... etc

# Collect GFF files
mkdir -p data/gff
cp sample*_prokka/*.gff data/gff/
```

## Run Roary

### Minimal Run

The simplest command:

```bash
roary -f results/roary data/gff/*.gff
```

### Recommended Run

For most analyses, we recommend:

```bash
roary -f results/roary -p 8 -e -n -v data/gff/*.gff
```

**Flag explanations:**
- `-f results/roary` — Output directory
- `-p 8` — Use 8 CPU threads (adjust to your system)
- `-e` — Create a **core gene alignment** (required for phylogeny)
- `-n` — Use **MAFFT** for alignment (faster than PRANK)
- `-v` — Verbose output

### Advanced Options

```bash
# Adjust clustering identity threshold and core definition
roary -f results/roary -p 8 -e -n -i 90 -cd 99 data/gff/*.gff
```

**Additional useful flags:**
- `-i 90` — Minimum BLASTP percentage identity (default: 95)
- `-cd 99` — Core definition: % of isolates a gene must appear in (default: 99)
- `-g 50000` — Maximum number of clusters (default: 50000)
- `-iv 1.5` — MCL inflation value (default: 1.5)

## Key Output Files

After running Roary, you'll find these files in `results/roary/`:

| File | Description |
|------|-------------|
| `gene_presence_absence.csv` | Wide table of genes × isolates with annotations |
| `gene_presence_absence.Rtab` | Binary presence/absence matrix (0/1) |
| `core_gene_alignment.aln` | Concatenated alignment of core genes (with `-e`) |
| `summary_statistics.txt` | Counts of core/soft-core/shell/cloud genes |
| `accessory_binary_genes.fa.newick` | Tree based on gene content |
| `pan_genome_reference.fa` | Representative sequences for each gene cluster |
| `number_of_*_genes.Rtab` | Copy number matrices |

## Interpret Results

### Summary Statistics

```bash
cat results/roary/summary_statistics.txt
```

Example output:
```
Core genes (99% <= strains <= 100%):     1234
Soft core genes (95% <= strains < 99%):  567
Shell genes (15% <= strains < 95%):      890
Cloud genes (0% <= strains < 15%):       2345
Total genes (0% <= strains <= 100%):     5036
```

### Gene Presence/Absence Matrix

The CSV file contains:
- Gene names and annotations
- Presence (gene name) or absence (blank) for each isolate
- Functional annotations and metadata

## Visualize Your Results

### Option 1: Phandango (Interactive Web Tool)

1. Go to [phandango.net](https://phandango.net/)
2. Drag and drop:
   - Your phylogenetic tree (`.newick` file or one you create from the alignment)
   - `gene_presence_absence.csv`
3. Explore interactively!

### Option 2: Roary Plots (Python Script)

First, create a tree from the core alignment:

```bash
# Create a tree with FastTree
FastTree -nt results/roary/core_gene_alignment.aln > results/roary/core_tree.newick
```

Then generate plots:

```bash
python /path/to/roary/contrib/roary_plots/roary_plots.py \
    results/roary/core_tree.newick \
    results/roary/gene_presence_absence.csv
```

This creates:
- `pangenome_matrix.png` — Heatmap of gene presence/absence
- `pangenome_pie.png` — Pie chart of gene frequency
- `pangenome_frequency.png` — Distribution of genes by frequency

## Create a Phylogenetic Tree

The core gene alignment can be used to infer a phylogeny:

```bash
# With FastTree (fast, approximate ML)
FastTree -nt results/roary/core_gene_alignment.aln > core_tree.newick

# With IQ-TREE (slower, more accurate)
iqtree -s results/roary/core_gene_alignment.aln -nt AUTO
```

## Next Steps

Now that you have a working pan-genome:

1. **Explore gene categories** — Which genes are core vs. accessory?
2. **Compare trees** — Core gene tree vs. accessory tree vs. SNP tree
3. **Identify unique genes** — What genes are specific to certain lineages/phenotypes?
4. **Run GWAS** — Associate gene presence with traits using tools like [pyseer](https://pyseer.readthedocs.io/)

For more detailed information, see:
- [User Guide](./user-guide.md) — Complete reference
- [Examples](./examples.md) — Real-world analysis patterns
- [Troubleshooting](./troubleshooting.md) — Common issues

## Common Issues

**Problem:** No core alignment produced  
**Solution:** Ensure you used the `-e` flag and have MAFFT or PRANK installed

**Problem:** Too many accessory genes  
**Solution:** Check annotation consistency and assembly quality

**Problem:** Out of memory  
**Solution:** Reduce dataset size, increase system RAM, or analyze by subset

For more help, see [troubleshooting.md](./troubleshooting.md) and [faq.md](./faq.md).
