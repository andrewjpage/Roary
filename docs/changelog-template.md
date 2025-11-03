# Changelog Template

Template for documenting Roary releases using [Keep a Changelog](https://keepachangelog.com/) format.

## How to Use This Template

1. Copy this template for each new release
2. Fill in version number and date
3. Categorize changes under appropriate headers
4. Keep descriptions concise but informative
5. Link to relevant issues/PRs where applicable

## Format Guidelines

- **Version numbers:** Use [Semantic Versioning](https://semver.org/) (MAJOR.MINOR.PATCH)
- **Dates:** Use ISO 8601 format (YYYY-MM-DD)
- **Categories:** Added, Changed, Deprecated, Removed, Fixed, Security
- **Ordering:** Most recent release first

## Example Changelog

---

# Changelog

All notable changes to Roary will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New features that are in development but not yet released

### Changed
- Changes to existing functionality

### Deprecated
- Features that will be removed in future versions

### Removed
- Features that have been removed

### Fixed
- Bug fixes

### Security
- Security vulnerability fixes

## [3.14.0] - YYYY-MM-DD

### Added
- New command-line flag `-x` for feature X
- Support for alternative input format Y
- Additional output file `new_output.csv` with detailed statistics
- Progress indicators during BLAST stage
- Comprehensive documentation in `docs/` directory

### Changed
- Improved performance of MCL clustering (20% faster)
- Updated default MCL inflation value from 1.5 to 1.6 for better cluster granularity
- Refactored `AnnotateGroups.pm` for code clarity
- Enhanced error messages for invalid input files

### Deprecated
- Flag `-old_flag` is deprecated and will be removed in v4.0.0
  - Use `-new_flag` instead
  - Warning will be shown if deprecated flag is used

### Fixed
- Fixed crash when processing GFF files with unusual contig names (#123)
- Corrected gene count in `summary_statistics.txt` for paralogs (#145)
- Fixed memory leak in BLAST result parsing (#156)
- Resolved issue with special characters in sample names (#178)

### Security
- Updated BioPerl dependency to address CVE-2023-XXXXX

## [3.13.0] - 2020-03-15

### Added
- Support for custom MCL inflation values via `-iv` flag
- Better handling of fragmented genomes
- Progress reporting for long-running analyses

### Changed
- Improved BLAST parallelization efficiency
- Updated documentation with additional examples
- Clearer error messages for dependency issues

### Fixed
- Fixed rare deadlock in parallel BLAST execution
- Corrected core alignment generation with MAFFT for large datasets
- Fixed issue with sample names containing spaces

## [3.12.0] - 2019-09-01

### Added
- New output file: `gene_presence_absence.Rtab.phylip` for phylogenetic tools
- Support for different translation tables via `-t` flag
- Verbose mode (`-v`) for detailed logging

### Changed
- Switched default alignment tool recommendation to MAFFT
- Improved handling of missing CDS features in GFF files

### Fixed
- Fixed incorrect gene ordering in presence/absence matrix
- Resolved issue with very long gene names
- Corrected calculation of soft-core genes

## Template for New Releases

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Added
- Bullet points for new features
- Each on its own line
- Use present tense ("Add" not "Added")

### Changed
- Changes to existing features
- Improvements to performance
- Documentation updates

### Deprecated
- Features marked for future removal
- Include migration path
- Specify version when removal will occur

### Removed
- Features that have been removed in this version
- Breaking changes
- Rationale for removal

### Fixed
- Bug fixes
- Issue number references (#123)
- Brief description of what was wrong

### Security
- CVE identifiers if applicable
- Description of vulnerability
- Credit to reporter (if appropriate)
```

## Categories Explained

### Added
For new features and functionality.

**Examples:**
- New command-line flags
- New output files
- Support for new input formats
- New dependencies or optional features

### Changed
For changes in existing functionality.

**Examples:**
- Algorithm improvements
- Performance optimizations
- Default parameter changes
- Refactored code (if user-visible)
- Updated dependencies
- Documentation improvements

### Deprecated
For soon-to-be removed features.

**Examples:**
- Command-line flags to be removed
- Output formats being phased out
- Always include:
  - What's deprecated
  - What to use instead
  - When it will be removed

### Removed
For features removed in this release.

**Examples:**
- Removed command-line flags (previously deprecated)
- Removed output formats
- Dropped support for old dependencies
- Note: Should only remove things that were deprecated in previous release

### Fixed
For bug fixes.

**Examples:**
- Crashes or errors
- Incorrect results
- Performance issues
- Memory leaks
- Include issue number if available: (#123)

### Security
For security-related changes.

**Examples:**
- Patched vulnerabilities
- Dependency updates for security
- Input validation improvements
- Should include CVE if applicable

## Version Numbering Guide

### MAJOR version (X.0.0)
Increment for incompatible changes:
- Breaking changes to command-line interface
- Incompatible output format changes
- Removal of previously deprecated features
- Major algorithmic changes affecting results

### MINOR version (0.X.0)
Increment for backwards-compatible additions:
- New features
- New command-line flags
- New output files
- Deprecation of features
- Minor algorithmic improvements

### PATCH version (0.0.X)
Increment for backwards-compatible bug fixes:
- Bug fixes
- Performance improvements (no behavior change)
- Documentation updates
- Dependency updates (if compatible)

## Writing Good Changelog Entries

### Do:
- ✅ Be concise but informative
- ✅ Use consistent tense (present tense)
- ✅ Link to issues/PRs
- ✅ Mention breaking changes clearly
- ✅ Credit contributors
- ✅ Think from user perspective

### Don't:
- ❌ Include every minor commit
- ❌ Use technical jargon unnecessarily
- ❌ Forget to date releases
- ❌ Mix different types of changes
- ❌ Leave entries vague ("Fixed bugs")

### Good Examples:
```markdown
### Added
- New `-cd` flag to customize core gene definition threshold (#234)
- Support for MAFFT alignment via `-n` flag for faster core alignment (#245)

### Fixed
- Fixed crash when GFF files contain genes without product annotations (#256)
- Corrected pan-genome size calculation for datasets with >500 genomes (#267)
```

### Bad Examples:
```markdown
### Fixed
- Fixed stuff
- Various improvements
- Bug fixes

### Added
- Updated code
```

## Maintaining the Changelog

1. **Update with each PR/commit:**
   - Add entry to `[Unreleased]` section
   - Categorize appropriately

2. **Before release:**
   - Review all entries
   - Move `[Unreleased]` to new version section
   - Add version number and date
   - Create new empty `[Unreleased]` section

3. **After release:**
   - Tag release in git
   - Update documentation
   - Announce changes

## Links Section

At the bottom of your CHANGELOG.md, maintain comparison links:

```markdown
[Unreleased]: https://github.com/user/repo/compare/v3.14.0...HEAD
[3.14.0]: https://github.com/user/repo/compare/v3.13.0...v3.14.0
[3.13.0]: https://github.com/user/repo/compare/v3.12.0...v3.13.0
[3.12.0]: https://github.com/user/repo/releases/tag/v3.12.0
```

## See Also

- [Keep a Changelog](https://keepachangelog.com/)
- [Semantic Versioning](https://semver.org/)
- [Development Guide](./development-guide.md) — Release process
