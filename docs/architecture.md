# Architecture

Technical overview of Roary's design, data flow, and key components.

## Overview

Roary is a high-performance pan-genome pipeline that processes thousands of bacterial genomes in hours. It achieves this through:

1. **Pre-clustering** — Reduces all-vs-all comparisons
2. **Parallel BLAST** — Distributes sequence comparisons
3. **Graph clustering** — Uses MCL for ortholog detection
4. **Optimized I/O** — Minimizes disk operations

## High-Level Data Flow

```
GFF3 Files (input)
    ↓
[1. Parse & Extract Proteins]
    ↓
Combined Proteome FASTA
    ↓
[2. Pre-cluster with CD-HIT] (optional)
    ↓
Representative Sequences
    ↓
[3. All-vs-All BLASTP]
    ↓
BLAST Results (ABC format)
    ↓
[4. MCL Clustering]
    ↓
Gene Clusters (groups)
    ↓
[5. Split Paralogs & Refine]
    ↓
Final Gene Groups
    ↓
[6. Annotate & Order]
    ↓
[7. Generate Outputs]
    ↓
    ├─→ gene_presence_absence.csv
    ├─→ gene_presence_absence.Rtab
    ├─→ summary_statistics.txt
    ├─→ pan_genome_reference.fa
    └─→ [Optional: Core Alignment]
```

## Detailed Pipeline Stages

### Stage 1: Input Parsing

**Modules:** `PrepareInputFiles.pm`, `ExtractProteomeFromGFFs.pm`

1. Parse GFF3 files to extract CDS features
2. Extract protein sequences (or translate nucleotide sequences)
3. Validate input format and content
4. Create mapping files (gene ID → genome)

**Key data structures:**
- Gene ID to protein sequence
- Gene ID to genome file
- Contig/position information

**Outputs:**
- Combined proteome FASTA
- Gene-to-file mapping

### Stage 2: Pre-clustering (CD-HIT)

**Modules:** `IterativeCdhit.pm`, `External/Cdhit.pm`

**Purpose:** Reduce computational complexity by clustering near-identical sequences.

1. Run CD-HIT at high identity (e.g., 98%)
2. Select representative sequence per cluster
3. Reduce dataset size for BLAST

**Why:** For N genomes with ~3000 genes each, this reduces all-vs-all comparisons from billions to millions.

**Tunable parameters:**
- Identity threshold (default: 98%)
- Word size (sequence k-mer length)

### Stage 3: All-vs-All BLASTP

**Modules:** `External/Blastp.pm`, `JobRunner/*`

**Process:**

1. Create BLAST database from representatives
2. Run all-vs-all BLASTP in parallel
3. Filter results by identity threshold (default: 95%)
4. Output in ABC format (query, subject, score)

**Parallelization:**

- Split queries into chunks
- Distribute to available CPUs/cluster nodes
- Merge results

**Memory considerations:**

- BLAST databases kept in memory if possible
- Results streamed to disk to manage RAM

**Output format (ABC):**
```
protein1    protein2    95.5
protein1    protein3    87.2
protein2    protein3    92.1
```

### Stage 4: MCL Graph Clustering

**Modules:** `InflateClusters.pm`, `External/Mcl.pm`

**MCL (Markov Cluster Algorithm):**

1. Build graph from BLAST results (edges = similarities)
2. Apply MCL with inflation parameter (default: 1.5)
3. Identify dense subgraphs (ortholog groups)

**Inflation parameter:**
- **Lower** (1.2) → Larger, more permissive clusters
- **Higher** (2.0) → Smaller, stricter clusters
- **Default** (1.5) → Balanced

**Output:**
- Cluster assignments (group file)
- Each line = one cluster with member gene IDs

### Stage 5: Paralog Splitting

**Modules:** `SplitGroups.pm`, `FilterFullClusters.pm`

**Problem:** MCL may group paralogs together.

**Solution:**

1. For each cluster, check for multiple genes from same genome
2. If found, split based on additional criteria:
   - Sequence context (genomic position)
   - BLAST scores (within-genome comparisons)
3. Reassign paralogous sequences to separate clusters

**Result:** Each cluster represents orthologs, not paralogs.

### Stage 6: Annotation and Ordering

**Modules:** `AnnotateGroups.pm`, `OrderGenes.pm`, `GroupStatistics.pm`

**Tasks:**

1. **Annotate clusters:**
   - Assign representative name
   - Propagate functional annotations from GFFs
   - Calculate cluster statistics (size, frequency)

2. **Order genes:**
   - By genomic position (for core genes)
   - By frequency (for accessory genes)
   - By graph structure (connected components)

3. **Classify genes:**
   - **Core**: present in ≥99% of genomes
   - **Soft-core**: 95-99%
   - **Shell**: 15-95%
   - **Cloud**: <15%

### Stage 7: Output Generation

**Modules:** Various `Output/*.pm`, `SpreadsheetOutput.pm`

**Generate multiple output formats:**

1. **CSV** — Wide-format presence/absence table
2. **Rtab** — Binary matrix (0/1)
3. **FASTA** — Representative sequences
4. **Graphs** — Accessory/core gene graphs (DOT format)
5. **Statistics** — Summary counts and distributions

**Optional:**

- **Core alignment** (if `-e` flag used)
- **Accessory tree** (from gene content)
- **R plots** (if `-r` flag used)

## Core Components

### CommandLine Framework

**Location:** `lib/Bio/Roary/CommandLine/`

Handles:
- Argument parsing (Getopt::Long)
- Validation
- Help text
- Version information

**Pattern:**
```perl
Bio::Roary::CommandLine::Roary->new(
    args => \@ARGV,
    script_name => $0
)->run;
```

### JobRunner Framework

**Location:** `lib/Bio/Roary/JobRunner/`

**Purpose:** Abstract parallel execution across different backends.

**Supported backends:**
- **Local** — Fork/threads on single machine
- **LSF** — IBM Platform LSF cluster
- **SLURM** — Slurm Workload Manager (future)

**Usage pattern:**
```perl
my $runner = Bio::Roary::JobRunner::Local->new(
    cpus => 8
);
$runner->run_jobs(\@commands);
```

### External Tool Wrappers

**Location:** `lib/Bio/Roary/External/`

Standardized interface to external dependencies:

```perl
package Bio::Roary::External::SomeTool;
use Moose;

has 'executable' => ( is => 'ro', isa => 'Str', default => 'tool' );
has 'input' => ( is => 'ro', isa => 'Str', required => 1 );
has 'output' => ( is => 'ro', isa => 'Str', required => 1 );

sub run {
    my ($self) = @_;
    my $cmd = sprintf("%s -i %s -o %s",
        $self->executable,
        $self->input,
        $self->output
    );
    system($cmd) == 0 or die "Tool failed: $!";
}
```

**Benefits:**
- Testable (mock tool execution)
- Configurable (alternate paths)
- Error handling

## Key Data Structures

### Gene Clusters

**Internal representation:**
```perl
{
    'group_1' => {
        'genes' => ['gene_A_1', 'gene_B_1', 'gene_C_1'],
        'representative' => 'gene_A_1',
        'annotation' => 'DNA polymerase III',
        'size' => 3,
        'frequency' => 100.0  # percent
    },
    'group_2' => { ... }
}
```

### Presence/Absence Matrix

**Sparse representation** (for efficiency):
```perl
{
    'group_1' => {
        'genome_A' => ['gene_A_1'],
        'genome_B' => ['gene_B_1'],
        'genome_C' => ['gene_C_1']
    },
    'group_2' => {
        'genome_A' => ['gene_A_2', 'gene_A_2b'],  # paralogs
        'genome_B' => []  # absent
    }
}
```

### Gene-to-Genome Mapping

```perl
{
    'gene_A_1' => 'genome_A',
    'gene_B_1' => 'genome_B',
    # ...
}
```

## Dependencies

### Required External Tools

| Tool | Purpose | Version Tested |
|------|---------|----------------|
| **bedtools** | Genomic interval operations | 2.27+ |
| **cd-hit** | Pre-clustering sequences | 4.6+ |
| **BLAST+** | All-vs-all sequence comparison | 2.6+ |
| **MCL** | Graph clustering | 14-137 |
| **GNU parallel** | Job parallelization | 20160722+ |
| **MAFFT** | Multiple sequence alignment | 7.407+ |
| **PRANK** | Multiple sequence alignment | 140603+ |
| **FastTree** | Phylogenetic inference | 2.1.9+ |

### Perl Module Dependencies

**Core:**
- BioPerl — Sequence manipulation
- Moose — Object-oriented framework
- File::* — File operations
- Graph — Graph data structures
- Log::Log4perl — Logging

**Full list in:** `dist.ini` or CPAN metadata

## Performance Characteristics

### Time Complexity

**Worst case:** O(N² × M²)
- N = number of genomes
- M = average genes per genome

**With pre-clustering:** O(N × M × log(M))

**Practical scaling:**

| Genomes | Genes/genome | Time (16 cores) | Memory |
|---------|--------------|-----------------|--------|
| 10 | 3000 | 5 min | 1 GB |
| 100 | 3000 | 30 min | 2 GB |
| 500 | 3000 | 4 hrs | 8 GB |
| 1000 | 3000 | 12 hrs | 16 GB |

### Space Complexity

**Disk:**
- Input GFFs: ~1-5 MB each
- Proteome FASTA: ~1 MB per genome
- BLAST database: ~500 MB per 1000 genomes
- BLAST results: ~1-10 GB (varies widely)
- Final outputs: ~100 MB to 1 GB

**Memory:**
- Peak: During MCL clustering
- Scales with graph density (number of edges)
- Typically 1-2 GB per 100 genomes

### Bottlenecks

1. **BLAST** — Most time-consuming step
   - Mitigation: Parallelization, pre-clustering
   
2. **MCL** — Memory-intensive for large graphs
   - Mitigation: Adjust inflation, filter low-scoring edges

3. **I/O** — Reading/writing large files
   - Mitigation: Fast storage (SSD), minimize intermediate files

### Optimization Strategies

**For speed:**
- Increase threads (`-p`)
- Use MAFFT instead of PRANK (`-n`)
- Skip alignment if not needed (omit `-e`)
- Use faster file systems

**For memory:**
- Reduce dataset size
- Increase MCL inflation (smaller clusters)
- Filter BLAST results more aggressively

**For accuracy:**
- Lower identity threshold (`-i 90`)
- Adjust MCL inflation (`-iv 1.2`)
- Keep intermediate files (`-z`) for inspection

## Algorithm Variations

### Identity Thresholds

**High identity (95-99%):**
- Tight clustering
- More gene families
- Better for within-species analysis

**Low identity (80-90%):**
- Broad clustering
- Fewer gene families
- Better for multi-species/genus analysis

### Core Definitions

**Strict core (100%):**
- Only truly universal genes
- Sensitive to contamination/misassembly

**Soft core (95-99%):**
- Biologically meaningful core
- Tolerant of missing genes
- Recommended default

### MCL Inflation

**Low (1.2):**
- Larger gene families
- May include distant homologs

**High (2.0+):**
- Smaller, tighter gene families
- May split true orthologs

## Extension Points

### Adding New Aligners

Implement wrapper in `lib/Bio/Roary/External/`:

```perl
package Bio::Roary::External::MyAligner;
use Moose;
with 'Bio::Roary::AlignmentRole';  # hypothetical

sub run {
    my ($self) = @_;
    # Call aligner
    # Format output
}
```

### Custom Output Formats

Create module in `lib/Bio/Roary/Output/`:

```perl
package Bio::Roary::Output::MyFormat;
use Moose;

sub generate {
    my ($self, $groups, $genomes) = @_;
    # Create custom output
}
```

### Alternative Clustering

Replace MCL with different algorithm:

```perl
package Bio::Roary::ClusteringAlgorithm::MyMethod;
use Moose;

sub cluster {
    my ($self, $blast_results) = @_;
    # Return clusters
}
```

## Security Considerations

### Input Validation

- Sanitize file paths (prevent directory traversal)
- Validate GFF format (prevent code injection via malformed input)
- Check file sizes (prevent DoS via huge files)

### Temporary Files

- Use secure temp directories (`File::Temp`)
- Clean up on exit
- Set appropriate permissions

### External Commands

- Validate executable paths
- Escape shell arguments
- Check return codes

## Logging and Debugging

### Log Levels

- **ERROR** — Critical failures
- **WARN** — Non-fatal issues
- **INFO** — Progress messages (with `-v`)
- **DEBUG** — Detailed trace (developers)

### Debug Workflow

1. Run with `-v` for verbose output
2. Use `-z` to keep intermediate files
3. Check logs in output directory
4. Inspect BLAST results, clusters, etc.

### Common Debug Files

- `*.bls` — BLAST results
- `clustered_proteins` — MCL output
- `*.proteome.faa` — Protein sequences
- `_inflated_mcl_groups` — Post-MCL clusters

## Future Directions

Potential enhancements:

- **Scalability** — Handle 10,000+ genomes
- **Cloud-native** — Better AWS/GCP integration
- **Real-time** — Incremental updates
- **Visualization** — Integrated interactive plots
- **Annotations** — Better functional predictions
- **Containers** — Improved Docker/Singularity support

## References

- **MCL Algorithm:** van Dongen, S. (2000). Graph Clustering by Flow Simulation. PhD thesis, University of Utrecht.
- **BLAST:** Altschul et al. (1990). Basic local alignment search tool. J Mol Biol.
- **CD-HIT:** Li & Godzik (2006). Cd-hit: a fast program for clustering and comparing large sets of protein or nucleotide sequences. Bioinformatics.

## See Also

- [Development Guide](./development-guide.md) — Contributing code
- [Performance Guide](./performance.md) — Tuning and scaling
- [User Guide](./user-guide.md) — Using Roary
