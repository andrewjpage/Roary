# License Information

## Roary License

Roary is free software, licensed under the **GNU General Public License version 3 (GPL-3.0)**.

### GPL-3.0 Summary

The GPL-3.0 license grants you the following freedoms:
- ✅ **Use** — Run the program for any purpose
- ✅ **Study** — Access and study how the program works
- ✅ **Share** — Redistribute copies to help others
- ✅ **Improve** — Modify and distribute your improvements

**Key obligations:**
- ⚠️ **Copyleft** — Derivative works must also be GPL-3.0 licensed
- ⚠️ **Source code** — You must provide source code when distributing
- ⚠️ **License notice** — Include copy of license and copyright notices
- ⚠️ **State changes** — Document modifications you make

### Full License Text

The complete GPL-3.0 license is available at:
- In repository: [GPL-LICENSE](../GPL-LICENSE)
- Online: [https://www.gnu.org/licenses/gpl-3.0.html](https://www.gnu.org/licenses/gpl-3.0.html)

### Copyright

```
Copyright (C) Wellcome Trust Sanger Institute
Copyright (C) Contributors (see AUTHORS file)
```

## Dependencies and Third-Party Licenses

Roary depends on several external tools and libraries. When using Roary, you should be aware of their licenses:

### Core Dependencies

#### BioPerl
- **License:** Perl Artistic License / GPL-1.0-or-later
- **URL:** [https://bioperl.org/](https://bioperl.org/)
- **Compatible:** Yes (GPL-compatible)

#### BLAST+ (NCBI)
- **License:** Public Domain
- **URL:** [https://blast.ncbi.nlm.nih.gov/](https://blast.ncbi.nlm.nih.gov/)
- **Compatible:** Yes

#### MCL
- **License:** GPL-3.0-or-later
- **URL:** [https://micans.org/mcl/](https://micans.org/mcl/)
- **Compatible:** Yes

#### CD-HIT
- **License:** GPL-2.0-or-later
- **URL:** [http://weizhongli-lab.org/cd-hit/](http://weizhongli-lab.org/cd-hit/)
- **Compatible:** Yes (GPL-2.0 is compatible with GPL-3.0)

#### GNU Parallel
- **License:** GPL-3.0-or-later
- **URL:** [https://www.gnu.org/software/parallel/](https://www.gnu.org/software/parallel/)
- **Compatible:** Yes

#### bedtools
- **License:** MIT License
- **URL:** [https://bedtools.readthedocs.io/](https://bedtools.readthedocs.io/)
- **Compatible:** Yes (MIT is GPL-compatible)

### Optional Dependencies

#### MAFFT
- **License:** BSD License
- **URL:** [https://mafft.cbrc.jp/alignment/software/](https://mafft.cbrc.jp/alignment/software/)
- **Compatible:** Yes (BSD is GPL-compatible)

#### PRANK
- **License:** GPL-3.0
- **URL:** [http://wasabiapp.org/software/prank/](http://wasabiapp.org/software/prank/)
- **Compatible:** Yes

#### FastTree
- **License:** GPL-2.0-or-later
- **URL:** [http://www.microbesonline.org/fasttree/](http://www.microbesonline.org/fasttree/)
- **Compatible:** Yes

#### Prokka
- **License:** GPL-3.0
- **URL:** [https://github.com/tseemann/prokka](https://github.com/tseemann/prokka)
- **Compatible:** Yes

### Perl Module Dependencies

Most Perl modules used by Roary are dual-licensed under:
- **Perl Artistic License**
- **GPL-1.0-or-later**

Both licenses are GPL-3.0 compatible.

Key Perl modules:
- Moose — Perl Artistic / GPL-1.0
- BioPerl — Perl Artistic / GPL-1.0
- Graph — Perl Artistic / GPL-1.0

## Contributed Scripts

### roary_plots.py (Python Visualization)

Located in `contrib/roary_plots/`

- **License:** GPL-3.0 (same as Roary)
- **Dependencies:**
  - Python 3
  - NumPy (BSD License)
  - Pandas (BSD License)
  - Matplotlib (PSF-based license)
  - Seaborn (BSD License)
  - Biopython (BSD-like license)

All dependencies are GPL-compatible.

### R Scripts

R scripts included in Roary:
- **License:** GPL-3.0
- **Dependencies:** R packages typically GPL-2.0/GPL-3.0 or compatible

## Using Roary in Your Projects

### Academic Research

✅ **Allowed:**
- Use Roary in your research
- Publish results in papers
- Share modified versions with colleagues
- Include in thesis/dissertation

**Requirements:**
- Cite the Roary paper (see [citation.md](./citation.md))
- If modified, state changes and provide source

### Commercial Use

✅ **Allowed:**
- Use Roary in commercial projects
- Integrate into commercial pipelines
- Offer services using Roary

**Requirements:**
- Comply with GPL-3.0 terms
- If distributing Roary (modified or not), must provide source code
- Cannot relicense under proprietary terms
- Must keep GPL-3.0 license

### Modifying Roary

✅ **Allowed:**
- Modify source code for your needs
- Add new features
- Fix bugs
- Optimize performance

**Requirements if distributing:**
- License modifications under GPL-3.0
- Provide source code
- Document changes
- Include original copyright notices

**Not required if:**
- Using privately (not distributing)
- Running on your own servers (for your own use)

### Creating Derivatives

✅ **Allowed:**
- Create derivative works
- Fork the project
- Incorporate into larger systems

**Requirements:**
- Derivative must be GPL-3.0 (copyleft)
- Provide source code when distributing
- Credit original authors
- Cannot add additional restrictions

## License Compatibility

### GPL-Compatible Licenses

You can combine Roary with software under these licenses:
- ✅ MIT
- ✅ BSD (2-clause, 3-clause)
- ✅ Apache 2.0 (one-way compatible)
- ✅ LGPL
- ✅ Public Domain
- ✅ Other GPL versions (2.0, 3.0)

### Incompatible Licenses

Cannot combine with:
- ❌ Proprietary/closed-source software (in distributed form)
- ❌ Some copyleft licenses (e.g., MPL in some cases)

## Distributing Roary

### If You Distribute Roary:

**You must:**
1. Include complete source code (or offer to provide it)
2. Include copy of GPL-3.0 license
3. Include copyright notices
4. Document any changes you made
5. License the entire work under GPL-3.0

**You cannot:**
1. Remove or hide copyright notices
2. Add additional restrictions
3. Claim it as your own original work
4. Relicense under proprietary terms

### Docker Images

Docker images containing Roary:
- Must include license information
- Should include link to source code
- Can be distributed (GPL allows this)
- Dockerfile should be available

Example:
```dockerfile
# Include license
COPY GPL-LICENSE /usr/share/doc/roary/

# Label with metadata
LABEL org.opencontainers.image.licenses="GPL-3.0"
LABEL org.opencontainers.image.source="https://github.com/sanger-pathogens/Roary"
```

## Documentation License

These documentation files:
- Part of Roary distribution
- Covered by GPL-3.0 license
- May be freely shared and modified under GPL-3.0 terms

## Disclaimer

```
This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.
```

**In plain English:**
- Software is provided "as-is"
- No warranty for fitness, merchantability, or non-infringement
- Authors not liable for damages
- Use at your own risk

## Getting Permission

For uses not covered by GPL-3.0 (e.g., proprietary licensing):
- Contact Wellcome Trust Sanger Institute
- May require separate commercial license
- Note: This is rare; GPL-3.0 is very permissive

## Questions About Licensing

### Q: Can I use Roary in my company?
**A:** Yes! GPL-3.0 allows commercial use.

### Q: Do I need to release my data/results?
**A:** No. GPL applies to software, not data produced by the software.

### Q: Can I offer Roary as a web service?
**A:** Yes. Running on your server doesn't count as "distribution."

### Q: Can I modify Roary for internal use?
**A:** Yes. No requirement to share modifications unless you distribute them.

### Q: Can I include Roary in a larger software package?
**A:** Yes, but the combined work must be GPL-3.0 licensed.

### Q: Can I publish a paper using Roary results?
**A:** Yes! Just cite the Roary paper properly.

## Legal Notice

This is a summary for convenience. The legally binding terms are in the full GPL-3.0 license text. In case of conflict, the full license takes precedence.

## Contributing

By contributing to Roary, you agree:
- Your contributions will be licensed under GPL-3.0
- You have the right to contribute the code
- You grant necessary rights for inclusion

See [Development Guide](./development-guide.md) for contribution process.

## Resources

- **GPL-3.0 Full Text:** [https://www.gnu.org/licenses/gpl-3.0.html](https://www.gnu.org/licenses/gpl-3.0.html)
- **GPL FAQ:** [https://www.gnu.org/licenses/gpl-faq.html](https://www.gnu.org/licenses/gpl-faq.html)
- **Choose a License:** [https://choosealicense.com/licenses/gpl-3.0/](https://choosealicense.com/licenses/gpl-3.0/)
- **OSI Approved:** [https://opensource.org/licenses/GPL-3.0](https://opensource.org/licenses/GPL-3.0)

## See Also

- [Citation Guide](./citation.md) — How to cite Roary
- [Development Guide](./development-guide.md) — Contributing code
- [README](../README.md) — Main repository readme
