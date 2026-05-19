seqtk 1.5-r1

TAFFISH wrapper for upstream seqtk v1.5.
The upstream usage banner reports: Version: 1.5-r133

Usage:
  taf-seqtk --version
  taf-seqtk seqtk
  taf-seqtk seqtk <subcommand> [arguments]
  taf-seqtk --compile [args...]

Wrapper options:
  -h, --help       Show this TAFFISH help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Pass following arguments to the .taf program

Examples:
  taf-seqtk seqtk
  taf-seqtk seqtk seq -a reads.fq.gz > reads.fa
  taf-seqtk seqtk seq -r reads.fq > reads.rc.fq
  taf-seqtk seqtk subseq reads.fq names.txt > selected.fq
  taf-seqtk seqtk subseq ref.fa regions.bed > selected.fa
  taf-seqtk seqtk sample -s100 reads.fq 10000 > sampled.fq
  taf-seqtk seqtk trimfq reads.fq > trimmed.fq
  taf-seqtk seqtk fqchk reads.fq > qc.txt

Important command-mode note:
  seqtk itself uses subcommands such as seq, subseq, sample, and trimfq.
  Because this TAFFISH app keeps command_mode=true, write the executable name:

    taf-seqtk seqtk seq -a reads.fq

  Do not use the ambiguous form:

    taf-seqtk seq -a reads.fq

  The ambiguous form may run the container's seq executable instead of the
  upstream seqtk seq subcommand.

Common upstream subcommands:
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

Input and output:
  seqtk reads FASTA and FASTQ, including gzip-compressed input via zlib.
  Most commands write plain text FASTA, FASTQ, BED-like, or tabular output
  to stdout. Use shell redirection to save files.
  Many commands accept - as stdin input.
  sample -2 cannot use stdin because upstream must read the input twice.

Container contents:
  seqtk, gzip, Debian glibc/libm/zlib runtime libraries.
  No external aligners, databases, models, or plotting tools are bundled.

Smoke coverage:
  version/usage/linkage checks, gzip FASTQ parsing, seq, size, comp, subseq,
  masking, trimfq, fqchk, sample, hpc, gap, split, and telo -P.
