# SPADES: Analysis Examples and Output Guide

This guide covers batch SPADES workflows, profiling modes, and interpretation of generated reports. For installation and database setup, see the [main README](../README.md).

## Run SPADES

All commands below assume you are in the SPADES repository root, and `DB_BASE` points to a valid database base path.

### Illumina single-end reads

```bash
./run_SPADES.sh \
  -i reads.fastq.gz \
  -o results/illumina_se \
  -p illumina_se \
  -d "$DB_BASE" \
  -t 8
```

### Illumina paired-end reads

```bash
./run_SPADES.sh \
  -1 reads_R1.fastq.gz \
  -2 reads_R2.fastq.gz \
  -o results/illumina_pe \
  -p illumina_pe \
  -d "$DB_BASE" \
  -t 8
```

Both mates must be supplied. Paired-end inputs cannot be combined with `--ont`.

### ONT long reads

```bash
./run_SPADES.sh \
  -i ont_reads.fastq.gz \
  --ont \
  -o results/ont \
  -p ont \
  -d "$DB_BASE" \
  -t 8
```

ONT mode passes ONT-specific options to GOTTCHA2 and uses `fastplong` for FASTQ QC. The default ONT error-rate setting is `--ont-error-rate 0.03`.

### More sensitive screening

Use `--detection` to relax filtering in fast-profile mode:

```bash
./run_SPADES.sh \
  -i reads.fastq.gz \
  -o results/detection \
  -p detection \
  -d "$DB_BASE" \
  -t 8 \
  --detection
```

For full-index standard profiling, download the separate `.mmi` file first, then add `--std-profile`. Combine both options when appropriate:

```bash
./run_SPADES.sh \
  -i reads.fastq.gz \
  -o results/standard_detection \
  -p standard_detection \
  -d "$DB_BASE" \
  -t 8 \
  --std-profile \
  --detection
```

**Note:** Standard profiling can require substantially more disk space and runtime than default fast-profile mode.

### Re-profile an existing GOTTCHA2 BAM

A coordinate-sorted and indexed GOTTCHA2 BAM can be reprocessed without mapping the reads again:

```bash
./run_SPADES.sh \
  --bam sample.gottcha_species.bam \
  -o results/reprofiled \
  -p sample_reprofiled \
  -d "$DB_BASE" \
  -t 4 \
  --ont
```

The index must be named `<bam>.bai`, such as `sample.gottcha_species.bam.bai`. Use `--ont` only if the BAM originated from an ONT run. Existing-BAM mode runs `gottcha2 profile --bam`, regenerates taxonomic and pathogen reports, and constructs the coverage browser without re-mapping or read QC. Only `.stats` and `.tax.tsv` database companions are required.

### General command syntax

```text
./run_SPADES.sh \
  [-i reads.fastq.gz | -1 reads_R1.fastq.gz -2 reads_R2.fastq.gz | -b existing.bam] \
  -o outdir -p sample -d /path/to/gottcha_db.species.fna -t 4 \
  [--spades-data data/] [--ont] [--ont-error-rate 0.03] \
  [--std-profile] [--detection] [--min-depth 10] \
  [--skip-qc] [--auto-skip-qc-ratio 0.4] [--clean]
```

## Understanding the results

SPADES separates final tables, browser reports, and supporting/intermediate files:

```text
<outdir>/
├── <prefix>.pathogen.tsv
├── <prefix>.pathogen.summary.txt
├── <prefix>.taxonomy.tsv
├── <prefix>.taxonomy.unfiltered.tsv
├── results_html/
│   ├── <prefix>.results_viewer.html
│   ├── <prefix>.results_krona.html
│   ├── <prefix>.coverage_browser.html
│   └── <prefix>.reads_qc.html       # if QC was run
└── intermediate/                   # retained unless --clean is used
```

### Final tables

| File | Description |
| --- | --- |
| `<prefix>.pathogen.tsv` | Qualified GOTTCHA2 hits enriched with pathogen annotations. |
| `<prefix>.pathogen.summary.txt` | Text summary of pathogen screening findings. |
| `<prefix>.taxonomy.tsv` | Filtered/qualified taxa with pathogen annotations where available. |
| `<prefix>.taxonomy.unfiltered.tsv` | All detected taxa, including signals that did not pass GOTTCHA2 filters. |

### Interactive reports

| File under `results_html/` | Description |
| --- | --- |
| `<prefix>.results_viewer.html` | Interactive exploration of the unfiltered taxonomy table. |
| `<prefix>.results_krona.html` | Krona taxonomic visualization. |
| `<prefix>.coverage_browser.html` | Interactive coverage summaries, with variant information when available. |
| `<prefix>.reads_qc.html` | FASTQ QC results, when QC was performed. |

### Intermediate files

Files in `intermediate/` support reproducibility and troubleshooting. Depending on the run, these may include:

- `<prefix>.info`: pipeline metadata, database path, software versions, and input/ONT settings.
- `<prefix>.tsv` and `<prefix>.full.tsv`: filtered and full GOTTCHA2 profiles.
- `<prefix>.gottcha_<dbLevel>.bam` and `.bam.bai`: alignments and index; SAM may also be produced.
- `<prefix>.gottcha_<dbLevel>.coverage.tsv`: coverage summary.
- `<prefix>.gottcha_<dbLevel>.vcf.gz` and index, or `.pileup.bcf`: variant calling artifacts, when produced.
- `<prefix>.gottcha_<dbLevel>.nodes.tsv` and `.edges.tsv`: taxonomy graph data for the reports.
- `<prefix>.gottcha_<dbLevel>.log`: GOTTCHA2 log.
- `<prefix>.qc.fastq.gz` (or paired R1/R2 files) and `<prefix>.qc.fastq.gz.json`: read QC outputs.
- `<prefix>.mpa.tsv` and `<prefix>.lineage.tsv`: MetaPhlAn-compatible and lineage outputs.
- `<prefix>.sylph_*`: fast-profile Sylph files.
- `<prefix>.sig_extracted.fa.bgz`: reference sequence excerpts used for alignment and coverage analyses, with indexes when produced.

Existing-BAM input uses the supplied BAM and index in place; SPADES does not copy them into the final output directory.

### Cleanup and empty results

- Without `--clean`, the intermediate directory is retained for inspection.
- With `--clean`, **all of `intermediate/` is deleted**, including metadata and QC JSON; final tables and HTML reports remain.
- When GOTTCHA2 finds no reportable results, SPADES creates empty placeholder tables/reports and, for read input, a placeholder BAM, then exits before the normal file organization step. In this case some files remain directly under `<outdir>/`.
