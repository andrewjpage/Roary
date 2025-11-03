# Examples

Real-world analysis patterns and questions you can answer with Roary.

## Introduction

Pan-genome analysis with Roary is used across diverse research areas in microbiology. This guide presents common use cases with practical examples.

## Example 1: Species Delineation by Accessory Genome

**Research Question:** How do *Campylobacter jejuni* and *C. coli* differ in their accessory genomes?

### Dataset
- 50 *C. jejuni* isolates
- 50 *C. coli* isolates
- All annotated with Prokka (same version/parameters)

### Workflow

```bash
# Run Roary
roary -f results/campy -p 16 -e -n -v gff/*.gff

# Extract accessory genes
awk -F',' '$4 < 99' results/campy/gene_presence_absence.csv > accessory_genes.csv

# Create core tree
FastTree -nt results/campy/core_gene_alignment.aln > core_tree.newick

# Visualize in Phandango
# Upload core_tree.newick and gene_presence_absence.csv
```

### Analysis

1. **Visualize** accessory genome patterns — species-specific gene clusters visible
2. **Identify** species-discriminating genes:
   ```bash
   # Genes in all jejuni but no coli
   # Genes in all coli but no jejuni
   ```
3. **Functional enrichment** — What pathways differ between species?

### Expected Results
- Core genome: ~1400 genes (shared housekeeping)
- Accessory genome: ~1000-2000 genes
- Species-specific genes: 50-200 per species
- Clear clustering by species in accessory tree

### Biological Insights
- Niche adaptation genes (e.g., host specificity)
- Metabolic differences
- Virulence factor distribution
- Capsule/LPS biosynthesis genes

## Example 2: Outbreak Investigation

**Research Question:** Are *Klebsiella pneumoniae* isolates from a hospital ward outbreak related?

### Dataset
- 20 isolates from outbreak ward (2-week window)
- 30 background isolates from same hospital (last year)
- High-quality assemblies (N50 > 50kb)

### Workflow

```bash
# Run Roary with core alignment
roary -f results/kp_outbreak -p 16 -e -n -v gff/*.gff

# Build maximum likelihood tree
iqtree -s results/kp_outbreak/core_gene_alignment.aln -nt AUTO

# Check SNP distances
snp-dists results/kp_outbreak/core_gene_alignment.aln > snp_distances.tsv

# Examine accessory gene patterns
python roary_plots.py \
    results/kp_outbreak/core_gene_alignment.aln.treefile \
    results/kp_outbreak/gene_presence_absence.csv
```

### Analysis

1. **Core genome phylogeny** — Do outbreak isolates cluster together?
2. **SNP distances** — Are outbreak isolates <25 SNPs apart? (typical transmission threshold)
3. **Accessory genome** — Do outbreak isolates share plasmids/resistance genes?
4. **Temporal analysis** — Does tree topology match sampling times?

### Interpretation

**Outbreak confirmed if:**
- Tight cluster (<20-25 SNPs) among ward isolates
- Shared accessory genes (e.g., plasmids)
- Distinct from background isolates

**Outbreak refuted if:**
- High diversity within ward isolates
- Intermixed with background isolates
- Different resistance/virulence profiles

### Clinical Impact
- Confirms transmission chains
- Identifies source (if intermediate isolates missing)
- Informs infection control measures
- Guides antibiotic stewardship

## Example 3: Pan-Genome Openness

**Research Question:** Is the *Streptococcus pneumoniae* pan-genome open or closed?

### Dataset
- 200 diverse *S. pneumoniae* genomes
- Global collection (multiple serotypes/lineages)

### Workflow

```bash
# Run Roary
roary -f results/spn -p 32 -v gff/*.gff

# Analyze pan-genome curves in R
```

**R script:**
```R
library(ggplot2)

# Read data
pan <- read.table("results/spn/number_of_genes_in_pan_genome.Rtab", 
                  header=TRUE, row.names=1)
core <- read.table("results/spn/number_of_conserved_genes.Rtab",
                   header=TRUE, row.names=1)
new <- read.table("results/spn/number_of_new_genes.Rtab",
                  header=TRUE, row.names=1)

# Prepare data
n_genomes <- 1:ncol(pan)
pan_size <- as.numeric(pan[1,])
core_size <- as.numeric(core[1,])
new_genes <- as.numeric(new[1,])

# Plot pan-genome accumulation
df <- data.frame(genomes=n_genomes, pan=pan_size, core=core_size)

ggplot(df, aes(x=genomes)) +
  geom_line(aes(y=pan, color="Pan-genome"), size=1.2) +
  geom_line(aes(y=core, color="Core genome"), size=1.2) +
  labs(title="Pan-genome Accumulation Curve",
       x="Number of Genomes", y="Number of Genes") +
  theme_bw()

# Fit Heap's law: pan = κ × N^α
# α < 1: closed; α > 1: open (theoretically impossible); α ≈ 0.5-0.7: typical open
model <- nls(pan ~ kappa * genomes^alpha, 
             start=list(kappa=1000, alpha=0.5))
summary(model)
```

### Analysis

1. **Pan-genome curve** — Continues increasing or plateaus?
2. **Core curve** — Stabilizes quickly?
3. **Heap's law exponent** — α < 1 (closed) or α ≈ 1 (open)?
4. **New genes per genome** — Still discovering unique genes?

### Expected Results

**Closed pan-genome:**
- Pan-genome plateaus after ~50-100 genomes
- α < 0.3
- Few new genes after initial sampling

**Open pan-genome:**
- Pan-genome continues increasing
- α = 0.5-0.7
- New genes with each genome added

**For *S. pneumoniae*:**
- Typically open (α ≈ 0.6)
- Driven by recombination and HGT
- Large accessory genome (~40% of pan-genome)

## Example 4: Gene-Presence GWAS

**Research Question:** Which genes are associated with host specificity in *Campylobacter*?

### Dataset
- 100 *Campylobacter* isolates
- Phenotype: Host (chicken, cattle, human)
- Pan-genome from Roary

### Workflow

```bash
# Run Roary
roary -f results/campy_gwas -p 16 -v gff/*.gff

# Prepare phenotype file
# Format: isolate_id<TAB>phenotype
cat > phenotypes.txt <<EOF
isolate1	chicken
isolate2	cattle
isolate3	human
...
EOF

# Run pyseer for GWAS
pyseer \
    --phenotypes phenotypes.txt \
    --pres results/campy_gwas/gene_presence_absence.Rtab \
    --distances core_tree.distances \
    --min-af 0.05 \
    --max-af 0.95 \
    --output gwas_results.txt

# Filter significant associations (Bonferroni correction)
awk -F'\t' '$4 < 1e-8' gwas_results.txt > significant_genes.txt

# Annotate significant genes
# Join with gene_presence_absence.csv to get annotations
```

### Analysis

1. **Identify** genes significantly associated with host
2. **Functionally annotate** significant genes
3. **Check** for known virulence/adhesion factors
4. **Validate** with literature

### Expected Results

**Chicken-associated:**
- Flagellar genes (motility)
- Host-specific adhesins
- Metabolic genes for chicken gut environment

**Cattle-associated:**
- Different adhesins
- Iron acquisition systems
- Stress response genes

**Human-associated:**
- Virulence factors (CDT, etc.)
- Invasion genes
- Antibiotic resistance

### Biological Interpretation
- Host adaptation mechanisms
- Niche specialization
- Transmission barriers
- Potential virulence markers

## Example 5: Antibiotic Resistance Gene Distribution

**Research Question:** How are carbapenemase genes distributed across *K. pneumoniae* lineages?

### Dataset
- 300 *K. pneumoniae* isolates
- Known sequence types (MLST)
- Pan-genome from Roary

### Workflow

```bash
# Run Roary
roary -f results/kp_amr -p 32 -e -n -v gff/*.gff

# Build tree
FastTree -nt results/kp_amr/core_gene_alignment.aln > core_tree.newick

# Query for resistance genes
grep -i "carbapenem\|KPC\|NDM\|OXA-48\|VIM\|IMP" \
    results/kp_amr/gene_presence_absence.csv > amr_genes.csv

# Visualize in Phandango
# Color-code by ST and resistance profile
```

### Analysis

1. **Map** resistance genes to phylogeny
2. **Identify** high-risk clones (ST11, ST258, ST147)
3. **Detect** horizontal transfer events (genes in distant lineages)
4. **Track** geographic distribution

### Patterns to Look For

**Clonal expansion:**
- Resistance gene in entire clade
- Vertical inheritance

**Horizontal transfer:**
- Same gene in distantly related lineages
- Plasmid-mediated spread

**Multiple acquisitions:**
- Different resistance mechanisms in same isolate
- Multi-drug resistance

### Public Health Impact
- High-risk clone surveillance
- Resistance mechanism tracking
- Infection control priorities
- Therapeutic choices

## Example 6: Core Genome Stability Across Time

**Research Question:** Do sequential isolates from a chronic infection show core genome stability?

### Dataset
- 10 isolates from single patient
- Sampled over 2 years
- *Pseudomonas aeruginosa* from CF lung

### Workflow

```bash
# Run Roary
roary -f results/pa_chronic -p 8 -e -n -v gff/*.gff

# Build high-resolution tree
iqtree -s results/pa_chronic/core_gene_alignment.aln \
       -m GTR+G -bb 1000 -nt AUTO

# Calculate pairwise SNP distances
snp-dists results/pa_chronic/core_gene_alignment.aln > snp_distances.tsv

# Examine accessory gene changes
# Compare gene presence/absence over time
```

### Analysis

1. **SNP accumulation** — Rate of mutation (SNPs/year)
2. **Accessory changes** — Gene gain/loss over time
3. **Selection signals** — Hypermutation, adaptation
4. **Phenotypic markers** — Mucoid conversion, resistance

### Expected Observations

**Core genome:**
- Gradual SNP accumulation (10-50 SNPs/year)
- Clock-like evolution (or bursts with selective pressure)

**Accessory genome:**
- Prophage loss
- Metabolic gene changes (adaptation to CF lung)
- Resistance gene acquisition

**Clinical correlation:**
- Treatment changes → resistance genes
- Exacerbations → population bottlenecks

## Example 7: Comparative Genomics Across Genera

**Research Question:** What gene content differences define *Salmonella* serovars?

### Dataset
- 20 isolates each: *S. Typhi*, *S. Typhimurium*, *S. Enteritidis*
- Diverse geographic origins

### Workflow

```bash
# Run Roary with relaxed thresholds
roary -f results/salmonella -p 16 -e -n -i 90 -cd 95 -v gff/*.gff

# Build tree
FastTree -nt results/salmonella/core_gene_alignment.aln > salmonella_tree.newick

# Identify serovar-specific genes
# Parse CSV for genes present in all of one serovar but none of others
```

### Analysis

1. **Core vs. accessory by serovar**
2. **Serovar-specific genes** — Diagnostic markers
3. **Virulence gene distribution** — SPIs (Salmonella Pathogenicity Islands)
4. **Host adaptation genes**

### Serovar-Specific Features

***S. Typhi* (human-restricted):**
- Vi capsule genes
- Human-adapted SPIs
- Pseudogenes (lost function)

***S. Typhimurium* (generalist):**
- Broad host range genes
- Multiple SPIs
- Environmental survival

***S. Enteritidis* (poultry-associated):**
- Specific fimbriae
- Egg contamination factors

### Applications
- Molecular serotyping
- Source attribution
- Outbreak investigation
- Vaccine development

## Tips for Success

### Study Design

1. **Sample size** — More genomes = better power
2. **Diversity** — Balance diversity with focus
3. **Quality** — Good assemblies are critical
4. **Metadata** — Rich phenotype data enhances analysis

### Computational

1. **Pilot analysis** — Test on subset first
2. **Parameter tuning** — Adjust for your question
3. **Validation** — Check known biology
4. **Visualization** — Pictures tell stories

### Biological

1. **Context matters** — Know your organism
2. **Literature** — Build on existing knowledge
3. **Mechanisms** — Think about HGT, recombination
4. **Validation** — Confirm interesting findings

## Common Pitfalls

| Issue | Cause | Solution |
|-------|-------|----------|
| Inflated accessory | Poor assemblies | QC assemblies first |
| Deflated core | Diverse dataset | Check relatedness |
| Spurious associations | Population structure | Use mixed models (pyseer) |
| Missing genes | Annotation inconsistency | Re-annotate with same tool |

## Further Analysis

After Roary, consider:

- **SNP analysis** — Core genome SNPs with Snippy
- **Recombination** — Detect with Gubbins
- **Selection** — dN/dS ratios
- **Visualization** — Phandango, microreact
- **GWAS** — pyseer, treeWAS
- **Functional** — Pathway enrichment

## Resources

### Software Tools

- **pyseer** — GWAS on bacterial genomes
- **Gubbins** — Recombination detection
- **Phandango** — Interactive visualization
- **microreact** — Phylogeography visualization
- **Snippy** — Variant calling

### Databases

- **CARD** — Antibiotic resistance genes
- **VFDB** — Virulence factors
- **PHI-base** — Pathogen-host interactions
- **KEGG** — Pathway analysis

### Tutorials

- [Roary website](http://sanger-pathogens.github.io/Roary)
- [Pathogen Informatics Training](https://github.com/sanger-pathogens/pathogen-informatics-training)
- [pyseer documentation](https://pyseer.readthedocs.io/)

## See Also

- [User Guide](./user-guide.md) — Complete reference
- [Troubleshooting](./troubleshooting.md) — Common issues
- [Citation](./citation.md) — How to cite Roary
