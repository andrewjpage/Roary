# User Guide

A comprehensive reference for using Roary in daily workflows.

## Overview

Roary builds a pan-genome from annotated assemblies, clustering orthologous genes and splitting **core** vs **accessory** genomes. It is fast enough for thousands of isolates on commodity hardware, while preserving accuracy.

### What is a Pan-Genome?

The pan-genome is the complete set of genes found across a group of related organisms:
- **Core genes** — Present in (nearly) all isolates
- **Soft-core genes** — Present in 95-99% of isolates
- **Shell genes** — Present in 15-95% of isolates  
- **Cloud genes** — Rare, present in <15% of isolates

### Key Features

- Fast processing: thousands of samples on desktop hardware
- Accurate clustering with BLASTP and MCL
- Multiple output formats for downstream analysis
- Optional core gene alignment for phylogenetics
- Integration with visualization tools (Phandango, custom plots)

## Installation

### Conda (Recommended)

```bash
conda create -n roary-env roary prokka mafft fasttree prank mcl blast perl-bioperl -c bioconda -c conda-forge
conda activate roary-env
```

### Docker/Singularity

**Docker:**
```bash
docker pull sangerpathogens/roary
docker run --rm -it -v "$PWD":/data sangerpathogens/roary roary -h
```

**Singularity:**
```bash
singularity pull docker://sangerpathogens/roary
singularity exec roary_latest.sif roary -h
```

### From Source (Advanced)

Requirements:
- Perl 5.14+
- BioPerl
- bedtools, cd-hit, BLAST+, MCL, GNU parallel, PRANK, MAFFT, FastTree

```bash
# Clone repository
git clone https://github.com/sanger-pathogens/Roary.git
cd Roary

# Install Perl dependencies
cpanm --installdeps .

# Add to PATH
export PATH=$PATH:$(pwd)/bin
export PERL5LIB=$PERL5LIB:$(pwd)/lib
```

## Input Requirements

### GFF3 Files

Roary requires **one GFF3 file per isolate**, ideally produced by [Prokka](https://github.com/tseemann/prokka).

**Critical requirements:**
- Use the **same annotation tool and version** for all samples
- Use the **same reference database** for annotation
- Ensure **consistent parameter settings** across all annotations

**Example annotation workflow:**
```bash
# Use consistent Prokka parameters
for assembly in *.fasta; do
    name=$(basename "$assembly" .fasta)
    prokka --outdir "${name}_prokka" \
           --prefix "$name" \
           --cpus 8 \
           --genus Escherichia \
           --species coli \
           "$assembly"
done
```

### Quality Control

Before running Roary, ensure assemblies meet quality standards:
- **N50 > 20kb** (species-dependent)
- **Total length** close to expected genome size
- **Low contamination** (checkM or similar)
- **Not too fragmented** (<500 contigs for most bacteria)

Poor assemblies inflate accessory gene counts and reduce core size.

## Command-Line Reference

### Basic Syntax

```bash
roary [options] *.gff
```

### Essential Options

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-f` | STR | `.` | Output directory |
| `-p` | INT | 1 | Number of threads |
| `-e` | BOOL | off | Create multiFASTA alignment of core genes |
| `-n` | BOOL | off | Use MAFFT for alignment (faster, use with `-e`) |
| `-v` | BOOL | off | Verbose output to STDOUT |
| `-w` | BOOL | off | Print version and exit |

### Clustering Parameters

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-i` | INT | 95 | Minimum percentage identity for BLASTP |
| `-cd` | FLOAT | 99 | Percentage of isolates for core definition |
| `-g` | INT | 50000 | Maximum number of clusters |
| `-s` | BOOL | off | Don't split paralogs |
| `-ap` | BOOL | off | Allow paralogs in core alignment |
| `-iv` | STR | 1.5 | MCL inflation value |

### Alignment Options

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-e` | BOOL | off | Create core gene alignment with PRANK |
| `-n` | BOOL | off | Use MAFFT instead of PRANK (faster) |
| `-t` | INT | 11 | Translation table (genetic code) |

### Output Options

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-o` | STR | `clustered_proteins` | Clusters output filename |
| `-f` | STR | `.` | Output directory |
| `-r` | BOOL | off | Create R plots (requires R + ggplot2) |
| `-z` | BOOL | off | Don't delete intermediate files |
| `-y` | BOOL | off | Add gene inference info (can't use with `-e`) |

### Quality Control

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-qc` | BOOL | off | Generate QC report with Kraken |
| `-k` | STR | — | Path to Kraken database (use with `-qc`) |

### External Tool Paths

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-b` | STR | `blastp` | BLASTP executable |
| `-c` | STR | `mcl` | MCL executable |
| `-d` | STR | `mcxdeblast` | mcxdeblast executable |
| `-m` | STR | `makeblastdb` | makeblastdb executable |

### Utility Flags

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-a` | BOOL | off | Check dependencies and print versions |
| `-h` | BOOL | off | Display help message |

## Common Workflows

### A. Standard Analysis (Small to Medium Dataset)

```bash
roary -f results/roary -p 16 -e -n -v data/gff/*.gff
```

**Use case:** 10-500 isolates, need core alignment for phylogeny

### B. Large Dataset (1000+ isolates)

```bash
roary -f results/roary_large -p 32 -v data/gff/*.gff
```

**Use case:** Many isolates, skip alignment (do separately if needed)

**Tips for large datasets:**
- Omit `-e` initially (alignment is slow)
- Use maximum threads available
- Ensure adequate /tmp space and RAM
- Consider analyzing by lineage/clade, then merging

### C. Relaxed Clustering

```bash
roary -f results/roary_90id -p 16 -e -n -i 90 -cd 95 data/gff/*.gff
```

**Use case:** Diverse species/genus, want broader gene families

**Parameters:**
- `-i 90` — Lower identity threshold (more permissive clustering)
- `-cd 95` — Softer core definition

### D. Strict Core Definition

```bash
roary -f results/roary_strict -p 16 -e -n -cd 100 data/gff/*.gff
```

**Use case:** Define "true" core genes present in 100% of isolates

### E. Keep Intermediate Files (Debugging)

```bash
roary -f results/roary_debug -p 8 -e -n -z -v data/gff/*.gff
```

**Use case:** Troubleshooting, understanding pipeline steps

## Output Files

### Primary Outputs

#### `gene_presence_absence.csv`

The main output — a wide table with:
- **Rows:** Gene clusters
- **Columns:** Metadata + one column per isolate
- **Cells:** Gene IDs if present, empty if absent

**Columns include:**
- `Gene` — Unique cluster name
- `Non-unique Gene name` — Common annotation
- `Annotation` — Functional description
- `No. isolates` — How many isolates have this gene
- `No. sequences` — Total sequences (may exceed isolates if paralogs)
- `Avg sequences per isolate` — Paralog indicator
- `Genome Fragment` — Contig/location info
- `Order within Fragment` — Position on contig
- `Accessory Fragment` — Graph-based ordering
- `Accessory Order with Fragment` — Position in accessory genome
- `QC` — Quality control flags (if `-qc` used)
- `Min group size nuc` — Smallest gene length
- `Max group size nuc` — Largest gene length
- `Avg group size nuc` — Mean gene length

#### `gene_presence_absence.Rtab`

Binary matrix (tab-separated):
- **Rows:** Gene clusters
- **Columns:** Isolate names
- **Cells:** `1` (present) or `0` (absent)

**Use for:**
- Quick presence/absence queries
- Import to R/Python for statistical analysis
- GWAS input (pyseer, treeWAS)
- Pan-genome curves

#### `summary_statistics.txt`

High-level statistics:
```
Core genes (99% <= strains <= 100%):     1500
Soft core genes (95% <= strains < 99%):  300
Shell genes (15% <= strains < 95%):      1200
Cloud genes (0% <= strains < 15%):       3000
Total genes (0% <= strains <= 100%):     6000
```

#### `core_gene_alignment.aln`

Concatenated alignment of core genes (if `-e` used). Format: FASTA

**Use for:**
- Phylogenetic inference (FastTree, IQ-TREE, RAxML)
- SNP analysis
- Recombination detection

### Additional Outputs

| File | Description |
|------|-------------|
| `pan_genome_reference.fa` | Representative sequence for each gene cluster |
| `clustered_proteins` | MCL clustering output |
| `blast_identity_frequency.Rtab` | Distribution of BLAST identities |
| `number_of_conserved_genes.Rtab` | Gene copy numbers |
| `number_of_genes_in_pan_genome.Rtab` | Cumulative pan-genome size |
| `number_of_new_genes.Rtab` | New genes per isolate added |
| `number_of_unique_genes.Rtab` | Isolate-specific genes |
| `accessory_binary_genes.fa.newick` | Tree from gene content |
| `accessory.header.embl` | Accessory graph header |
| `accessory.tab` | Accessory graph edge list |
| `core_accessory.header.embl` | Combined graph header |
| `core_accessory.tab` | Combined graph edge list |
| `gene_presence_absence.Rtab.phylip` | Phylip format presence/absence |

### Graph Files (`.dot` format)

If graph outputs are produced, visualize with Graphviz:
```bash
dot -Tpng core_accessory_graph.dot > graph.png
```

## Interpreting Results

### Core vs. Accessory

**Core genome:**
- Housekeeping genes
- Essential cellular functions
- Often used for species/strain identification
- Basis for phylogenetic trees

**Accessory genome:**
- Niche adaptation
- Virulence factors
- Antibiotic resistance
- Mobile genetic elements
- Horizontal gene transfer

### Pan-Genome Openness

Calculate from `number_of_genes_in_pan_genome.Rtab`:

**Open pan-genome:** New genes continue to be discovered  
**Closed pan-genome:** Few new genes with additional isolates

Use rarefaction curves in R:
```R
library(ggplot2)
data <- read.table("number_of_genes_in_pan_genome.Rtab", header=TRUE)
# Plot columns 1 (core) and last (total)
```

### Accessory Tree vs. Core Tree

- **Core tree** — Vertical inheritance, clonal evolution
- **Accessory tree** — Horizontal transfer, gene gain/loss

**Discordance** between trees indicates recombination or HGT events.

## Best Practices

### 1. Consistent Annotation

**Critical:** Use identical annotation pipelines for all samples.

```bash
# Same Prokka version, same database
prokka --version  # Record this!

for asm in *.fasta; do
    prokka --outdir $(basename $asm .fasta)_prokka \
           --prefix $(basename $asm .fasta) \
           --cpus 8 \
           --kingdom Bacteria \
           --genus Salmonella \
           $asm
done
```

### 2. Assembly Quality Control

Remove poor assemblies **before** Roary:
- High fragmentation (many contigs)
- Contamination
- Incomplete genomes
- Abnormal genome size

### 3. Choose Appropriate Thresholds

| Scenario | `-i` | `-cd` | Rationale |
|----------|------|-------|-----------|
| Within-species, clonal | 95 | 99 | Default, strict clustering |
| Within-species, diverse | 90 | 95 | More permissive |
| Multi-species/genus | 85-90 | 90 | Broad gene families |
| Strict core only | 95 | 100 | True universal genes |

### 4. Document Your Workflow

Record:
- Roary version (`roary -w`)
- All flags used
- Dependency versions (`roary -a`)
- Input file list
- Date and compute environment

### 5. Validate Results

Sanity checks:
- Core size reasonable for species (e.g., 1000-2000 for *E. coli*)
- Pan-genome size scales logically with sample count
- Accessory tree roughly matches known phylogeny
- Gene annotations make biological sense

## Post-Processing

### Query Specific Genes

```bash
# Find which isolates have a specific gene
grep "geneX" results/roary/gene_presence_absence.csv

# Extract all core genes
awk -F',' '$4 >= 0.99*NR' results/roary/gene_presence_absence.csv
```

### Extract Unique Genes

```bash
# Query pan-genome for isolate-specific genes
roary-query_pan_genome -a gene_presence_absence.csv -g isolate_name
```

### Reorder Spreadsheet

```bash
# Reorder columns by phylogeny
roary-pan_genome_reorder_spreadsheet \
    tree.newick \
    gene_presence_absence.csv > gene_presence_absence_ordered.csv
```

### Create Plots

```bash
# R plots (if R and ggplot2 installed)
roary -r -f results/roary data/gff/*.gff

# Python plots
python roary_plots.py tree.newick gene_presence_absence.csv
```

## Integration with Other Tools

### Prokka (Annotation)

```bash
prokka --outdir sample1 --prefix sample1 --cpus 8 sample1.fasta
roary -f results/roary sample*/*.gff
```

### FastTree (Phylogeny)

```bash
roary -e -n -f results/roary data/gff/*.gff
FastTree -nt results/roary/core_gene_alignment.aln > core_tree.newick
```

### Phandango (Visualization)

1. Upload tree (`.newick`)
2. Upload `gene_presence_absence.csv`
3. Explore interactively at [phandango.net](https://phandango.net/)

### pyseer (GWAS)

```bash
# Convert Rtab to pyseer format
pyseer --phenotypes traits.txt \
       --pres gene_presence_absence.Rtab \
       --tree core_tree.newick \
       --output gwas_results.txt
```

### Gubbins (Recombination)

```bash
# Remove recombination from core alignment
run_gubbins.py results/roary/core_gene_alignment.aln
```

## Troubleshooting

See [troubleshooting.md](./troubleshooting.md) for detailed solutions to common problems.

**Quick fixes:**

| Problem | Solution |
|---------|----------|
| No core alignment | Add `-e` flag, install MAFFT/PRANK |
| Too many accessory genes | Check annotation consistency |
| Very small core | Relax `-i` to 90, check `-cd` |
| Out of memory | Reduce dataset or increase RAM |
| Slow performance | Increase `-p`, use `-n` with `-e` |

## Examples

See [examples.md](./examples.md) for real-world use cases including:
- Species delineation by accessory genome
- Outbreak investigation
- Gene-phenotype association (GWAS)
- Pan-genome openness analysis

## Further Reading

- [Work Instruction](./work-instruction.md) — Production SOP
- [Performance Guide](./performance.md) — Tuning for large datasets
- [Reproducibility Guide](./reproducibility.md) — Ensuring reproducible results
- [Development Guide](./development-guide.md) — Contributing to Roary
