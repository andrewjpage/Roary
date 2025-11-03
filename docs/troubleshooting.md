# Troubleshooting

Common problems and solutions when using Roary.

## Installation Issues

### Problem: Dependencies Not Found

**Symptoms:**
```
Error: Cannot find blastp in PATH
Error: mcl executable not found
```

**Solutions:**

1. **Check installation:**
```bash
roary -a  # Check dependencies and versions
```

2. **Conda environment:**
```bash
# Ensure all dependencies installed
conda install -c bioconda blastp mcl mafft fasttree prank
```

3. **Manual PATH:**
```bash
# Add tool directories to PATH
export PATH=$PATH:/path/to/blast/bin
export PATH=$PATH:/path/to/mcl/bin
```

4. **Verify executables:**
```bash
which blastp
which mcl
which mafft
```

### Problem: Perl Module Missing

**Symptoms:**
```
Can't locate Bio/Perl.pm in @INC
Can't locate Moose.pm in @INC
```

**Solutions:**

```bash
# Install via cpanm
cpanm Bio::Perl Moose Graph

# Or via conda
conda install -c bioconda perl-bioperl perl-moose perl-graph

# Check PERL5LIB
echo $PERL5LIB
export PERL5LIB=$PERL5LIB:/path/to/roary/lib
```

### Problem: Docker Container Won't Start

**Symptoms:**
```
docker: Error response from daemon
```

**Solutions:**

```bash
# Ensure Docker is running
docker --version

# Pull latest image
docker pull sangerpathogens/roary:latest

# Check volume mounting
docker run --rm -it -v "$(pwd):/data" sangerpathogens/roary roary -h
```

## Input File Issues

### Problem: GFF Files Not Recognized

**Symptoms:**
```
Error: No valid GFF files found
Error parsing GFF file
```

**Solutions:**

1. **Check file format:**
```bash
# GFF must be version 3
head -20 sample.gff | grep "##gff-version"
# Should show: ##gff-version 3
```

2. **Validate GFF:**
```bash
# Check for required fields
awk -F'\t' '$3=="CDS" {print $9}' sample.gff | head
# Should contain ID= and other attributes
```

3. **Re-annotate with Prokka:**
```bash
prokka --outdir sample_prokka --prefix sample sample.fasta
# Use the .gff output from Prokka
```

### Problem: Protein Sequences Missing

**Symptoms:**
```
Error: Cannot extract proteins from GFF
Warning: No CDS features found
```

**Solutions:**

1. **Check GFF has CDS features:**
```bash
grep -c "CDS" sample.gff
# Should be >0
```

2. **Verify GFF has sequence data:**
```bash
# GFF should have FASTA sequences at end
tail -100 sample.gff | grep "^>"
```

3. **If sequences missing, provide FASTA:**
```bash
# GFF must reference the genome or include sequences
# Ensure ##FASTA section is present
```

### Problem: Inconsistent Sample Names

**Symptoms:**
```
Warning: Duplicate sample IDs
Error: Sample name contains invalid characters
```

**Solutions:**

```bash
# Check GFF headers for sample IDs
for gff in *.gff; do
    grep "##sequence-region" "$gff" | head -1
done

# Rename files if needed
for gff in *.gff; do
    sample=$(basename "$gff" .gff)
    # Ensure sample names are alphanumeric + underscore
done
```

## Runtime Issues

### Problem: Out of Memory

**Symptoms:**
```
Killed
Error: Cannot allocate memory
malloc: Cannot allocate memory
```

**Solutions:**

1. **Check memory usage:**
```bash
free -h  # Check available RAM
```

2. **Reduce dataset size:**
```bash
# Analyze subset first
roary -f subset_output -p 8 -e -n subset/*.gff
```

3. **Increase swap:**
```bash
# Add temporary swap (Linux)
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

4. **Adjust parameters:**
```bash
# Increase MCL inflation (smaller clusters = less memory)
roary -iv 2.0 -f output *.gff

# Skip alignment initially
roary -f output -p 16 *.gff  # Without -e
```

5. **Use cluster/cloud:**
```bash
# Submit to HPC with more memory
# Request 32-64 GB RAM for large datasets
```

### Problem: Process Hangs/Very Slow

**Symptoms:**
- Roary runs for days without completion
- No CPU activity
- Stuck at specific stage

**Solutions:**

1. **Check disk space:**
```bash
df -h  # Ensure adequate /tmp and output space
```

2. **Monitor progress:**
```bash
# Run with verbose flag
roary -v -f output *.gff

# Watch log in another terminal
tail -f roary.log
```

3. **Check for hung BLAST:**
```bash
# Find BLAST processes
ps aux | grep blast

# If stuck, increase threads or split dataset
roary -p 32 -f output *.gff
```

4. **Verify input quality:**
```bash
# Check for extremely large GFF files
ls -lh *.gff | sort -k5 -h

# Check for unusual number of genes
for gff in *.gff; do
    echo "$gff: $(grep -c "CDS" "$gff")"
done
```

### Problem: Disk Space Full

**Symptoms:**
```
Error: No space left on device
Cannot write to file
```

**Solutions:**

1. **Check space:**
```bash
df -h
du -sh roary_output/
```

2. **Clean temporary files:**
```bash
# Remove old intermediate files
rm -rf /tmp/roary_*

# Use different temp directory
export TMPDIR=/path/to/large/disk/tmp
mkdir -p $TMPDIR
```

3. **Remove intermediate files during run:**
```bash
# Don't use -z flag (which keeps intermediate files)
roary -f output *.gff
```

4. **Compress old outputs:**
```bash
tar -czf old_analysis.tar.gz old_analysis/
rm -rf old_analysis/
```

## Output Issues

### Problem: No Core Alignment Produced

**Symptoms:**
```
core_gene_alignment.aln not found
Warning: Alignment file empty
```

**Solutions:**

1. **Check -e flag used:**
```bash
# Must include -e to create alignment
roary -e -n -f output *.gff
```

2. **Verify aligner installed:**
```bash
which mafft  # or prank
mafft --version
```

3. **Check core genes exist:**
```bash
cat output/summary_statistics.txt
# Core genes should be >0
```

4. **Try different aligner:**
```bash
# Use MAFFT (faster)
roary -e -n -f output *.gff

# Or PRANK (slower but more accurate)
roary -e -f output *.gff
```

### Problem: Too Many Accessory Genes

**Symptoms:**
- Accessory genome >> Core genome
- Unrealistic pan-genome size (>20,000 genes for bacteria)
- Many singleton genes

**Causes:**
- Inconsistent annotation
- Poor assembly quality
- Mixed species/contamination

**Solutions:**

1. **Check annotation consistency:**
```bash
# Verify all GFFs from same Prokka version
head -5 *.gff | grep "prokka"

# Re-annotate all with identical parameters
for fasta in *.fasta; do
    prokka --outdir $(basename $fasta .fasta) \
           --prefix $(basename $fasta .fasta) \
           --genus YourGenus \
           --cpus 8 \
           "$fasta"
done
```

2. **Check assembly quality:**
```bash
# Count contigs per assembly
for fasta in *.fasta; do
    echo "$fasta: $(grep -c "^>" "$fasta")"
done

# Remove highly fragmented assemblies
# (e.g., >500 contigs)
```

3. **Check for contamination:**
```bash
# Run CheckM or similar
checkm taxonomy_wf domain Bacteria assemblies/ checkm_output/

# Remove contaminated samples
```

4. **Adjust clustering parameters:**
```bash
# More permissive clustering
roary -i 90 -f output *.gff
```

### Problem: Very Small Core Genome

**Symptoms:**
- Core genes <100 (typically should be 1000-3000 for bacteria)
- summary_statistics.txt shows tiny core

**Causes:**
- Diverse species mixed together
- Very stringent thresholds
- Poor annotation/assemblies

**Solutions:**

1. **Check species diversity:**
```bash
# Ensure all samples are same species
# Use ANI or MLST to verify relatedness
```

2. **Relax core definition:**
```bash
# Allow soft core (95% of genomes)
roary -cd 95 -f output *.gff

# Or even more relaxed
roary -cd 90 -f output *.gff
```

3. **Lower identity threshold:**
```bash
roary -i 90 -cd 95 -f output *.gff
```

4. **Check for missing genes:**
```bash
# Verify annotations are complete
grep -c "CDS" *.gff
# Should be ~2000-5000 for most bacteria
```

### Problem: Missing Samples in Output

**Symptoms:**
- CSV has fewer columns than input samples
- Some GFF files not processed

**Solutions:**

1. **Check for errors:**
```bash
# Review log for failed samples
grep -i "error\|fail" roary.log
```

2. **Verify all GFFs valid:**
```bash
for gff in *.gff; do
    if ! grep -q "##gff-version 3" "$gff"; then
        echo "Invalid: $gff"
    fi
done
```

3. **Check file permissions:**
```bash
ls -l *.gff
# All should be readable
```

4. **Ensure unique sample names:**
```bash
# Check for duplicate filenames
ls *.gff | sort | uniq -d
```

## Visualization Issues

### Problem: Phandango Shows Nothing

**Symptoms:**
- Blank screen after uploading files
- Error in browser console

**Solutions:**

1. **Check file formats:**
```bash
# CSV must have header row
head -1 gene_presence_absence.csv

# Newick tree must be valid
# Check for balanced parentheses
```

2. **Verify sample names match:**
```bash
# Tree tips must match CSV columns
# Extract tree tips
grep -o "[A-Za-z0-9_]*:" tree.newick | sed 's/:$//'

# Compare with CSV columns
head -1 gene_presence_absence.csv | tr ',' '\n' | tail -n +15
```

3. **Try different browser:**
```bash
# Phandango works best in Chrome/Firefox
# Clear browser cache
```

4. **Use Roary plots instead:**
```bash
python roary_plots.py tree.newick gene_presence_absence.csv
```

### Problem: Roary Plots Script Fails

**Symptoms:**
```
ImportError: No module named numpy
Error parsing CSV
```

**Solutions:**

1. **Install Python dependencies:**
```bash
pip install numpy pandas matplotlib seaborn biopython
```

2. **Check input files:**
```bash
# Verify CSV is valid
head -5 gene_presence_absence.csv

# Verify tree is valid
cat tree.newick
```

3. **Check script location:**
```bash
# Find roary_plots.py
find /path/to/roary -name "roary_plots.py"

# Run with full path
python /path/to/roary/contrib/roary_plots/roary_plots.py tree.newick matrix.csv
```

## Performance Issues

### Problem: BLAST Stage Very Slow

**Symptoms:**
- Stuck at "Running parallel BLAST"
- Hours with no progress

**Solutions:**

1. **Increase parallelization:**
```bash
roary -p 32 -f output *.gff  # Use more threads
```

2. **Check CPU usage:**
```bash
top  # Should show multiple BLAST processes
htop  # Better visualization
```

3. **Use pre-clustering:**
```bash
# CD-HIT reduces comparisons (usually on by default)
# Ensure cd-hit is installed
which cd-hit
```

4. **Split dataset:**
```bash
# Process in batches
roary -f batch1 -p 16 batch1/*.gff
roary -f batch2 -p 16 batch2/*.gff
# Merge results (advanced)
```

### Problem: MCL Clustering Fails

**Symptoms:**
```
Error in MCL clustering
MCL process killed
```

**Solutions:**

1. **Increase memory:**
```bash
# Run on machine with more RAM
# Or reduce dataset size
```

2. **Adjust MCL inflation:**
```bash
# Higher inflation = smaller clusters = less memory
roary -iv 2.0 -f output *.gff
```

3. **Filter BLAST results:**
```bash
# Lower identity threshold (fewer edges in graph)
roary -i 90 -f output *.gff
```

## Validation Issues

### Problem: Results Don't Match Biology

**Symptoms:**
- Known core genes appear as accessory
- Expected gene counts wrong
- Tree topology incorrect

**Solutions:**

1. **Verify input quality:**
```bash
# Re-check all assemblies
# Re-check all annotations
```

2. **Adjust parameters:**
```bash
# Try different thresholds
roary -i 90 -cd 95 -f test1 *.gff
roary -i 95 -cd 99 -f test2 *.gff
# Compare results
```

3. **Check specific genes:**
```bash
# Query for known genes
grep "recA\|gyrA\|rpoB" gene_presence_absence.csv
```

4. **Validate with literature:**
```bash
# Compare core size with published studies
# Check expected pan-genome openness
```

## Getting Help

If issues persist:

1. **Check existing issues:**
   - [Roary GitHub Issues](https://github.com/sanger-pathogens/Roary/issues)

2. **Provide details:**
   - Roary version (`roary -w`)
   - Command used
   - Error messages
   - Input characteristics (number of samples, organism)
   - System specs (RAM, OS)

3. **Community resources:**
   - Biostars
   - SEQanswers
   - BioConda Gitter

4. **Create minimal reproducible example:**
```bash
# Test with small subset
roary -f test_output -v sample1.gff sample2.gff sample3.gff
```

## See Also

- [User Guide](./user-guide.md) — Complete reference
- [FAQ](./faq.md) — Quick answers
- [Performance](./performance.md) — Optimization tips
- [Examples](./examples.md) — Real-world use cases
