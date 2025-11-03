# Performance and Scaling Guide

Optimizing Roary for speed, memory efficiency, and large datasets.

## Overview

Roary can process thousands of genomes, but performance depends on:
- Dataset characteristics (genome count, gene count, diversity)
- Hardware (CPU cores, RAM, disk speed)
- Parameters (identity thresholds, alignment options)
- System configuration

This guide helps you optimize Roary for your specific needs.

## Understanding Bottlenecks

### Computational Complexity

**Theoretical complexity:**
- Pre-clustering: O(N × M × log M)
- BLAST: O(N² × M²) without pre-clustering, O(N × M × log M) with
- MCL: O(E × log E) where E = number of edges in similarity graph
- Alignment: O(G × L²) where G = core genes, L = alignment length

**Practical bottlenecks:**

1. **BLAST** (60-80% of runtime for medium datasets)
2. **MCL clustering** (memory-intensive)
3. **Core alignment** (slow with PRANK)
4. **I/O** (reading/writing large files)

### Resource Usage Patterns

**CPU:**
- High during BLAST (parallelizable)
- Moderate during clustering
- High during alignment (if MAFFT used)

**Memory:**
- Moderate baseline (~1-2 GB)
- Peak during MCL (~2 GB per 100 genomes)
- Scales with graph density

**Disk:**
- Proportional to genome count
- Temp files can be 10-100 GB for large datasets
- SSD significantly faster than HDD

## Performance Optimization

### 1. Maximize Parallelization

**Use all available CPU cores:**

```bash
# Check available cores
nproc  # Linux
sysctl -n hw.ncpu  # macOS

# Use maximum cores
roary -p $(nproc) -f output *.gff

# Or leave some for system
roary -p $(($(nproc) - 2)) -f output *.gff
```

**Impact:**
- **BLAST stage:** Near-linear speedup with threads
- **Overall runtime:** Can reduce by 5-10× with 16-32 cores

**Diminishing returns:**
- After ~32 cores, benefits plateau
- I/O becomes limiting factor

### 2. Use MAFFT Instead of PRANK

**For core alignment:**

```bash
# PRANK (default, slow)
roary -e -f output *.gff

# MAFFT (faster, recommended)
roary -e -n -f output *.gff
```

**Performance comparison:**

| Genomes | PRANK | MAFFT | Speedup |
|---------|-------|-------|---------|
| 10 | 5 min | 30 sec | 10× |
| 50 | 2 hrs | 5 min | 24× |
| 100 | 10 hrs | 15 min | 40× |
| 500 | Days | 2 hrs | 50×+ |

**Trade-off:**
- MAFFT: Slightly less accurate for very divergent sequences
- PRANK: More phylogenetically-aware alignment
- **Recommendation:** Use MAFFT unless maximum accuracy needed

### 3. Skip Alignment for Initial Exploration

**For large datasets:**

```bash
# Fast run without alignment
roary -f output -p 32 *.gff

# Later, generate alignment from results if needed
# Extract core genes and align separately
```

**Rationale:**
- Alignment is often not needed for initial gene presence/absence analysis
- Can be generated post-hoc for specific gene sets
- Saves hours to days on large datasets

### 4. Optimize Identity Threshold

**Lower threshold = more comparisons:**

```bash
# Default (95% identity)
roary -i 95 -f output *.gff

# More permissive (slower, more memory)
roary -i 90 -f output *.gff

# Stricter (faster, less memory)
roary -i 98 -f output *.gff
```

**Impact:**
- Lower `-i` → More edges in graph → More memory in MCL
- Consider dataset diversity when choosing threshold

### 5. Adjust MCL Inflation

**Control cluster granularity:**

```bash
# Default
roary -iv 1.5 -f output *.gff

# Higher inflation (smaller clusters, less memory)
roary -iv 2.0 -f output *.gff

# Lower inflation (larger clusters, more memory)
roary -iv 1.2 -f output *.gff
```

**Performance impact:**
- Higher inflation → Smaller clusters → Less MCL memory
- Usually minor impact unless extreme values

### 6. Optimize I/O

**Use fast storage:**

```bash
# Use SSD for temp files
export TMPDIR=/path/to/fast/ssd/tmp
mkdir -p $TMPDIR

roary -f output *.gff
```

**Minimize intermediate files:**

```bash
# Don't keep intermediate files (default)
roary -f output *.gff

# Keep files only for debugging
roary -z -f output *.gff
```

**Impact:**
- SSD can reduce runtime by 20-50% for I/O-bound stages
- More important for very large datasets (>1000 genomes)

### 7. Increase Available Memory

**For large datasets:**

```bash
# Check current memory
free -h  # Linux
vm_stat  # macOS

# Add swap if needed (Linux)
sudo fallocate -l 16G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

**Memory optimization:**
- Ensure at least 2 GB per 100 genomes
- Monitor with `top` or `htop` during run
- Consider higher MCL inflation if memory-constrained

## Scaling Strategies

### Small Datasets (<100 genomes)

**Characteristics:**
- Quick analysis (minutes to 1-2 hours)
- Minimal resource requirements
- Can run on laptop

**Recommended settings:**

```bash
roary -f output -p 8 -e -n -v *.gff
```

**Expected performance:**
- Time: 30 minutes to 2 hours
- Memory: 2-8 GB
- Disk: <5 GB temp files

### Medium Datasets (100-500 genomes)

**Characteristics:**
- Multi-hour analysis
- Desktop workstation or small cluster
- Moderate resource needs

**Recommended settings:**

```bash
roary -f output -p 16 -e -n -v *.gff
```

**Optimization tips:**
- Use all available cores
- Ensure 16-32 GB RAM
- Use SSD if available

**Expected performance:**
- Time: 2-12 hours
- Memory: 8-24 GB peak
- Disk: 10-50 GB temp files

### Large Datasets (500-1000 genomes)

**Characteristics:**
- Many-hour to day-long analysis
- Requires workstation or cluster
- Significant resource requirements

**Recommended settings:**

```bash
# Initial run without alignment
roary -f output -p 32 -v *.gff

# Generate alignment separately if needed
# (or use -e -n for moderately large sets)
```

**Optimization tips:**
- Use 32+ cores
- Ensure 32-64 GB RAM
- Fast storage critical
- Consider batch processing

**Expected performance:**
- Time: 6-24 hours (without alignment)
- Memory: 24-64 GB peak
- Disk: 50-200 GB temp files

### Very Large Datasets (>1000 genomes)

**Characteristics:**
- Multi-day analysis
- Requires HPC cluster
- Memory and I/O intensive

**Strategy 1: Divide and Conquer**

```bash
# Analyze by lineage/clade
roary -f lineage1_output -p 32 lineage1/*.gff
roary -f lineage2_output -p 32 lineage2/*.gff

# Compare results or merge (advanced)
```

**Strategy 2: High-performance cluster**

```bash
# Use maximum resources
roary -f output -p 64 -v *.gff

# Submit to cluster queue
qsub -l mem=128gb,ncpus=64 roary_job.sh  # LSF example
```

**Strategy 3: Cloud computing**

```bash
# Use AWS/GCP with large instance
# Example: AWS c5.18xlarge (72 vCPUs, 144 GB RAM)
```

**Expected performance:**
- Time: 1-5 days
- Memory: 64-128 GB peak
- Disk: 200-1000 GB temp files

### Extreme Datasets (>5000 genomes)

**Special considerations:**
- May exceed practical limits
- Consider alternative approaches:
  1. Representative sampling
  2. Hierarchical clustering
  3. Reference-based methods
  4. Species-specific optimized tools

**If proceeding:**
- Use HPC or cloud with 128+ GB RAM
- Expect multi-day runtimes
- Carefully monitor memory usage
- Consider checkpointing strategies

## Benchmarking

### Measure Performance

**Time the run:**

```bash
# Basic timing
time roary -f output -p 16 *.gff

# Detailed timing
/usr/bin/time -v roary -f output -p 16 *.gff
```

**Monitor resources:**

```bash
# In separate terminal during run
watch -n 5 'ps aux | grep roary | head -20'

# Or use htop
htop -p $(pgrep -f roary)
```

**Profile specific stages:**

```bash
# Run with verbose output
roary -v -f output -p 16 *.gff 2>&1 | tee roary.log

# Analyze log for stage timings
grep "Finished" roary.log
```

### Example Benchmarks

**Hardware: 16-core, 64 GB RAM, SSD**

| Genomes | Genes/genome | Time | Peak RAM | Notes |
|---------|--------------|------|----------|-------|
| 10 | 3000 | 5 min | 1.5 GB | With `-e -n` |
| 50 | 3000 | 25 min | 4 GB | With `-e -n` |
| 100 | 3000 | 1.5 hrs | 8 GB | With `-e -n` |
| 200 | 3000 | 4 hrs | 16 GB | With `-e -n` |
| 500 | 3000 | 15 hrs | 32 GB | Without `-e` |
| 1000 | 3000 | 48 hrs | 64 GB | Without `-e` |

**Note:** Times vary significantly with:
- Genome diversity (more diverse = more accessory genes = slower)
- Gene count per genome
- Hardware specifications

## Hardware Recommendations

### Minimum Requirements

**For small datasets (<50 genomes):**
- CPU: 4 cores
- RAM: 8 GB
- Disk: 20 GB free
- Type: Laptop or desktop

### Recommended Workstation

**For medium datasets (50-500 genomes):**
- CPU: 16-32 cores (Intel Xeon, AMD Ryzen/EPYC)
- RAM: 32-64 GB
- Disk: 500 GB SSD
- Type: Workstation or server

### High-Performance Setup

**For large datasets (>500 genomes):**
- CPU: 32-64 cores (dual Xeon, EPYC)
- RAM: 128-256 GB
- Disk: 1-2 TB NVMe SSD
- Network: Fast for cluster/networked storage
- Type: HPC node or cloud instance

### Cloud Instances

**AWS EC2 examples:**

| Dataset Size | Instance Type | vCPUs | RAM | Cost/hr* |
|--------------|---------------|-------|-----|----------|
| <100 genomes | c5.2xlarge | 8 | 16 GB | $0.34 |
| 100-500 | c5.4xlarge | 16 | 32 GB | $0.68 |
| 500-1000 | c5.9xlarge | 36 | 72 GB | $1.53 |
| >1000 | c5.18xlarge | 72 | 144 GB | $3.06 |

*Approximate costs, vary by region

## Troubleshooting Performance

### Slow BLAST Stage

**Symptoms:**
- Stuck at "Running parallel BLAST"
- Low CPU utilization

**Solutions:**
1. Increase `-p` threads
2. Check BLAST is parallelizing correctly
3. Verify input quality (no huge outlier genomes)

### Memory Exhaustion

**Symptoms:**
- Process killed
- "Cannot allocate memory" errors

**Solutions:**
1. Reduce dataset size
2. Increase `-iv` (MCL inflation)
3. Add swap space
4. Use machine with more RAM
5. Lower `-i` threshold slightly

### Slow I/O

**Symptoms:**
- High disk activity, low CPU
- Long pauses between stages

**Solutions:**
1. Use SSD instead of HDD
2. Increase filesystem cache
3. Use local disk (not network storage)
4. Clear temp directory before run

### Poor Scaling

**Symptoms:**
- Adding more threads doesn't help
- 100% usage on only a few cores

**Solutions:**
1. Check parallelization is working
2. May be in serial stage (MCL, alignment)
3. I/O may be bottleneck
4. Some stages inherently serial

## Advanced Optimizations

### Cluster Job Scheduling

**LSF example:**

```bash
#!/bin/bash
#BSUB -J roary_analysis
#BSUB -o roary_%J.out
#BSUB -e roary_%J.err
#BSUB -n 32
#BSUB -R "span[hosts=1]"
#BSUB -R "rusage[mem=64000]"
#BSUB -M 64000
#BSUB -W 24:00

module load roary/3.13.0
module load prokka/1.14.6

roary -f output -p $LSB_DJOB_NUMPROC -e -n -v gff/*.gff
```

**SLURM example:**

```bash
#!/bin/bash
#SBATCH --job-name=roary
#SBATCH --output=roary_%j.out
#SBATCH --error=roary_%j.err
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=32
#SBATCH --mem=64G
#SBATCH --time=24:00:00

roary -f output -p $SLURM_CPUS_PER_TASK -e -n -v gff/*.gff
```

### Custom Pre-filtering

**Reduce dataset complexity:**

```bash
# Remove low-quality assemblies
for gff in *.gff; do
    n_genes=$(grep -c "CDS" "$gff")
    if [ $n_genes -lt 2000 ] || [ $n_genes -gt 6000 ]; then
        echo "Excluding outlier: $gff ($n_genes genes)"
        mv "$gff" excluded/
    fi
done
```

### Batch Processing

**For very large datasets:**

```bash
# Process in batches
split -l 100 -d gff_list.txt batch_

for batch in batch_*; do
    batch_num=$(echo $batch | sed 's/batch_//')
    roary -f batch_${batch_num}_output -p 32 -v $(cat $batch)
done

# Merge results (requires custom scripting)
```

## Monitoring and Profiling

### Real-time Monitoring

```bash
# Watch CPU and memory
watch -n 2 'ps aux | grep roary | head -5'

# Watch disk I/O
iotop -o

# Watch specific process
pidstat -p $(pgrep -f roary) 1
```

### Post-run Analysis

```bash
# Analyze log timestamps
awk '/Started|Finished/ {print $0}' roary.log

# Calculate stage durations
# (requires log parsing script)
```

## Best Practices Summary

1. **Use maximum available CPU cores** (`-p`)
2. **Use MAFFT for alignment** (`-e -n`)
3. **Skip alignment initially** for large datasets
4. **Use SSD** for temp files
5. **Monitor resource usage** during run
6. **Test on subset** before full analysis
7. **Batch process** for >1000 genomes
8. **Document performance** for reproducibility

## See Also

- [User Guide](./user-guide.md) — Complete reference
- [Architecture](./architecture.md) — Technical details
- [Troubleshooting](./troubleshooting.md) — Common issues
- [Reproducibility](./reproducibility.md) — Environment management
