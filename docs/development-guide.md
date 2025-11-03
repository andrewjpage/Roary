# Development Guide

Information for developers contributing to Roary or extending its functionality.

## Getting Started

### Prerequisites

- Perl 5.14 or later
- Git
- Familiarity with Perl, BioPerl, and bioinformatics workflows

### Clone and Setup

```bash
# Clone the repository
git clone https://github.com/sanger-pathogens/Roary.git
cd Roary

# Install Perl dependencies
cpanm --installdeps .

# Add to PATH for development
export PATH=$PATH:$(pwd)/bin
export PERL5LIB=$PERL5LIB:$(pwd)/lib
```

## Repository Structure

```
Roary/
├── bin/                    # User-facing executables
│   ├── roary              # Main entry point
│   ├── query_pan_genome   # Query utility
│   └── ...                # Other utilities
├── lib/                    # Core Perl modules
│   └── Bio/Roary/         # Main package namespace
│       ├── CommandLine/   # CLI handling
│       ├── External/      # External tool wrappers
│       ├── JobRunner/     # Parallel execution
│       └── *.pm           # Core modules
├── contrib/               # Additional utilities
│   ├── roary_plots/       # Python plotting scripts
│   └── roary2svg/         # SVG visualization
├── t/                     # Tests
│   ├── Bio/               # Module tests
│   ├── bin/               # Script tests
│   ├── data/              # Test fixtures
│   └── *.t                # Test files
├── docs/                  # Documentation (this directory)
├── dist.ini               # Dist::Zilla configuration
├── CHANGELOG.md           # Version history
└── README.md              # Main readme

```

## Code Organization

### Entry Points (`bin/`)

Main scripts that users invoke:

- **`roary`** — Primary pan-genome pipeline
- **`query_pan_genome`** — Query gene presence/absence
- **`create_pan_genome_plots.R`** — R plotting script
- **`pan_genome_reorder_spreadsheet`** — Reorder output by tree

### Core Modules (`lib/Bio/Roary/`)

Key modules and their responsibilities:

| Module | Purpose |
|--------|---------|
| `CommandLine/Roary.pm` | CLI argument parsing and validation |
| `PrepareInputFiles.pm` | GFF processing and validation |
| `ExtractProteomeFromGFFs.pm` | Extract protein sequences |
| `IterativeCdhit.pm` | Pre-clustering with CD-HIT |
| `External/Blastp.pm` | BLAST execution wrapper |
| `CombinedProteome.pm` | Combine protein sequences |
| `InflateClusters.pm` | MCL clustering |
| `AnalyseGroups.pm` | Assign genes to clusters |
| `AnnotateGroups.pm` | Add functional annotations |
| `GroupStatistics.pm` | Calculate statistics |
| `OrderGenes.pm` | Order genes for output |
| `Output/*.pm` | Various output formatters |

### External Tool Wrappers (`lib/Bio/Roary/External/`)

Wrappers for external dependencies:

- `Blastp.pm` — NCBI BLAST+
- `Cdhit.pm` — CD-HIT clustering
- `Mcl.pm` — MCL graph clustering
- `Mafft.pm` — MAFFT alignment
- `Prank.pm` — PRANK alignment
- `Fasttree.pm` — FastTree phylogeny

## Building and Testing

### Run Tests

Roary uses Perl's standard testing framework with `prove`:

```bash
# Run all tests
prove -lr t

# Run specific test
prove t/Bio/Roary/AnalyseGroups.t

# Verbose output
prove -lrv t

# Run with Dist::Zilla
dzil test
```

### Test Coverage

```bash
# Generate coverage report (requires Devel::Cover)
cover -test -report html
```

### Test Structure

Tests are organized by module:

```
t/
├── Bio/Roary/          # Module-level tests
│   ├── AnalyseGroups.t
│   ├── AnnotateGroups.t
│   └── ...
├── bin/                # Script integration tests
│   ├── roary.t
│   └── ...
└── data/               # Test fixtures (GFF, FASTA, etc.)
```

### Writing Tests

Example test structure:

```perl
#!/usr/bin/env perl
use strict;
use warnings;
use Test::More tests => 5;
use Test::Exception;

# Test module loading
BEGIN { use_ok('Bio::Roary::MyModule'); }

# Test instantiation
my $obj = Bio::Roary::MyModule->new(
    param1 => 'value1',
);
isa_ok($obj, 'Bio::Roary::MyModule');

# Test methods
is($obj->method1(), 'expected', 'method1 returns expected value');
throws_ok { $obj->bad_method() } qr/error message/, 'bad_method throws error';

# Test files
ok(-e $obj->output_file(), 'output file exists');

done_testing();
```

## Coding Style

### Perl Style Guidelines

1. **Use Moose** for object-oriented code
2. **Strict and warnings** in all files
3. **4-space indentation**
4. **Descriptive variable names**
5. **Documentation** with POD (Plain Old Documentation)

### Example Module Template

```perl
package Bio::Roary::MyModule;

# ABSTRACT: Brief description

=head1 SYNOPSIS

Example usage:
    use Bio::Roary::MyModule;
    my $obj = Bio::Roary::MyModule->new(param => 'value');
    $obj->run();

=cut

use Moose;
use namespace::autoclean;

has 'param' => ( is => 'ro', isa => 'Str', required => 1 );
has 'output' => ( is => 'ro', isa => 'Str', default => 'output.txt' );

sub run {
    my ($self) = @_;
    # Implementation
    return 1;
}

sub _private_method {
    my ($self) = @_;
    # Private methods start with underscore
}

__PACKAGE__->meta->make_immutable;
no Moose;
1;

__END__

=head1 DESCRIPTION

Detailed description of the module.

=head1 METHODS

=head2 run

Executes the main functionality.

=head1 AUTHOR

Your Name <your.email@example.com>

=cut
```

### Code Review Checklist

Before submitting a pull request:

- [ ] Code follows style guidelines
- [ ] All tests pass (`prove -lr t`)
- [ ] New functionality has tests
- [ ] Documentation updated (POD and/or docs/)
- [ ] CHANGELOG.md updated
- [ ] No warnings from `perl -c`
- [ ] Git commits are clean and descriptive

## Making Changes

### Branching Strategy

```bash
# Create feature branch
git checkout -b feature/my-new-feature

# Make changes
# ... edit files ...

# Commit with descriptive message
git commit -m "Add feature: description of change"

# Push to fork
git push origin feature/my-new-feature

# Open pull request on GitHub
```

### Commit Messages

Follow conventional commit style:

```
feat: add new clustering algorithm
fix: correct BLAST identity calculation
docs: update user guide with new flags
test: add tests for AnnotateGroups
refactor: simplify group ordering logic
```

### Pull Request Process

1. **Fork** the repository
2. **Create** a feature branch
3. **Make** your changes with tests
4. **Run** the test suite
5. **Update** documentation
6. **Submit** pull request with clear description
7. **Respond** to code review feedback

## Adding New Features

### Adding a New CLI Flag

1. **Update CommandLine module** (`lib/Bio/Roary/CommandLine/Roary.pm`):

```perl
# Add attribute
has 'my_new_flag' => ( is => 'rw', isa => 'Bool', default => 0 );

# Add to GetOptionsFromArray
'mynewflag' => \$my_new_flag,

# Set if provided
$self->my_new_flag($my_new_flag) if(defined($my_new_flag));
```

2. **Update help text** in the same file

3. **Use the flag** in relevant modules

4. **Add tests** for the new functionality

5. **Update documentation**:
   - `docs/user-guide.md`
   - Main `README.md`

### Adding a New Module

1. **Create module** in appropriate namespace:

```bash
touch lib/Bio/Roary/MyNewModule.pm
```

2. **Implement** with Moose and tests

3. **Add test file**:

```bash
touch t/Bio/Roary/MyNewModule.t
```

4. **Document** with POD

5. **Update MANIFEST** if using Dist::Zilla

### Adding External Tool Support

To integrate a new external tool:

1. **Create wrapper** in `lib/Bio/Roary/External/`:

```perl
package Bio::Roary::External::MyTool;
use Moose;

has 'executable' => ( is => 'ro', isa => 'Str', default => 'mytool' );
has 'input_file' => ( is => 'ro', isa => 'Str', required => 1 );
has 'output_file' => ( is => 'ro', isa => 'Str', required => 1 );

sub run {
    my ($self) = @_;
    my $cmd = join(' ', 
        $self->executable,
        '-i', $self->input_file,
        '-o', $self->output_file
    );
    system($cmd) == 0 or die "Failed to run mytool: $!";
}
```

2. **Add to CheckTools** for dependency verification

3. **Document** the new dependency in README.md

## Releasing

### Version Numbering

Roary follows semantic versioning: `MAJOR.MINOR.PATCH`

- **MAJOR** — Incompatible API changes
- **MINOR** — New functionality (backward compatible)
- **PATCH** — Bug fixes (backward compatible)

### Release Process

1. **Update version** in `dist.ini` or version files

2. **Update CHANGELOG.md** using [changelog-template.md](./changelog-template.md)

3. **Run full test suite**:
```bash
prove -lr t
```

4. **Tag release**:
```bash
git tag -a v3.14.0 -m "Release version 3.14.0"
git push origin v3.14.0
```

5. **Build distribution** (if using Dist::Zilla):
```bash
dzil build
dzil release
```

6. **Update documentation** on website

7. **Announce** release (GitHub releases, mailing lists)

## Performance Optimization

### Profiling

Use Devel::NYTProf for profiling:

```bash
# Profile a run
perl -d:NYTProf bin/roary [options] *.gff

# Generate report
nytprofhtml
```

### Optimization Tips

1. **Minimize I/O** — Batch operations when possible
2. **Use parallelization** — JobRunner framework
3. **Efficient data structures** — Hashes for lookups
4. **Cache results** — Avoid redundant calculations
5. **Profile before optimizing** — Measure, don't guess

## Debugging

### Enable Verbose Output

```bash
roary -v -f output *.gff
```

### Keep Intermediate Files

```bash
roary -z -f output *.gff
```

### Perl Debugger

```bash
perl -d bin/roary [options] *.gff
```

### Common Debug Points

- `PrepareInputFiles.pm` — GFF parsing
- `Blastp.pm` — BLAST execution
- `InflateClusters.pm` — MCL clustering
- `AnnotateGroups.pm` — Group annotation

## Contributing to Documentation

### Documentation Structure

- **User-facing docs** — `docs/` directory (Markdown)
- **Code documentation** — POD in Perl modules
- **Main README** — `README.md` in repository root

### Writing Good Documentation

1. **Be concise** — Get to the point
2. **Use examples** — Show, don't just tell
3. **Keep current** — Update with code changes
4. **Cross-reference** — Link related sections
5. **Test commands** — Ensure examples work

### Building Documentation Site

If using a docs site generator (e.g., MkDocs):

```bash
# Install MkDocs
pip install mkdocs mkdocs-material

# Preview locally
mkdocs serve

# Build static site
mkdocs build
```

## Getting Help

### Resources

- **GitHub Issues** — Report bugs, request features
- **Pull Requests** — Contribute code
- **Code** — Read existing modules for patterns
- **Tests** — See how modules are used

### Community

While active support is limited, the community may help:
- GitHub Discussions
- Bioinformatics forums (Biostars, SEQanswers)

## Extending Roary

### Plugin Architecture

Consider creating standalone tools that:
- Parse Roary outputs
- Generate custom visualizations
- Integrate with other pipelines

### Example Extensions

- Custom clustering algorithms
- Alternative alignment methods
- Domain-specific analysis scripts
- Output format converters

## References

- [Moose Manual](https://metacpan.org/pod/Moose::Manual)
- [BioPerl Documentation](https://bioperl.org/)
- [Perl Best Practices](https://www.oreilly.com/library/view/perl-best-practices/0596001738/)
- [Test::More](https://metacpan.org/pod/Test::More)

## See Also

- [User Guide](./user-guide.md) — Using Roary
- [Architecture](./architecture.md) — High-level design
- [Changelog Template](./changelog-template.md) — Release notes format
