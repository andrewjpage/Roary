# Citation Guide

How to properly cite Roary and related tools.

## Primary Roary Citation

If you use Roary in your research, please cite the original publication:

### Citation

```
Page AJ, Cummins CA, Hunt M, Wong VK, Reuter S, Holden MTG, Fookes M, Falush D, 
Keane JA, Parkhill J. Roary: rapid large-scale prokaryote pan genome analysis. 
Bioinformatics. 2015 Nov 15;31(22):3691-3. doi: 10.1093/bioinformatics/btv421. 
Epub 2015 Jul 20. PMID: 26198102; PMCID: PMC4817141.
```

### BibTeX

```bibtex
@article{page2015roary,
  title={Roary: rapid large-scale prokaryote pan genome analysis},
  author={Page, Andrew J and Cummins, Carla A and Hunt, Martin and Wong, Vanessa K and Reuter, Sandra and Holden, Matthew TG and Fookes, Maria and Falush, Daniel and Keane, Jacqueline A and Parkhill, Julian},
  journal={Bioinformatics},
  volume={31},
  number={22},
  pages={3691--3693},
  year={2015},
  publisher={Oxford University Press},
  doi={10.1093/bioinformatics/btv421},
  pmid={26198102},
  pmcid={PMC4817141}
}
```

### DOI

[https://doi.org/10.1093/bioinformatics/btv421](https://doi.org/10.1093/bioinformatics/btv421)

### PubMed

[https://pubmed.ncbi.nlm.nih.gov/26198102/](https://pubmed.ncbi.nlm.nih.gov/26198102/)

## Citing Dependencies

When using Roary, you should also cite the key tools it depends on. The specific tools to cite depend on your analysis parameters.

### Essential Dependencies

#### Prokka (Genome Annotation)

If you used Prokka to generate input GFF files:

```
Seemann T. Prokka: rapid prokaryotic genome annotation. Bioinformatics. 2014 Jul 15;
30(14):2068-9. doi: 10.1093/bioinformatics/btu153. Epub 2014 Mar 18. PMID: 24642063.
```

**BibTeX:**
```bibtex
@article{seemann2014prokka,
  title={Prokka: rapid prokaryotic genome annotation},
  author={Seemann, Torsten},
  journal={Bioinformatics},
  volume={30},
  number={14},
  pages={2068--2069},
  year={2014},
  publisher={Oxford University Press},
  doi={10.1093/bioinformatics/btu153}
}
```

#### BLAST+

```
Camacho C, Coulouris G, Avagyan V, Ma N, Papadopoulos J, Bealer K, Madden TL. 
BLAST+: architecture and applications. BMC Bioinformatics. 2009 Dec 15;10:421. 
doi: 10.1186/1471-2105-10-421. PMID: 20003500; PMCID: PMC2803857.
```

#### MCL (Graph Clustering)

```
van Dongen S. Graph clustering by flow simulation. PhD thesis, University of Utrecht, 
The Netherlands; 2000.
```

**Or for MCL usage:**
```
Enright AJ, Van Dongen S, Ouzounis CA. An efficient algorithm for large-scale 
detection of protein families. Nucleic Acids Res. 2002 Apr 1;30(7):1575-84. 
doi: 10.1093/nar/30.7.1575. PMID: 11917018; PMCID: PMC101833.
```

#### CD-HIT

```
Li W, Godzik A. Cd-hit: a fast program for clustering and comparing large sets of 
protein or nucleotide sequences. Bioinformatics. 2006 Jul 1;22(13):1658-9. 
doi: 10.1093/bioinformatics/btl158. Epub 2006 May 14. PMID: 16731699.
```

### Alignment Tools (if used)

#### MAFFT (if using `-n` flag)

```
Katoh K, Standley DM. MAFFT multiple sequence alignment software version 7: 
improvements in performance and usability. Mol Biol Evol. 2013 Apr;30(4):772-80. 
doi: 10.1093/molbev/mst010. Epub 2013 Jan 16. PMID: 23329690; PMCID: PMC3603318.
```

**BibTeX:**
```bibtex
@article{katoh2013mafft,
  title={MAFFT multiple sequence alignment software version 7: improvements in 
         performance and usability},
  author={Katoh, Kazutaka and Standley, Daron M},
  journal={Molecular biology and evolution},
  volume={30},
  number={4},
  pages={772--780},
  year={2013},
  publisher={Oxford University Press},
  doi={10.1093/molbev/mst010}
}
```

#### PRANK (if using `-e` without `-n`)

```
Löytynoja A, Goldman N. An algorithm for progressive multiple alignment of sequences 
with insertions. Proc Natl Acad Sci U S A. 2005 Jul 5;102(30):10557-62. 
doi: 10.1073/pnas.0409137102. Epub 2005 Jun 27. PMID: 15983372; PMCID: PMC1180742.
```

### Phylogenetic Tools (if used)

#### FastTree

```
Price MN, Dehal PS, Arkin AP. FastTree 2--approximately maximum-likelihood trees 
for large alignments. PLoS One. 2010 Mar 10;5(3):e9490. 
doi: 10.1371/journal.pone.0009490. PMID: 20224823; PMCID: PMC2835736.
```

**BibTeX:**
```bibtex
@article{price2010fasttree,
  title={FastTree 2--approximately maximum-likelihood trees for large alignments},
  author={Price, Morgan N and Dehal, Paramvir S and Arkin, Adam P},
  journal={PloS one},
  volume={5},
  number={3},
  pages={e9490},
  year={2010},
  publisher={Public Library of Science San Francisco, USA},
  doi={10.1371/journal.pone.0009490}
}
```

#### IQ-TREE

If you used IQ-TREE to infer phylogeny from core alignment:

```
Nguyen LT, Schmidt HA, von Haeseler A, Minh BQ. IQ-TREE: a fast and effective 
stochastic algorithm for estimating maximum-likelihood phylogenies. 
Mol Biol Evol. 2015 Jan;32(1):268-74. doi: 10.1093/molbev/msu300. 
Epub 2014 Nov 3. PMID: 25371430; PMCID: PMC4271533.
```

### Visualization Tools (if used)

#### Phandango

```
Hadfield J, Croucher NJ, Goater RJ, Abudahab K, Aanensen DM, Harris SR. 
Phandango: an interactive viewer for bacterial population genomics. 
Bioinformatics. 2018 Jan 15;34(2):292-293. doi: 10.1093/bioinformatics/btx610. 
PMID: 29028899; PMCID: PMC5860089.
```

**BibTeX:**
```bibtex
@article{hadfield2018phandango,
  title={Phandango: an interactive viewer for bacterial population genomics},
  author={Hadfield, James and Croucher, Nicholas J and Goater, Richard J and 
          Abudahab, Khalil and Aanensen, David M and Harris, Simon R},
  journal={Bioinformatics},
  volume={34},
  number={2},
  pages={292--293},
  year={2018},
  publisher={Oxford University Press},
  doi={10.1093/bioinformatics/btx610}
}
```

#### Roary Plots

If you used the Python plotting scripts from `contrib/roary_plots/`:

```
roary_plots.py is distributed as part of Roary [cite Roary paper]
```

### GWAS Tools (if used)

#### pyseer

```
Lees JA, Galardini M, Bentley SD, Weiser JN, Corander J. pyseer: a comprehensive 
tool for microbial pangenome-wide association studies. Bioinformatics. 2018 
Dec 15;34(24):4310-4312. doi: 10.1093/bioinformatics/bty539. PMID: 30535304; 
PMCID: PMC6289099.
```

### Other Tools

#### Gubbins (Recombination Detection)

```
Croucher NJ, Page AJ, Connor TR, et al. Rapid phylogenetic analysis of large 
samples of recombinant bacterial whole genome sequences using Gubbins. 
Nucleic Acids Res. 2015 Feb 18;43(3):e15. doi: 10.1093/nar/gku1196. 
Epub 2014 Nov 20. PMID: 25414349; PMCID: PMC4330336.
```

#### Snippy (Variant Calling)

```
Seemann T. Snippy: rapid haploid variant calling and core genome alignment. 
Available from: https://github.com/tseemann/snippy
```

## Example Methods Section

Here's an example of how to cite Roary and dependencies in a methods section:

### Example 1: Basic Pan-Genome Analysis

```
Genome assemblies were annotated using Prokka v1.14.6 (Seemann, 2014) with default 
parameters. Pan-genome analysis was performed using Roary v3.13.0 (Page et al., 2015) 
with BLASTP identity threshold of 95% and core gene definition of 99% of isolates. 
Roary uses CD-HIT (Li & Godzik, 2006), BLAST+ (Camacho et al., 2009), and MCL 
(Enright et al., 2002) for gene clustering. Core gene alignment was generated using 
MAFFT v7.475 (Katoh & Standley, 2013). A maximum-likelihood phylogenetic tree was 
inferred from the core genome alignment using IQ-TREE v2.0 (Nguyen et al., 2015) 
with 1000 bootstrap replicates. Results were visualized using Phandango 
(Hadfield et al., 2018).
```

### Example 2: Pan-GWAS Study

```
Pan-genome analysis was conducted using Roary v3.13.0 (Page et al., 2015) on 
GFF3 files generated by Prokka v1.14.6 (Seemann, 2014). The gene presence/absence 
matrix was used as input for genome-wide association analysis with pyseer v1.3.9 
(Lees et al., 2018) to identify genes associated with antimicrobial resistance 
phenotypes, accounting for population structure using a phylogenetic tree inferred 
from the core genome alignment.
```

### Example 3: Outbreak Investigation

```
Annotated genomes were analyzed with Roary v3.13.0 (Page et al., 2015) to determine 
the pan-genome. Core genome alignment was generated using MAFFT (Katoh & Standley, 
2013) and phylogenetic relationships inferred with FastTree v2.1.10 (Price et al., 
2010). Recombination was detected and removed using Gubbins v2.4.1 (Croucher et al., 
2015). The final phylogeny and gene presence/absence patterns were visualized in 
Phandango (Hadfield et al., 2018).
```

## Software Version Reporting

Always report the versions of software used. Obtain Roary version:

```bash
roary -w
```

Check dependency versions:

```bash
roary -a
```

Example version reporting:
```
Analysis was performed using Roary v3.13.0 with the following dependencies: 
Prokka v1.14.6, BLAST+ v2.10.1, MCL v14.137, CD-HIT v4.8.1, MAFFT v7.475, 
FastTree v2.1.10.
```

## Data Citation

If you deposit pan-genome results in a repository, cite the DOI:

```
Pan-genome data are available from [Repository] under accession [ID] 
(DOI: 10.xxxx/xxxxx).
```

Example repositories:
- **Zenodo** — General scientific data
- **FigShare** — Figures and supplementary data
- **Dryad** — Research data
- **GitHub** — Code and workflows

## Citing This Documentation

If you reference these documentation files:

```
Roary Documentation. Available from: 
https://github.com/sanger-pathogens/Roary/tree/master/docs
```

## Acknowledgments

Consider acknowledging:
- Funding sources
- Computing infrastructure
- Roary developers and community
- Data providers

Example:
```
We thank the Roary development team for providing this tool and the bioinformatics 
community for ongoing support and contributions.
```

## See Also

- [User Guide](./user-guide.md) — Complete reference
- [Examples](./examples.md) — Real-world use cases
- [References](./references.md) — Additional reading
