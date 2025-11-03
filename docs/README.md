# Roary Documentation

Welcome! This repository contains an expanded documentation set for **Roary** — a rapid, large-scale prokaryote pan-genome pipeline written primarily in **Perl**. The docs are designed for three audiences:

* **Users**: install, run, and interpret outputs
* **Operators**: reproducible SOPs for analysis in lab/cluster environments
* **Developers**: architecture, contribution, and testing guidance

## Quick Start

New to Roary? Follow this path:

1. **[Quickstart Guide](./quickstart.md)** — Get up and running in minutes
2. **[User Guide](./user-guide.md)** — Complete reference for day-to-day use
3. **[Examples](./examples.md)** — Real-world analysis patterns

## Contents

### For Users

* **[quickstart.md](./quickstart.md)** – A two-page starter with copy-pastable commands
* **[user-guide.md](./user-guide.md)** – Installation, CLI reference, inputs/outputs, recipes, tips
* **[examples.md](./examples.md)** – Real-world analysis patterns & questions you can answer
* **[troubleshooting.md](./troubleshooting.md)** – Common pitfalls and fixes
* **[faq.md](./faq.md)** – Short answers to frequent questions

### For Operators

* **[work-instruction.md](./work-instruction.md)** – Step-by-step SOP for production runs
* **[reproducibility.md](./reproducibility.md)** – Conda/Docker, seeds, artefact capture
* **[performance.md](./performance.md)** – Tuning CPU/RAM/flags, scaling guidance

### For Developers

* **[development-guide.md](./development-guide.md)** – Code structure, tests, style, release workflow
* **[architecture.md](./architecture.md)** – High-level design, key dependencies, data flow

### Reference

* **[citation.md](./citation.md)** – How to cite Roary and related tools
* **[license.md](./license.md)** – Notes on GPL-3.0 and third-party assets
* **[references.md](./references.md)** – Key references and learning resources
* **[changelog-template.md](./changelog-template.md)** – Template for future releases

## About Roary

Roary is a high-speed stand-alone pan-genome pipeline that takes annotated assemblies in GFF3 format (produced by Prokka) and calculates the pan-genome. Using a standard desktop PC, it can analyse datasets with thousands of samples, something which is computationally infeasible with existing methods, without compromising the quality of the results.

**Primary publication:** Page AJ, et al. (2015) Roary: rapid large-scale prokaryote pan genome analysis. *Bioinformatics*, 31(22):3691-3693. [doi:10.1093/bioinformatics/btv421](http://dx.doi.org/10.1093/bioinformatics/btv421)

## Support

Please note that the Roary team currently does not have the resources to provide active support. However, the community may be able to help you at the [GitHub issues page](https://github.com/sanger-pathogens/Roary/issues).

## Contributing

Contributions are welcome! Please see the [Development Guide](./development-guide.md) for details on code structure, testing, and contribution guidelines.
