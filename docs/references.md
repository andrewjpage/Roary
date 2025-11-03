# References and Resources

Key references, learning resources, and related tools for pan-genome analysis with Roary.

## Primary Literature

### Roary

**Original publication:**
```
Page AJ, Cummins CA, Hunt M, Wong VK, Reuter S, Holden MTG, Fookes M, Falush D, 
Keane JA, Parkhill J. Roary: rapid large-scale prokaryote pan genome analysis. 
Bioinformatics. 2015;31(22):3691-3693. doi:10.1093/bioinformatics/btv421
```
- [Full text (Open Access)](https://doi.org/10.1093/bioinformatics/btv421)
- [PubMed](https://pubmed.ncbi.nlm.nih.gov/26198102/)

**Key findings:**
- Processes 1000s of genomes on desktop hardware
- Orders of magnitude faster than existing tools
- Maintains accuracy comparable to computationally intensive methods

## Pan-Genome Concepts

### Foundational Papers

**Tettelin et al. (2005) — First bacterial pan-genome**
```
Tettelin H, et al. Genome analysis of multiple pathogenic isolates of Streptococcus 
agalactiae: implications for the microbial "pan-genome". 
Proc Natl Acad Sci USA. 2005;102(39):13950-13955.
```
- Introduced pan-genome concept for bacteria
- Defined core vs. accessory genome
- Described open vs. closed pan-genomes

**Medini et al. (2005) — Pan-genome analysis**
```
Medini D, et al. The microbial pan-genome.
Curr Opin Genet Dev. 2005;15(6):589-594.
```
- Theoretical framework for pan-genomics
- Evolutionary implications

### Pan-Genome Reviews

**Vernikos et al. (2015)**
```
Vernikos G, Medini D, Riley DR, Tettelin H. Ten years of pan-genome analyses.
Curr Opin Microbiol. 2015;23:148-154.
```

**Brockhurst et al. (2019)**
```
Brockhurst MA, et al. The ecology and evolution of pangenomes.
Curr Biol. 2019;29(20):R1094-R1103.
```

**McInerney et al. (2017)**
```
McInerney JO, et al. Why prokaryotes have pangenomes.
Nat Microbiol. 2017;2:17040.
```

## Key Dependencies

### Prokka (Annotation)

```
Seemann T. Prokka: rapid prokaryotic genome annotation.
Bioinformatics. 2014;30(14):2068-2069.
```
- [GitHub](https://github.com/tseemann/prokka)
- [Publication](https://doi.org/10.1093/bioinformatics/btu153)

### BLAST

```
Altschul SF, et al. Basic local alignment search tool.
J Mol Biol. 1990;215(3):403-410.

Camacho C, et al. BLAST+: architecture and applications.
BMC Bioinformatics. 2009;10:421.
```
- [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/)

### MCL

```
van Dongen S. Graph clustering by flow simulation. 
PhD thesis, University of Utrecht, 2000.

Enright AJ, Van Dongen S, Ouzounis CA. An efficient algorithm for large-scale 
detection of protein families. Nucleic Acids Res. 2002;30(7):1575-1584.
```
- [MCL website](https://micans.org/mcl/)

### CD-HIT

```
Li W, Godzik A. Cd-hit: a fast program for clustering and comparing large sets 
of protein or nucleotide sequences. Bioinformatics. 2006;22(13):1658-1659.
```
- [CD-HIT website](http://weizhongli-lab.org/cd-hit/)

### MAFFT

```
Katoh K, Standley DM. MAFFT multiple sequence alignment software version 7: 
improvements in performance and usability. Mol Biol Evol. 2013;30(4):772-780.
```
- [MAFFT website](https://mafft.cbrc.jp/alignment/software/)

## Related Tools

### Other Pan-Genome Tools

**PanOCT**
```
Fouts DE, et al. PanOCT: automated clustering of orthologs using conserved gene 
neighborhood for pan-genomic analysis of bacterial strains and closely related species.
Nucleic Acids Res. 2012;40(22):e172.
```

**PGAP (Pan-Genome Analysis Pipeline)**
```
Zhao Y, et al. PGAP: pan-genomes analysis pipeline.
Bioinformatics. 2012;28(3):416-418.
```

**Panaroo (Roary successor)**
```
Tonkin-Hill G, et al. Producing polished prokaryotic pangenomes with the Panaroo 
pipeline. Genome Biol. 2020;21(1):180.
```
- [GitHub](https://github.com/gtonkinhill/panaroo)
- More sophisticated graph-based approach
- Better handling of annotation errors

**PPanGGOLiN**
```
Gautreau G, et al. PPanGGOLiN: Depicting microbial diversity via a partitioned 
pangenome graph. PLoS Comput Biol. 2020;16(3):e1007732.
```
- [GitHub](https://github.com/labgem/PPanGGOLiN)
- Graph-based pan-genome partitioning

### Visualization Tools

**Phandango**
```
Hadfield J, et al. Phandango: an interactive viewer for bacterial population genomics.
Bioinformatics. 2018;34(2):292-293.
```
- [Website](https://phandango.net/)
- [GitHub](https://github.com/jameshadfield/phandango)

**Anvi'o**
```
Eren AM, et al. Anvi'o: an advanced analysis and visualization platform for 'omics data.
PeerJ. 2015;3:e1319.
```
- [Website](https://merenlab.org/software/anvio/)

**microreact**
```
Argimón S, et al. Microreact: visualizing and sharing data for genomic epidemiology 
and phylogeography. Microb Genom. 2016;2(11):e000093.
```
- [Website](https://microreact.org/)

### GWAS Tools

**pyseer**
```
Lees JA, et al. pyseer: a comprehensive tool for microbial pangenome-wide association 
studies. Bioinformatics. 2018;34(24):4310-4312.
```
- [GitHub](https://github.com/mgalardini/pyseer)
- [Documentation](https://pyseer.readthedocs.io/)

**treeWAS**
```
Collins C, Didelot X. A phylogenetic method to perform genome-wide association studies 
in microbes that accounts for population structure and recombination.
PLoS Comput Biol. 2018;14(2):e1005958.
```

**SCOARY**
```
Brynildsrud O, et al. Rapid scoring of genes in microbial pan-genome-wide association 
studies with Scoary. Genome Biol. 2016;17(1):238.
```
- [GitHub](https://github.com/AdmiralenOla/Scoary)

### Phylogenomics Tools

**Gubbins (Recombination)**
```
Croucher NJ, et al. Rapid phylogenetic analysis of large samples of recombinant 
bacterial whole genome sequences using Gubbins. Nucleic Acids Res. 2015;43(3):e15.
```
- [GitHub](https://github.com/sanger-pathogens/gubbins)

**Snippy (Variant Calling)**
```
Seemann T. Snippy: rapid haploid variant calling and core genome alignment.
```
- [GitHub](https://github.com/tseemann/snippy)

**IQ-TREE**
```
Nguyen LT, et al. IQ-TREE: a fast and effective stochastic algorithm for estimating 
maximum-likelihood phylogenies. Mol Biol Evol. 2015;32(1):268-274.
```
- [Website](http://www.iqtree.org/)

**FastTree**
```
Price MN, Dehal PS, Arkin AP. FastTree 2--approximately maximum-likelihood trees 
for large alignments. PLoS One. 2010;5(3):e9490.
```
- [Website](http://www.microbesonline.org/fasttree/)

### Functional Annotation

**eggNOG-mapper**
```
Huerta-Cepas J, et al. eggNOG 5.0: a hierarchical, functionally and phylogenetically 
annotated orthology resource based on 5090 organisms and 2502 viruses.
Nucleic Acids Res. 2019;47(D1):D309-D314.
```

**InterProScan**
```
Jones P, et al. InterProScan 5: genome-scale protein function classification.
Bioinformatics. 2014;30(9):1236-1240.
```

## Tutorials and Guides

### Official Resources

**Roary Website**
- [http://sanger-pathogens.github.io/Roary/](http://sanger-pathogens.github.io/Roary/)
- Installation guides
- Usage examples

**Roary GitHub**
- [https://github.com/sanger-pathogens/Roary](https://github.com/sanger-pathogens/Roary)
- Source code
- Issue tracker
- Contributions

### Training Materials

**Sanger Pathogen Informatics Training**
- [GitHub Repository](https://github.com/sanger-pathogens/pathogen-informatics-training)
- Jupyter notebooks with worked examples
- Covers Roary and related tools

**CLIMB (Cloud Infrastructure for Microbial Bioinformatics)**
- [Website](https://www.climb.ac.uk/)
- Virtual training environments
- Bacterial genomics tutorials

**Coursera: Bacterial Genomes**
- Various courses on bacterial genomics
- Include pan-genome analysis modules

### Community Resources

**Biostars**
- [https://www.biostars.org/](https://www.biostars.org/)
- Q&A forum with Roary tag
- Community-driven support

**SEQanswers**
- [http://seqanswers.com/](http://seqanswers.com/)
- Sequencing and analysis discussions

**Reddit: r/bioinformatics**
- [https://www.reddit.com/r/bioinformatics/](https://www.reddit.com/r/bioinformatics/)
- General bioinformatics discussion

## Books

**Genomic and Molecular Epidemiology of Bacterial Pathogens**
```
Tang Y, et al. (editors). Genomic Epidemiology of Bacterial Pathogens: Methods and 
Protocols. Springer, 2018.
```

**Horizontal Gene Transfer**
```
Francino MP (editor). Horizontal Gene Transfer in Microorganisms. 
Caister Academic Press, 2012.
```

**Bacterial Pangenomics**
```
Tettelin H, Medini D (editors). The Pangenome: Diversity, Dynamics and Evolution of 
Genomes. Springer, 2020.
```

## Databases

**NCBI**
- [GenBank](https://www.ncbi.nlm.nih.gov/genbank/)
- [RefSeq](https://www.ncbi.nlm.nih.gov/refseq/)
- [SRA](https://www.ncbi.nlm.nih.gov/sra)

**ENA (European Nucleotide Archive)**
- [https://www.ebi.ac.uk/ena](https://www.ebi.ac.uk/ena)

**PATRIC**
- [https://www.patricbrc.org/](https://www.patricbrc.org/)
- Pathogen bioinformatics resource

**PubMLST**
- [https://pubmlst.org/](https://pubmlst.org/)
- Bacterial typing databases

**CARD (Antibiotic Resistance)**
- [https://card.mcmaster.ca/](https://card.mcmaster.ca/)

**VFDB (Virulence Factors)**
- [http://www.mgc.ac.cn/VFs/](http://www.mgc.ac.cn/VFs/)

## Software Repositories

**Bioconda**
- [https://bioconda.github.io/](https://bioconda.github.io/)
- Package manager for bioinformatics
- Roary available via Bioconda

**BioContainers**
- [https://biocontainers.pro/](https://biocontainers.pro/)
- Docker/Singularity containers
- Pre-built Roary images

## Workflows and Pipelines

**Bacterial Genomics Pipelines**
- Nullarbor (Snippy-based)
- TORMES (comprehensive analysis)
- Bactopia (Nextflow-based)

**Galaxy**
- [https://usegalaxy.org/](https://usegalaxy.org/)
- Roary available in Galaxy toolshed
- Web-based workflow platform

## Standards and Best Practices

**NCBI Assembly Standards**
```
Kitts PA, et al. Assembly: a resource for assembled genomes at NCBI.
Nucleic Acids Res. 2016;44(D1):D73-D80.
```

**Minimum Information Standards**
- MIGS/MIMS (Genomic/Metagenomic sequences)
- MIMARKS (Marker genes)

**Data Deposition**
- ENA submission guidelines
- NCBI GenBank submission
- Zenodo for supplementary data

## Conferences and Workshops

**Annual Meetings with Pan-Genome Content:**
- ASM Microbe
- ECCMID (European Congress of Clinical Microbiology)
- ABPHM (Applied Bioinformatics and Public Health Microbiology)
- Microbial Genomics (Wellcome Trust)

**Workshops:**
- Pathogen Informatics courses (Wellcome Sanger Institute)
- EMBO courses on bacterial genomics
- Various university-hosted workshops

## Mailing Lists and Forums

**Roary Users**
- GitHub Discussions (when available)
- GitHub Issues for bug reports

**General Bioinformatics**
- Bioconductor mailing lists
- BioPerl mailing lists

## Video Tutorials

**YouTube Channels:**
- "Applied Bioinformatics" channel
- Various university lectures on bacterial genomics
- Conference talks featuring Roary

**Webinars:**
- Sanger Institute webinar series
- EMBL-EBI training webinars

## Related Projects

**Wellcome Sanger Institute Pathogen Informatics**
- [https://www.sanger.ac.uk/science/groups/pathogen-informatics](https://www.sanger.ac.uk/science/groups/pathogen-informatics)
- Development team for Roary and related tools

**Centre for Genomic Pathogen Surveillance**
- [https://www.pathogensurveillance.net/](https://www.pathogensurveillance.net/)
- Global genomic surveillance resources

## Updates and News

**Twitter/X:**
- Follow bioinformatics researchers
- #pangenome hashtag
- #genomics hashtag

**Blogs:**
- Wellcome Sanger Institute blog
- The Molecular Ecologist
- Various bioinformatics researcher blogs

## Contributing to This List

This reference list is maintained in the Roary repository. To suggest additions:
1. Open an issue or pull request on GitHub
2. Include full citation information
3. Explain relevance to pan-genome analysis

## See Also

- [Citation Guide](./citation.md) — How to cite Roary
- [User Guide](./user-guide.md) — Using Roary
- [Examples](./examples.md) — Real-world use cases
