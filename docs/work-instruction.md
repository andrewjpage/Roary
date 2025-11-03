# Work Instruction: Roary Pan-Genome Analysis

> **Purpose:** Standard Operating Procedure (SOP) for reproducible pan-genome analysis using Roary in production environments.

**Document Version:** 1.0  
**Last Updated:** 2025  
**Audience:** Bioinformatics operators, lab technicians, research staff

## Scope

This SOP covers the complete workflow from raw genome data to validated pan-genome outputs and visualizations using Roary.

## Prerequisites

### Environment

- Linux or macOS system with:
  - Minimum 8 GB RAM (16+ GB recommended)
  - Minimum 50 GB free disk space
  - Multi-core processor (8+ cores recommended)

### Software Requirements

- Roary (v3.13.0 or later)
- Prokka (v1.14.0 or later)
- MAFFT (v7.407 or later)
- FastTree (v2.1.10 or later)
- Python 3 (for visualization)
- R with ggplot2 (optional, for plots)

**Installation validation:**
```bash
roary -a  # Check dependencies and versions
```

### Access Requirements

- Read access to genome assembly files
- Write access to project directories
- Compute cluster access (for large datasets)

## Terminology

| Term | Definition |
|------|------------|
| **Core genes** | Genes present in ≥99% of isolates |
| **Accessory genes** | Genes present in <99% of isolates |
| **Pan-genome** | Complete set of genes across all isolates |
| **GFF3** | General Feature Format version 3 (annotation file) |

## Procedure

### Step 1: Project Setup

**1.1 Create Project Directory Structure**

```bash
# Define project name with date
PROJECT_NAME="roary_analysis_$(date +%Y%m%d)"

# Create directory structure
mkdir -p ${PROJECT_NAME}/{raw_data,assemblies,gff,outputs,logs,reports,plots,metadata}

# Navigate to project directory
cd ${PROJECT_NAME}
```

**Directory structure:**
```
roary_analysis_YYYYMMDD/
├── raw_data/          # Raw sequence reads (if applicable)
├── assemblies/        # Assembled genomes (FASTA)
├── gff/              # Annotated genomes (GFF3)
├── outputs/          # Roary output files
├── logs/             # Process logs
├── reports/          # QC and summary reports
├── plots/            # Visualization outputs
└── metadata/         # Sample metadata and manifests
```

**1.2 Document Sample Metadata**

Create `metadata/sample_manifest.csv`:
```csv
sample_id,assembly_file,isolation_date,source,notes
sample001,sample001.fasta,2024-01-15,clinical,Good quality
sample002,sample002.fasta,2024-01-16,environmental,Pass QC
```

**1.3 Record Environment Details**

```bash
# Save environment information
echo "Project: ${PROJECT_NAME}" > metadata/run_info.txt
echo "Date: $(date)" >> metadata/run_info.txt
echo "User: $(whoami)" >> metadata/run_info.txt
echo "Host: $(hostname)" >> metadata/run_info.txt
echo "" >> metadata/run_info.txt

# Record software versions
roary -w >> metadata/run_info.txt
prokka --version 2>> metadata/run_info.txt
mafft --version 2>> metadata/run_info.txt
```

### Step 2: Assembly Quality Control

**2.1 Check Assembly Statistics**

For each assembly, evaluate:
- Total length (should match expected genome size ±10%)
- N50 (species-dependent, typically >20 kb)
- Number of contigs (typically <500 for good assemblies)
- Completeness (use CheckM, BUSCO, or similar)

```bash
# Example using assembly-stats (if available)
for asm in assemblies/*.fasta; do
    assembly-stats "$asm" >> reports/assembly_qc.txt
done
```

**2.2 Document QC Pass/Fail**

Update `metadata/sample_manifest.csv` with QC status:
```csv
sample_id,assembly_file,qc_status,n50,num_contigs
sample001,sample001.fasta,PASS,45000,120
sample002,sample002.fasta,PASS,52000,98
sample003,sample003.fasta,FAIL,8000,850
```

**2.3 Exclude Failed Samples**

Move failed assemblies to a separate directory:
```bash
mkdir -p assemblies/failed
# Move samples that failed QC
```

**Expected outcome:** Only high-quality assemblies proceed to annotation.

### Step 3: Genome Annotation with Prokka

**3.1 Configure Annotation Parameters**

Define consistent parameters for all samples:

```bash
# Set parameters (adjust for your organism)
GENUS="Escherichia"
SPECIES="coli"
KINGDOM="Bacteria"
THREADS=8
```

**3.2 Annotate All Assemblies**

```bash
# Annotate each assembly with identical parameters
for assembly in assemblies/*.fasta; do
    sample=$(basename "$assembly" .fasta)
    
    prokka \
        --outdir "gff/${sample}" \
        --prefix "${sample}" \
        --genus "${GENUS}" \
        --species "${SPECIES}" \
        --kingdom "${KINGDOM}" \
        --cpus "${THREADS}" \
        --force \
        "$assembly" \
        2>&1 | tee "logs/prokka_${sample}.log"
done
```

**3.3 Verify Annotation Outputs**

Check that each annotation completed successfully:

```bash
# Verify GFF files exist
echo "Checking GFF files..."
for sample_dir in gff/*; do
    sample=$(basename "$sample_dir")
    if [ ! -f "${sample_dir}/${sample}.gff" ]; then
        echo "ERROR: Missing GFF for ${sample}"
    else
        echo "OK: ${sample}"
    fi
done
```

**Expected outcome:** One GFF3 file per sample in `gff/*/`.

### Step 4: Run Roary

**4.1 Collect GFF Files**

```bash
# Create list of GFF files
find gff -name "*.gff" > metadata/gff_file_list.txt

# Count samples
NUM_SAMPLES=$(wc -l < metadata/gff_file_list.txt)
echo "Analyzing ${NUM_SAMPLES} samples"
```

**4.2 Configure Roary Parameters**

**Standard parameters:**
```bash
OUTPUT_DIR="outputs/roary"
THREADS=16
IDENTITY=95           # BLASTP identity threshold
CORE_DEF=99          # Core definition percentage
CREATE_ALIGNMENT=true
USE_MAFFT=true
```

**Large dataset parameters (>500 samples):**
```bash
THREADS=32
CREATE_ALIGNMENT=false  # Skip alignment initially
```

**4.3 Execute Roary**

```bash
# Standard run with core alignment
roary \
    -f "${OUTPUT_DIR}" \
    -p "${THREADS}" \
    -e \
    -n \
    -i "${IDENTITY}" \
    -cd "${CORE_DEF}" \
    -v \
    gff/*/*.gff \
    2>&1 | tee logs/roary_run.log
```

**Alternative: Run without alignment (faster for large datasets)**

```bash
roary \
    -f "${OUTPUT_DIR}" \
    -p "${THREADS}" \
    -i "${IDENTITY}" \
    -cd "${CORE_DEF}" \
    -v \
    gff/*/*.gff \
    2>&1 | tee logs/roary_run.log
```

**4.4 Monitor Progress**

In a separate terminal:
```bash
tail -f logs/roary_run.log
```

**Expected duration:**
- <100 samples: 30 minutes to 2 hours
- 100-500 samples: 2-8 hours
- >500 samples: 8-24 hours

**Expected outcome:** Roary completes without errors.

### Step 5: Validate Outputs

**5.1 Check Output Files Exist**

```bash
# Verify key output files
OUTPUT_DIR="outputs/roary"

echo "Validating Roary outputs..."

required_files=(
    "gene_presence_absence.csv"
    "gene_presence_absence.Rtab"
    "summary_statistics.txt"
    "pan_genome_reference.fa"
)

for file in "${required_files[@]}"; do
    if [ -f "${OUTPUT_DIR}/${file}" ]; then
        echo "✓ ${file}"
    else
        echo "✗ MISSING: ${file}"
    fi
done

# Check alignment if requested
if [ "$CREATE_ALIGNMENT" = true ]; then
    if [ -f "${OUTPUT_DIR}/core_gene_alignment.aln" ]; then
        echo "✓ core_gene_alignment.aln"
    else
        echo "✗ MISSING: core_gene_alignment.aln"
    fi
fi
```

**5.2 Review Summary Statistics**

```bash
# Display summary statistics
cat "${OUTPUT_DIR}/summary_statistics.txt"
```

**Expected values (example for *E. coli*):**
```
Core genes (99% <= strains <= 100%):     ~2000-3000
Total genes (0% <= strains <= 100%):     ~8000-15000 (depends on diversity)
```

**5.3 Validate Data Dimensions**

```bash
# Check CSV dimensions
NUM_GENES=$(tail -n +2 "${OUTPUT_DIR}/gene_presence_absence.csv" | wc -l)
NUM_SAMPLES_CSV=$(head -1 "${OUTPUT_DIR}/gene_presence_absence.csv" | tr ',' '\n' | tail -n +15 | wc -l)

echo "Gene clusters: ${NUM_GENES}"
echo "Samples in CSV: ${NUM_SAMPLES_CSV}"

# Should match input
if [ "${NUM_SAMPLES_CSV}" -eq "${NUM_SAMPLES}" ]; then
    echo "✓ Sample count matches input"
else
    echo "✗ WARNING: Sample count mismatch"
fi
```

**5.4 Check Core Alignment (if created)**

```bash
if [ -f "${OUTPUT_DIR}/core_gene_alignment.aln" ]; then
    # Check alignment is non-empty
    ALIGN_SIZE=$(wc -c < "${OUTPUT_DIR}/core_gene_alignment.aln")
    echo "Core alignment size: ${ALIGN_SIZE} bytes"
    
    if [ "${ALIGN_SIZE}" -gt 1000 ]; then
        echo "✓ Core alignment created"
    else
        echo "✗ WARNING: Core alignment is very small"
    fi
fi
```

**Expected outcome:** All required files present, statistics are reasonable.

### Step 6: Create Phylogenetic Tree (Optional)

**6.1 Infer Tree from Core Alignment**

```bash
if [ -f "${OUTPUT_DIR}/core_gene_alignment.aln" ]; then
    echo "Building phylogenetic tree..."
    
    # FastTree (fast)
    FastTree -nt "${OUTPUT_DIR}/core_gene_alignment.aln" \
        > "${OUTPUT_DIR}/core_tree.newick" \
        2> logs/fasttree.log
    
    echo "✓ Tree created: ${OUTPUT_DIR}/core_tree.newick"
fi
```

**Alternative: IQ-TREE (more accurate)**
```bash
iqtree -s "${OUTPUT_DIR}/core_gene_alignment.aln" \
       -nt AUTO \
       -pre "${OUTPUT_DIR}/iqtree"
```

**Expected outcome:** Newick tree file created.

### Step 7: Generate Visualizations

**7.1 Create Roary Plots (Python)**

```bash
# Locate roary_plots.py (adjust path as needed)
ROARY_PLOTS_SCRIPT="/path/to/roary/contrib/roary_plots/roary_plots.py"

# Generate plots
python "${ROARY_PLOTS_SCRIPT}" \
    "${OUTPUT_DIR}/core_tree.newick" \
    "${OUTPUT_DIR}/gene_presence_absence.csv" \
    --output_prefix "plots/pangenome"

echo "✓ Plots saved to plots/"
```

**Expected outputs:**
- `plots/pangenome_matrix.png` — Heatmap
- `plots/pangenome_pie.png` — Gene frequency pie chart
- `plots/pangenome_frequency.png` — Gene frequency distribution

**7.2 Prepare for Phandango**

Phandango files are already in the correct format:
- Tree: `core_tree.newick`
- Data: `gene_presence_absence.csv`

**Instructions for visualization:**
1. Go to [phandango.net](https://phandango.net/)
2. Drag and drop tree file
3. Drag and drop CSV file
4. Explore interactively

### Step 8: Archive and Document

**8.1 Create Summary Report**

```bash
# Generate summary report
cat > reports/analysis_summary.txt <<EOF
Roary Pan-Genome Analysis Summary
==================================
Project: ${PROJECT_NAME}
Date: $(date)

Input:
- Number of samples: ${NUM_SAMPLES}
- Input files: see metadata/gff_file_list.txt

Parameters:
- BLASTP identity: ${IDENTITY}%
- Core definition: ${CORE_DEF}%
- Threads: ${THREADS}

Results:
$(cat "${OUTPUT_DIR}/summary_statistics.txt")

Output Files:
- gene_presence_absence.csv
- gene_presence_absence.Rtab
- summary_statistics.txt
- core_gene_alignment.aln
- core_tree.newick
- Plots in plots/ directory

Quality Checks:
✓ All output files present
✓ Sample counts match input
✓ Core size within expected range

Next Steps:
- Review plots and tree
- Identify genes of interest
- Perform downstream analysis (GWAS, etc.)

EOF

cat reports/analysis_summary.txt
```

**8.2 Archive Results**

```bash
# Create timestamped archive
tar -czf "${PROJECT_NAME}.tar.gz" \
    outputs/ \
    logs/ \
    reports/ \
    plots/ \
    metadata/

echo "✓ Results archived: ${PROJECT_NAME}.tar.gz"
```

**8.3 Clean Up Intermediate Files (Optional)**

```bash
# Remove large intermediate files (only if -z not used)
# Be cautious - only remove if results are validated!

# Example: remove BLAST databases
# rm -rf outputs/roary/*.bls*
```

## Acceptance Criteria

The analysis is considered complete when:

- ✅ All input GFF files processed without errors
- ✅ `gene_presence_absence.csv` contains all input samples as columns
- ✅ `summary_statistics.txt` shows reasonable core/pan-genome sizes
- ✅ Core alignment created (if `-e` flag used)
- ✅ Phylogenetic tree inferred from core alignment
- ✅ Visualizations generated (plots or Phandango-ready files)
- ✅ Summary report documents parameters and results
- ✅ All outputs archived and backed up

## Quality Control Checks

| Check | Expected Result | Action if Failed |
|-------|----------------|------------------|
| All GFF files annotated | 100% success rate | Re-run Prokka for failed samples |
| Output CSV row count | Matches expected gene clusters | Review input quality |
| Output CSV column count | Matches number of input samples | Check for missing/duplicate samples |
| Core genome size | Within expected range for species | Review `-cd` and sample diversity |
| Pan-genome size | Reasonable for dataset | Check annotation consistency |
| Core alignment exists | File >1 KB | Verify `-e` flag and aligner installed |
| Tree topology | Matches known relationships | Check alignment quality |

## Troubleshooting

See [troubleshooting.md](./troubleshooting.md) for detailed solutions.

**Common issues:**

| Problem | Quick Fix |
|---------|-----------|
| Roary crashes | Check memory, reduce threads |
| No core alignment | Add `-e` flag, install MAFFT |
| Too many accessory genes | Check annotation consistency |
| Inconsistent sample count | Verify all GFFs in input |

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025 | Initial version |

## References

- [User Guide](./user-guide.md)
- [Troubleshooting Guide](./troubleshooting.md)
- [Roary Paper](http://dx.doi.org/10.1093/bioinformatics/btv421)
