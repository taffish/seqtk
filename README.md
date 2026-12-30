# seqtk

seqtk converts and extracts sequences from FASTA and FASTQ files.

> If you use TAFFISH in your research, please [cite the TAFFISH paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `seqtk` · `1.5-r1` · [Upstream](https://github.com/lh3/seqtk) · [TAFFISH Hub](https://taffish.github.io/en/apps/seqtk/1.5-r1/)

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**Seqtk 1.5** reports build `1.5-r133`. Use `seqtk` before its FASTA and FASTQ subcommands, such as `subseq`, `sample`, `trimfq` and `fqchk`. Two-pass sampling with `sample -2` requires a file that can be read twice.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install seqtk 1.5-r1
```

## Quick Start

Provide `reads.fq.gz`. Shell redirection replaces any existing `reads.fa`.

```sh
taf-seqtk-v1.5-r1 seqtk seq -a reads.fq.gz > reads.fa
```

Inspect the FASTA records in `reads.fa`; conversion drops quality scores.

## Usage

### Additional examples

Show the TAFFISH package version:

```sh
taf-seqtk --version
```

Show upstream seqtk usage and runtime version:

```sh
taf-seqtk seqtk
```

Convert FASTQ to FASTA:

```sh
taf-seqtk seqtk seq -a reads.fq.gz > reads.fa
```

Reverse-complement FASTA or FASTQ:

```sh
taf-seqtk seqtk seq -r reads.fq > reads.rc.fq
```

Extract records by name:

```sh
taf-seqtk seqtk subseq reads.fq names.txt > selected.fq
```

Extract BED regions from FASTA:

```sh
taf-seqtk seqtk subseq ref.fa regions.bed > selected.fa
```

Sample reads with a fixed seed:

```sh
taf-seqtk seqtk sample -s100 reads.fq 10000 > sampled.fq
```

Trim FASTQ reads:

```sh
taf-seqtk seqtk trimfq reads.fq > trimmed.fq
```

### Command Mode

seqtk itself is a subcommand-style program:

```text
seqtk <command> <arguments>
```

Because this TAFFISH app keeps `command_mode=true`, a first non-option argument
to `taf-seqtk` is interpreted as a command inside the container. Therefore,
write the upstream executable name explicitly:

```sh
taf-seqtk seqtk seq -a reads.fq > reads.fa
taf-seqtk seqtk size reads.fq
taf-seqtk seqtk fqchk reads.fq
```

Do not use the ambiguous form:

```sh
taf-seqtk seq -a reads.fq
```

In that form `seq` may be treated as the container's `seq` executable rather
than the upstream `seqtk seq` subcommand.

### Common Subcommands

```text
seq       common FASTA/FASTQ transformations
size      report number of sequences and bases
comp      nucleotide composition
sample    subsample sequences
subseq    extract sequences by name list or BED regions
fqchk     FASTQ base/quality summary
mergepe   interleave paired-end FASTA/FASTQ files
split     split one FASTA/FASTQ into smaller files
trimfq    trim FASTQ reads
gc        identify high- or low-GC regions
mutfa     apply point mutations to FASTA
mergefa   merge two FASTA/Q files
famask    apply X-coded FASTA mask
dropse    drop unpaired records from interleaved PE FASTA/Q
rename    rename records
cutN      cut sequence at long N tracts
gap       report gap locations
hpc       homopolymer-compressed sequence
telo      identify telomere repeats
```

Many subcommands print upstream help when called without enough arguments, for
example:

```sh
taf-seqtk seqtk subseq
taf-seqtk seqtk sample
taf-seqtk seqtk trimfq
```

### TAFFISH help

```sh
taf-seqtk-v1.5-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/seqtk/1.5-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Input And Output

seqtk reads FASTA and FASTQ, including gzip-compressed input through zlib. Most
commands write plain text FASTA, FASTQ, BED-like, or tabular output to stdout.
Use normal shell redirection to save output files.

Many commands accept `-` as input for stdin:

```sh
cat reads.fq.gz | taf-seqtk seqtk seq -a - > reads.fa
```

The `sample` two-pass mode cannot read stdin because upstream needs to read the
input twice. Use a file path for that mode.

## Technical Details

Release: [v1.5-r1](https://github.com/taffish/seqtk/tree/v1.5-r1) · [Package manifest](https://github.com/taffish/seqtk/blob/2ab73cc3d225770374522c8f31d5500ab0d72bf0/taffish.toml) · Image: `ghcr.io/taffish/seqtk:1.5-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [seqtk](https://github.com/lh3/seqtk), Heng Li's fast and
lightweight toolkit for processing FASTA and FASTQ files.

This app packages upstream `seqtk v1.5` as `seqtk 1.5-r1`. The upstream usage
banner reports `Version: 1.5-r133`, matching the upstream release name
`seqtk-1.5 (r133)`. The default TAFFISH command runs the upstream `seqtk`
executable directly, and command mode remains enabled for explicit
`taf-seqtk seqtk ...` calls.

Package metadata:

```text
name: seqtk
command: taf-seqtk
version: 1.5-r1
kind: tool
image: ghcr.io/taffish/seqtk:1.5-r1
upstream release: v1.5
upstream runtime banner: Version: 1.5-r133
```

</details>

<details>
<summary>Container Contents</summary>

The image contains:

```text
seqtk
gzip
Debian glibc, libm, and zlib runtime libraries
upstream README, NEWS, and MIT license text under /opt/seqtk
```

Source inspection found no runtime calls to external sequence tools, shells,
compressors, databases, models, or plotting programs. gzip input support is
implemented through zlib; the `gzip` command is present for convenience and
smoke fixtures but is not called by seqtk.

</details>

<details>
<summary>Build Notes</summary>

The Dockerfile builds from the upstream `v1.5` source archive:

```text
https://github.com/lh3/seqtk/archive/refs/tags/v1.5.tar.gz
sha256: 384aa1e3cecf4f70403839d586cbb29d469b7c6f773a64bc5af48a6e4b8220a6
tag commit: 94e707082d39b0a038f234df676e32d9802c0dc7
```

The binary is compiled from source inside the image and supports both declared
platforms:

```text
linux/amd64
linux/arm64
```

</details>

<details>
<summary>Smoke Coverage</summary>

The package smoke checks are self-contained and offline. They verify:

```text
seqtk command existence
runtime banner: Version: 1.5-r133
subcommand usage text
zlib linkage through ldd
gzip-compressed FASTQ parsing
FASTQ-to-FASTA conversion and seq -R
size and comp summaries
subseq by name list and BED
region masking with seq -M
trimfq, fqchk, and deterministic sample
hpc, gap, split, and telo -P paths
```

Smoke tests validate the container, command surface, and small functional paths.
They do not replace full validation on production-scale sequencing data.

</details>

<details>
<summary>Maintainer Commands</summary>

```sh
taf check
taf build
docker build -t ghcr.io/taffish/seqtk:1.5-r1 -f docker/Dockerfile .
taf publish --release --dry-run
```

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Upstream

- Project: seqtk
- Source: <https://github.com/lh3/seqtk>
- Packaged release: <https://github.com/lh3/seqtk/releases/tag/v1.5>
- Upstream license: MIT
- Citation: Heng Li, seqtk GitHub repository

### License

The TAFFISH packaging files are licensed under Apache-2.0. Upstream seqtk is
distributed under the MIT License.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
