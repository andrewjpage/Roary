# Reproducibility Guide

Ensuring reproducible pan-genome analyses with Roary.

## Overview

Reproducibility is critical for:
- **Research validity** — Others can verify your results
- **Collaborative work** — Team members get consistent outputs
- **Publication** — Journals increasingly require reproducibility
- **Troubleshooting** — Easier to debug with documented workflows

This guide covers best practices for reproducible Roary analyses.

## Environment Management

### Record Software Versions

**Always document:**
1. Roary version
2. All dependencies
3. Operating system

```bash
# Save environment information
echo "=== Software Versions ===" > environment_info.txt
echo "Date: $(date)" >> environment_info.txt
echo "User: $(whoami)" >> environment_info.txt
echo "Host: $(hostname)" >> environment_info.txt
echo "" >> environment_info.txt

# Roary version
roary -w >> environment_info.txt

# Check dependencies
roary -a >> environment_info.txt 2>&1

# System info
uname -a >> environment_info.txt
```

### Conda Environments (Recommended)

**Advantages:**
- Isolated environment
- Version pinning
- Easy sharing
- Cross-platform

**Create environment:**
```bash
# Create with specific versions
conda create -n roary_v3.13.0 \
    roary=3.13.0 \
    prokka=1.14.6 \
    mafft=7.475 \
    fasttree=2.1.10 \
    -c bioconda -c conda-forge

# Activate
conda activate roary_v3.13.0
```

**Export environment:**
```bash
# Export complete environment
conda env export > environment.yml

# Export without builds (more portable)
conda env export --no-builds > environment_nobuilds.yml

# Export just package list
conda list --export > requirements.txt
```

**Share environment:**
```bash
# Others can recreate exact environment
conda env create -f environment.yml

# Or without builds (more flexible)
conda env create -f environment_nobuilds.yml
```

**Example environment.yml:**
```yaml
name: roary_v3.13.0
channels:
  - conda-forge
  - bioconda
  - defaults
dependencies:
  - roary=3.13.0
  - prokka=1.14.6
  - mafft=7.475
  - fasttree=2.1.10
  - blast=2.10.1
  - mcl=14.137
  - bedtools=2.29.2
  - cd-hit=4.8.1
  - prank=170427
  - parallel=20201122
  - perl-bioperl=1.7.8
```

### Docker Containers (Highly Reproducible)

**Advantages:**
- Complete system isolation
- OS-independent
- Guarantees exact environment
- Easy distribution

**Use official image:**
```bash
# Pull specific version
docker pull sangerpathogens/roary:3.13.0

# Or use latest (less reproducible)
docker pull sangerpathogens/roary:latest
```

**Run with Docker:**
```bash
# Mount current directory
docker run --rm -it \
    -v "$(pwd):/data" \
    -w /data \
    sangerpathogens/roary:3.13.0 \
    roary -f output -p 8 -e -n gff/*.gff
```

**Custom Dockerfile:**
```dockerfile
FROM ubuntu:20.04

# Install dependencies
RUN apt-get update && apt-get install -y \
    roary=3.13.0 \
    prokka=1.14.6 \
    && apt-get clean

# Set working directory
WORKDIR /analysis

# Default command
CMD ["roary", "-h"]
```

**Build and share:**
```bash
# Build image
docker build -t my-roary:1.0 .

# Save image
docker save my-roary:1.0 > my-roary-1.0.tar

# Share tar file or push to registry
docker push myrepo/my-roary:1.0
```

### Singularity (HPC Clusters)

**For cluster environments:**
```bash
# Pull from Docker Hub
singularity pull docker://sangerpathogens/roary:3.13.0

# Run
singularity exec roary_3.13.0.sif \
    roary -f output -p 8 -e -n gff/*.gff
```

## Command Documentation

### Record Exact Commands

**Create a run script:**
```bash
#!/bin/bash
# run_roary.sh
# Date: 2024-01-15
# Author: Your Name
# Purpose: Pan-genome analysis of E. coli outbreak

# Parameters
INPUT_DIR="gff"
OUTPUT_DIR="results/roary_$(date +%Y%m%d)"
THREADS=16
IDENTITY=95
CORE_DEF=99

# Create output directory
mkdir -p "$OUTPUT_DIR"

# Run Roary
roary \
    -f "$OUTPUT_DIR" \
    -p "$THREADS" \
    -e \
    -n \
    -i "$IDENTITY" \
    -cd "$CORE_DEF" \
    -v \
    "$INPUT_DIR"/*.gff \
    2>&1 | tee "$OUTPUT_DIR/roary.log"

# Record completion
echo "Analysis completed: $(date)" >> "$OUTPUT_DIR/run_info.txt"
echo "Exit code: $?" >> "$OUTPUT_DIR/run_info.txt"
```

**Make script executable and run:**
```bash
chmod +x run_roary.sh
./run_roary.sh
```

### Use Configuration Files

**Create config file:**
```bash
# roary_config.txt
# Configuration for Roary analysis

# Input/Output
INPUT_DIR=gff
OUTPUT_DIR=results/roary_20240115

# Computational
THREADS=16

# Clustering parameters
IDENTITY=95
CORE_DEF=99
MCL_INFLATION=1.5

# Alignment
CREATE_ALIGNMENT=true
USE_MAFFT=true

# Other
VERBOSE=true
KEEP_FILES=false
```

**Read in script:**
```bash
#!/bin/bash
source roary_config.txt

roary \
    -f "$OUTPUT_DIR" \
    -p "$THREADS" \
    -i "$IDENTITY" \
    -cd "$CORE_DEF" \
    -iv "$MCL_INFLATION" \
    ${CREATE_ALIGNMENT:+"-e"} \
    ${USE_MAFFT:+"-n"} \
    ${VERBOSE:+"-v"} \
    "$INPUT_DIR"/*.gff
```

## Input File Management

### Document Input Files

**Create manifest:**
```bash
# Generate input file list with checksums
find gff -name "*.gff" -type f | sort > file_list.txt

# Add MD5 checksums
md5sum gff/*.gff > file_checksums.md5

# Create detailed manifest
echo "sample_id,file_path,md5,file_size,n_genes" > manifest.csv
for gff in gff/*.gff; do
    sample=$(basename "$gff" .gff)
    md5=$(md5sum "$gff" | cut -d' ' -f1)
    size=$(stat -f%z "$gff" 2>/dev/null || stat -c%s "$gff")
    genes=$(grep -c "CDS" "$gff")
    echo "$sample,$gff,$md5,$size,$genes" >> manifest.csv
done
```

### Version Control for Inputs

**Use Git (for small GFF files):**
```bash
git init
git add gff/*.gff
git commit -m "Initial input GFFs for analysis"
git tag v1.0-inputs
```

**Archive inputs:**
```bash
# Create timestamped archive
tar -czf inputs_$(date +%Y%m%d).tar.gz gff/
md5sum inputs_*.tar.gz > inputs_archive.md5
```

## Random Seeds and Determinism

### Roary Determinism

Roary should be deterministic given:
- Same inputs (identical GFF files)
- Same version
- Same parameters
- Same sort order (locale)

**Ensure consistent locale:**
```bash
export LC_ALL=C
export LANG=C
```

### Document Random Processes

If using tools with random components:
```bash
# Set seed for MCL (if applicable)
# Document any stochastic steps

# For downstream analysis with random sampling:
Rscript -e "set.seed(12345); your_analysis()"
python -c "import random; random.seed(12345); your_analysis()"
```

## Output Archiving

### What to Archive

**Essential outputs:**
- `gene_presence_absence.csv`
- `gene_presence_absence.Rtab`
- `summary_statistics.txt`
- `core_gene_alignment.aln` (if created)
- `pan_genome_reference.fa`

**Metadata and logs:**
- Command scripts
- Environment files
- Run logs
- Input manifest
- Configuration files

**Optional (large):**
- Intermediate files (if `-z` used)
- BLAST results
- Individual gene FASTAs

### Create Archive

```bash
#!/bin/bash
# archive_results.sh

PROJECT="roary_analysis_20240115"
ARCHIVE_NAME="${PROJECT}_archive_$(date +%Y%m%d).tar.gz"

# Create archive directory
mkdir -p archive

# Copy essential files
mkdir -p "archive/${PROJECT}"
cp -r results/roary/*.csv "archive/${PROJECT}/"
cp -r results/roary/*.Rtab "archive/${PROJECT}/"
cp results/roary/summary_statistics.txt "archive/${PROJECT}/"
cp results/roary/core_gene_alignment.aln "archive/${PROJECT}/"
cp results/roary/pan_genome_reference.fa "archive/${PROJECT}/"

# Copy metadata
cp environment.yml "archive/${PROJECT}/"
cp run_roary.sh "archive/${PROJECT}/"
cp manifest.csv "archive/${PROJECT}/"
cp roary.log "archive/${PROJECT}/"

# Create README
cat > "archive/${PROJECT}/README.txt" <<EOF
Roary Pan-Genome Analysis Archive
==================================

Analysis Date: $(date)
Project: $PROJECT

Contents:
- gene_presence_absence.csv - Main results
- gene_presence_absence.Rtab - Binary matrix
- summary_statistics.txt - Core/accessory counts
- core_gene_alignment.aln - Core gene alignment
- pan_genome_reference.fa - Representative sequences
- environment.yml - Conda environment
- run_roary.sh - Analysis script
- manifest.csv - Input file list
- roary.log - Run log

To reproduce:
1. Recreate environment: conda env create -f environment.yml
2. Run script: bash run_roary.sh

Contact: your.email@example.com
EOF

# Create compressed archive
tar -czf "$ARCHIVE_NAME" -C archive .

# Generate checksum
md5sum "$ARCHIVE_NAME" > "${ARCHIVE_NAME}.md5"

echo "Archive created: $ARCHIVE_NAME"
echo "Size: $(du -h $ARCHIVE_NAME | cut -f1)"
```

## Workflow Management

### Snakemake (Recommended)

**Example Snakefile:**
```python
# Snakefile for Roary analysis

SAMPLES = ["sample1", "sample2", "sample3"]

rule all:
    input:
        "results/roary/gene_presence_absence.csv",
        "results/roary/core_tree.newick"

rule annotate:
    input:
        fasta="assemblies/{sample}.fasta"
    output:
        gff="gff/{sample}/{sample}.gff"
    conda:
        "envs/prokka.yml"
    threads: 4
    shell:
        "prokka --outdir gff/{wildcards.sample} "
        "--prefix {wildcards.sample} --cpus {threads} {input.fasta}"

rule roary:
    input:
        gffs=expand("gff/{sample}/{sample}.gff", sample=SAMPLES)
    output:
        csv="results/roary/gene_presence_absence.csv",
        aln="results/roary/core_gene_alignment.aln"
    conda:
        "envs/roary.yml"
    threads: 16
    log:
        "logs/roary.log"
    shell:
        "roary -f results/roary -p {threads} -e -n -v {input.gffs} 2>&1 | tee {log}"

rule tree:
    input:
        aln="results/roary/core_gene_alignment.aln"
    output:
        tree="results/roary/core_tree.newick"
    conda:
        "envs/fasttree.yml"
    log:
        "logs/fasttree.log"
    shell:
        "FastTree -nt {input.aln} > {output.tree} 2> {log}"
```

**Run Snakemake:**
```bash
# Dry run
snakemake -n

# Run with 16 cores
snakemake --cores 16 --use-conda

# Generate workflow diagram
snakemake --dag | dot -Tpng > workflow.png
```

### Nextflow

**Example pipeline:**
```groovy
// main.nf

params.gff_dir = "gff"
params.outdir = "results"
params.threads = 16

process roary {
    publishDir params.outdir, mode: 'copy'
    
    input:
    path gff_files
    
    output:
    path "roary/*"
    
    script:
    """
    roary -f roary -p ${params.threads} -e -n -v ${gff_files}
    """
}

workflow {
    gff_ch = Channel.fromPath("${params.gff_dir}/*.gff")
    roary(gff_ch.collect())
}
```

## Data Deposition

### Prepare for Publication

**Deposit to repositories:**

1. **Raw reads:** SRA/ENA
2. **Assemblies:** GenBank/RefSeq
3. **Pan-genome data:** FigShare, Zenodo, Dryad

**Example Zenodo upload:**
```bash
# Create archive
tar -czf roary_supplementary_data.tar.gz \
    gene_presence_absence.csv \
    summary_statistics.txt \
    environment.yml \
    run_script.sh

# Upload to Zenodo via web interface or API
# Get DOI
# Cite in paper
```

### Supplementary Materials

Include in paper supplements:
- Command used
- Parameter settings
- Software versions (from `roary -a`)
- Input file manifest
- Link to archived data

**Example methods section:**
```
Pan-genome analysis was performed using Roary v3.13.0 [citation] with default 
parameters except for core gene alignment generation (-e flag) and MAFFT 
alignment (-n flag). The analysis used 16 CPU threads (-p 16), BLASTP identity 
threshold of 95% (-i 95), and core definition of 99% (-cd 99). The complete 
command and environment specification are available at [DOI/URL].
```

## Validation and Testing

### Test Reproducibility

**Run twice, compare outputs:**
```bash
# Run 1
roary -f run1 -p 16 -e -n gff/*.gff

# Run 2
roary -f run2 -p 16 -e -n gff/*.gff

# Compare
diff run1/gene_presence_absence.csv run2/gene_presence_absence.csv
diff run1/summary_statistics.txt run2/summary_statistics.txt
```

**Should be identical** (assuming deterministic tools).

### Share Analysis Notebooks

**Jupyter/RMarkdown for downstream analysis:**
```python
# analysis.ipynb

import pandas as pd
import matplotlib.pyplot as plt

# Load results
df = pd.read_csv('gene_presence_absence.csv')

# Analyze
# ... reproducible analysis code ...

# All parameters documented in notebook
```

## Best Practices Checklist

- [ ] Document software versions
- [ ] Export Conda environment or use Docker
- [ ] Save exact command(s) in script
- [ ] Record input file list with checksums
- [ ] Log all output messages
- [ ] Archive results with metadata
- [ ] Test reproducibility on subset
- [ ] Share code/environment publicly
- [ ] Cite all tools used
- [ ] Deposit data in repositories

## See Also

- [Work Instruction](./work-instruction.md) — Production SOP
- [User Guide](./user-guide.md) — Complete reference
- [Performance](./performance.md) — Optimization
- [Citation](./citation.md) — How to cite
