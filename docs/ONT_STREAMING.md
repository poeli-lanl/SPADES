# SPADES: Real-Time ONT Streaming

For initial installation and reference database setup, see the [main README](../README.md).

## Real-time ONT streaming

`stream_spades.py` watches an ONT output directory for new stable FASTA/FASTQ files and repeatedly updates a **cumulative** SPADES profile and a self-contained monitoring dashboard. It automatically enables ONT mode; do not pass a separate `--ont` flag.

### Start monitoring

```bash
./stream_spades.py \
  --input-dir /data/ont/fastq_pass \
  --outdir /results/run_01_stream \
  --prefix run_01 \
  --db-path /db/gottcha_db.species.fna \
  --cpu 8
```

Open `/results/run_01_stream/run_01.stream.html` in a web browser. The dashboard refreshes automatically and links to cumulative taxonomic results and the coverage report.

### How file monitoring works

- Watches `.fa`, `.fasta`, `.fna`, `.fq`, or `.fastq` files, with optional gzip compression.
- Includes subdirectories by default. Files are considered stable once their size and modification time are unchanged for `--settle-seconds` (default: 30 seconds).
- Processes multiple stable files **sequentially**, ordered by modification time and filename. A new chunk does not start until the preceding cumulative profile and state have been committed.
- Records processed inputs in `stream_state.json` to avoid reprocessing unchanged files after restart. A file whose size or modification time changes is treated as a new timepoint.
- Replaces the cumulative BAM atomically after validation of the merged alignment and final report.

Useful streaming options:

| Option | Purpose |
| --- | --- |
| `--no-recursive` | Watch only the top-level input directory. |
| `--once --settle-seconds 0` | Process files already present, then exit. |
| `--max-files N` | Stop after a specified number of files. |
| `--skip-qc` | Skip per-chunk FASTQ QC and preprocessing. |
| `--auto-skip-qc-ratio` | Use original reads when QC retains less than the specified fraction (**streaming default: `0.2`**). |
| `--std-profile` | Use the full `.mmi` reference index for each arriving file. |
| `--detection` | Forward more sensitive thresholds to each SPADES run. |
| `--keep-batches` | Preserve per-chunk working directories for troubleshooting. |

**Important:** Resume a streaming run with the same `--std-profile` and `--detection` settings; they are stored in `stream_state.json`. Use a separate output directory if changing profiling modes.

### Streaming output layout

```text
<outdir>/
├── <prefix>.stream.html                  # auto-refreshing monitoring dashboard
├── stream_state.json                      # restart/resume state
├── batches.tsv                            # per-timepoint read counts and manifest
├── logs/
├── cumulative/
│   ├── <prefix>.gottcha_<level>.bam[.bai]
│   ├── <prefix>.sig_extracted.fa.bgz
│   ├── <prefix>.pathogen.tsv
│   ├── <prefix>.pathogen.summary.txt
│   ├── <prefix>.taxonomy.tsv
│   ├── <prefix>.taxonomy.unfiltered.tsv
│   ├── <prefix>.gottcha_<level>.coverage.tsv
│   ├── results_html/
│   │   ├── <prefix>.results_viewer.html
│   │   ├── <prefix>.results_krona.html
│   │   └── <prefix>.coverage_browser.html
│   └── intermediate/
│       └── <prefix>.info
└── batches/                               # retained with --keep-batches
    └── batch_000001/
        ├── chunk/
        └── profile/
```

The cumulative directory may include additional files from the latest profile. A run without alignments can place placeholder reports at the `cumulative/` root instead of `cumulative/results_html/`.

### Interpreting the streaming dashboard

The dashboard summarizes the monitor state, cumulative input/read totals, recent timepoints, current screening findings, and pathogen-associated species. Expand a species to inspect trends in **supporting read alignments**, **signature coverage (`SIG_COV`)**, and **signature nucleotide identity (SNI)**. It distinguishes current findings from historical-only detections.

`batches.tsv` records raw reads, filtered reads, and cumulative totals. With `--skip-qc`, input records are counted directly but filtered/post-QC counts remain empty (and the dashboard shows `—`). When QC runs but automatic fallback uses original reads downstream, the post-QC metric still reflects the QC-retained reads. A retained `qc_json` path is included in the manifest when applicable with `--keep-batches`.

For compatibility, manifest/state fields such as `pathogen_full_tsv`, `pathogen_full_html`, and `coverage_html` retain their original names even though they point to updated output filenames.

Standard-profile streaming does not run Sylph; coverage reports may omit variant calling if the required reference FASTA or VCF is unavailable.
