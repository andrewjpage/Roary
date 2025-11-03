# Frequently Asked Questions (FAQ)

Quick answers to common questions about Roary.

## General Questions

### What is Roary?

Roary is a high-speed pan-genome pipeline for bacteria. It takes annotated genome assemblies (in GFF3 format) and identifies orthologous gene families, classifying them as core (present in most/all isolates) or accessory (variably present).

### Who should use Roary?

- Microbiologists studying bacterial diversity
- Epidemiologists investigating outbreaks
- Comparative genomics researchers
- Anyone with multiple bacterial genomes to compare

### How is Roary different from other pan-genome tools?

Roary is optimized for speed and scale:
- Handles thousands of genomes on desktop hardware
- Uses efficient pre-clustering (CD-HIT) before all-vs-all comparison
- Parallel BLAST execution
- Fast MCL clustering

## Installation & Setup

### Do I need to install dependencies manually?

**No, if using Conda:**
```bash
conda create -n roary-env roary -c bioconda -c conda-forge
```

**Yes, if installing from source:**
You'll need: BioPerl, BLAST+, MCL, CD-HIT, MAFFT/PRANK, FastTree, bedtools, GNU parallel.

### Can I use Roary on Windows?

Not natively. Options:
- **Docker** (recommended for Windows users)
- **WSL2** (Windows Subsystem for Linux)
- **Virtual machine** (e.g., VirtualBox)

### Which Perl version do I need?

Perl 5.14 or later. Perl 5.26+ recommended.

## Input Files

### What file format does Roary accept?

**GFF3 files only.** Each file should contain annotations for one genome.

### Can I use FASTA files directly?

No. You must annotate FASTA files first to produce GFF3:
```bash
prokka --outdir sample1 --prefix sample1 sample1.fasta
```

### Do I need to use Prokka?

**Highly recommended.** Prokka ensures consistent annotation. Other annotators (PGAP, Bakta) work but may cause issues if mixed with Prokka.

**Key rule:** Use the **same annotation tool and version** for all samples.

### Can I use GenBank (.gbk) files?

Convert to GFF3 first:
```bash
# Using BioPython
python -c "from Bio import SeqIO; SeqIO.convert('file.gbk', 'genbank', 'file.gff', 'gff3')"
```

### How many genomes do I need?

- **Minimum:** 3-5 (though not very informative)
- **Optimal:** 20-100 for most questions
- **Maximum:** Thousands (tested up to 10,000+)

### What if my genomes are different species?

Use cautiously. Roary works best for:
- **Same species** — Optimal
- **Same genus** — May need relaxed parameters (`-i 85-90`)
- **Different genera** — Consider phylogenomic tools instead

## Running Roary

### What's the minimal command?

```bash
roary *.gff
```

### What's the recommended command?

```bash
roary -f output_dir -p 8 -e -n -v *.gff
```

**Flags:**
- `-f` — Output directory
- `-p 8` — Use 8 threads
- `-e` — Create core alignment
- `-n` — Use MAFFT (faster than PRANK)
- `-v` — Verbose output

### How long does Roary take?

Depends on:
- Number of genomes (N)
- Genes per genome (M)
- CPU threads

**Rough estimates (16 threads):**
- 10 genomes: 5-10 minutes
- 100 genomes: 30-60 minutes
- 500 genomes: 2-6 hours
- 1000 genomes: 6-24 hours

### How much RAM do I need?

**Rule of thumb:**
- <100 genomes: 4-8 GB
- 100-500 genomes: 8-16 GB
- 500-1000 genomes: 16-32 GB
- >1000 genomes: 32-64 GB

Peak memory usage during MCL clustering.

### Can I run Roary on a laptop?

Yes, for small datasets (<100 genomes). For larger datasets, use a workstation or HPC cluster.

## Parameters

### What do the main parameters do?

| Flag | Default | Description |
|------|---------|-------------|
| `-i` | 95 | BLASTP identity threshold (%) |
| `-cd` | 99 | Core definition (% of isolates) |
| `-e` | off | Create core gene alignment |
| `-n` | off | Use MAFFT (with `-e`) |
| `-p` | 1 | Number of CPU threads |
| `-iv` | 1.5 | MCL inflation value |

### When should I change the identity threshold (-i)?

- **Keep 95** for closely related isolates (same species, clonal)
- **Lower to 90** for diverse species or multi-species genus
- **Lower to 85** for very distant comparisons (not recommended)

### What is the core definition (-cd)?

Percentage of genomes a gene must appear in to be considered "core."

- **99%** (default) — Strict core
- **95%** — Soft core (accounts for missing/poor annotations)
- **100%** — Absolute core (very strict)

### Should I use MAFFT or PRANK?

**MAFFT (`-n` flag):**
- ✅ Much faster (10-100x)
- ✅ Good for large datasets
- ⚠️ Slightly less accurate for highly divergent sequences

**PRANK (default with `-e`):**
- ✅ More accurate alignment
- ✅ Better for phylogenetics
- ❌ Very slow for >100 genomes

**Recommendation:** Use MAFFT (`-n`) unless you need maximum accuracy.

### What is the MCL inflation value (-iv)?

Controls cluster granularity:
- **Lower (1.2)** — Larger clusters (more permissive)
- **1.5 (default)** — Balanced
- **Higher (2.0+)** — Smaller clusters (more strict)

**When to change:** Usually keep default. Increase if memory issues or want finer clusters.

## Outputs

### What are the main output files?

| File | Description |
|------|-------------|
| `gene_presence_absence.csv` | Main result: genes × genomes |
| `gene_presence_absence.Rtab` | Binary matrix (0/1) |
| `summary_statistics.txt` | Core/accessory counts |
| `core_gene_alignment.aln` | Core genes aligned (if `-e`) |
| `pan_genome_reference.fa` | Representative sequences |

See [User Guide](./user-guide.md) for complete list.

### What can I do with gene_presence_absence.csv?

- **View** in Excel/spreadsheet
- **Query** specific genes
- **Visualize** in Phandango
- **Analyze** gene distribution patterns

### What can I do with the Rtab file?

- **Import** to R/Python
- **GWAS** with pyseer
- **Statistics** (PCA, clustering)
- **Rarefaction** curves (pan-genome openness)

### How do I create a phylogenetic tree?

From core alignment:
```bash
# Fast tree
FastTree -nt core_gene_alignment.aln > tree.newick

# Better tree
iqtree -s core_gene_alignment.aln -nt AUTO
```

### How do I visualize results?

**Option 1: Phandango** (interactive)
1. Go to [phandango.net](https://phandango.net)
2. Upload tree + `gene_presence_absence.csv`

**Option 2: Roary plots** (static images)
```bash
python roary_plots.py tree.newick gene_presence_absence.csv
```

## Interpretation

### What's a "normal" core genome size?

Depends on species and diversity:
- ***E. coli*** (diverse): ~2000-2500 genes
- ***S. aureus***: ~2000 genes
- ***M. tuberculosis*** (clonal): ~3900 genes (very closed)
- **Rule:** Core should be 40-70% of average genome

### What's a "normal" pan-genome size?

Varies widely:
- **Clonal species:** 1.2-2× core size
- **Recombinogenic species:** 3-5× core size
- **Very open pan-genomes:** 10× core size

### Is my pan-genome open or closed?

**Closed:** Pan-genome plateaus with additional samples  
**Open:** Continues growing with each new genome

Calculate with rarefaction curves from `number_of_genes_in_pan_genome.Rtab`.

### What if I have too many accessory genes?

Common causes:
1. **Inconsistent annotation** → Re-annotate all with same Prokka
2. **Poor assemblies** → Filter out low-quality assemblies
3. **Contamination** → Run CheckM
4. **Mixed species** → Verify all same species
5. **Too strict clustering** → Try `-i 90`

### What if my core is too small?

Common causes:
1. **Diverse samples** → Check they're same species (ANI)
2. **Strict thresholds** → Try `-cd 95` and/or `-i 90`
3. **Poor annotations** → Check gene counts per genome
4. **Genuine diversity** → May be correct!

## Specific Use Cases

### Can I use Roary for outbreak investigation?

**Yes!** Roary is excellent for:
- Defining accessory gene patterns
- Creating core alignment for SNP tree
- Identifying outbreak-specific genes

Also use SNP-based methods (Snippy) for fine-scale resolution.

### Can I identify antibiotic resistance genes?

**Yes!** Query the CSV file:
```bash
grep -i "beta-lactam\|resistance\|ampC" gene_presence_absence.csv
```

Or annotate separately with tools like:
- CARD (RGI)
- ResFinder
- AMRFinderPlus

### Can I use Roary for GWAS?

**Yes!** The `Rtab` file is perfect for gene-presence GWAS with tools like:
- **pyseer** (recommended)
- **treeWAS**
- **SCOARY**

### Can I compare results from different Roary runs?

Be careful:
- Gene cluster IDs differ between runs
- Use gene names/annotations to match
- Consider merging GFFs and re-running Roary

## Troubleshooting

### Roary is very slow. How do I speed it up?

1. **Use more threads:** `-p 32`
2. **Use MAFFT:** `-n` (with `-e`)
3. **Skip alignment:** Omit `-e` flag
4. **Check disk:** Use SSD for temp files
5. **Split dataset:** Process in batches

### I get "Out of memory" errors. What do I do?

1. **Reduce dataset** — Test with subset
2. **Increase RAM** — Use larger machine
3. **Adjust parameters:** `-iv 2.0` (higher inflation)
4. **Add swap space** (temporary workaround)

See [Troubleshooting](./troubleshooting.md) for more solutions.

### Alignment file is empty or missing. Why?

1. **Did you use `-e`?** — Required for alignment
2. **Is aligner installed?** — Check `mafft --version`
3. **Any core genes?** — Check `summary_statistics.txt`
4. **Try MAFFT:** `-n` (faster than PRANK)

### How do I report a bug?

1. Check [existing issues](https://github.com/sanger-pathogens/Roary/issues)
2. Provide:
   - Roary version (`roary -w`)
   - Command used
   - Error message
   - Number of input genomes
   - System info (OS, RAM)

## Advanced Topics

### Can I change the clustering algorithm?

Not easily. Roary uses MCL, which is well-suited for the task. You can adjust `-iv` (inflation) to tune clustering.

### Can I parallelize across a cluster?

Yes! Roary supports:
- **Local** (multi-core)
- **LSF** (IBM Platform LSF)

For other schedulers (SLURM, PBS), you may need custom JobRunner module.

### How do I merge multiple Roary runs?

Not straightforward. Best approach:
1. Combine all GFF files
2. Re-run Roary on complete set
3. May be slow for very large datasets

### Can I use Roary for eukaryotes?

Not recommended. Roary is optimized for prokaryotes (bacteria/archaea). For eukaryotes:
- Use OrthoFinder
- Use OrthoMCL
- Use Orthograph

### How do I cite Roary?

See [citation.md](./citation.md) for complete citation information.

## Getting More Help

- **User Guide:** [user-guide.md](./user-guide.md)
- **Examples:** [examples.md](./examples.md)
- **Troubleshooting:** [troubleshooting.md](./troubleshooting.md)
- **GitHub Issues:** [Roary Issues](https://github.com/sanger-pathogens/Roary/issues)
- **Community:** Biostars, SEQanswers forums

## See Also

- [Quickstart](./quickstart.md) — Get started quickly
- [Work Instruction](./work-instruction.md) — Production SOP
- [Performance](./performance.md) — Optimization tips
