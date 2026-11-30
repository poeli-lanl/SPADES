# SPADES: CLI Reference and Troubleshooting

For a first run, see the [main README](../README.md). For workflows and output interpretation, see the [usage guide](USAGE.md).

## Advanced options

### Command-line reference

| Option | Description |
| --- | --- |
| `-i`, `--input` | Single-end FASTA/FASTQ reads; optionally gzip compressed. |
| `-1`, `--read1` | Paired-end read 1; FASTA/FASTQ, optionally gzip compressed. |
| `-2`, `--read2` | Paired-end read 2; FASTA/FASTQ, optionally gzip compressed. |
| `-b`, `--bam` | Existing coordinate-sorted/indexed GOTTCHA2 BAM; mutually exclusive with read input. |
| `-o`, `--outdir` | Output directory. |
| `-p`, `--prefix` | Output filename prefix. |
| `-d`, `--db-path` | GOTTCHA2 database base path or a recognized companion file. |
| `-t`, `--cpu` | Number of CPUs/threads; positive integer. |
| `--spades-data` | Directory containing `taxonomy_db/` and `pathogen.tsv` (default: `data/`). |
| `--ont` | Enable ONT-specific QC and GOTTCHA2 profiling. |
| `--ont-error-rate` | ONT error rate passed to GOTTCHA2; default `0.03`. |
| `--std-profile` | Use standard `gottcha2 profile` instead of fast-profile for read input. |
| `--detection` | Use relaxed, more sensitive GOTTCHA2 filtering thresholds. |
| `--min-depth` | Minimum variant-calling depth; default `10`. |
| `--skip-qc` | Bypass read QC and preprocessing. |
| `--auto-skip-qc-ratio` | Use original reads if QC retention falls below this fraction; batch default `0.4`. |
| `--clean` | Delete intermediate files after successful processing. |
| `--js-external` | Deprecated compatibility option; HTML resources are always embedded. |
| `--version` | Print version and exit. |
| `-h`, `--help` | Print usage and exit. |

### GOTTCHA2 profiling thresholds

The SPADES wrapper sets these GOTTCHA2 parameters:

| Platform | Configuration | `-ss` | `-mi` | `-mf` | `-mg` |
| --- | --- | --- | --- | --- | --- |
| Illumina | Default | `0.80,0.95,0.99` | `0.9` | `0.9` | `90` |
| Illumina | `--detection` | `0.5,0.6,0.95` | `0.85` | `0.8` | `70` |
| ONT (`--ont`) | Default | `0.80,0.95,0.99` | `0.9` | `0` | `60` |
| ONT (`--ont`) | `--detection` | `0.5,0.6,0.95` | `0.8` | `0` | `45` |

All runs use `-r GENOMIC_CONTENT_EST --mpa`. Fast-profile adds `--fast-min-ani 60`; ONT adds `-np -er <ont-error-rate>`.

### Read quality control

- **Illumina FASTQ:** `fastp` is used for single- and paired-end data.
- **ONT FASTQ:** `fastplong -l 150` is used, requiring a minimum read length of 150 bp.
- **FASTA:** FASTQ quality filtering is bypassed automatically for single-end FASTA or paired FASTA inputs.
- **QC fallback:** With `--auto-skip-qc-ratio 0.4` (the batch default), downstream analysis uses original reads if fewer than 40% are retained. QC reports are still preserved.
- **Disable fallback:** Set `--auto-skip-qc-ratio 0` to always use QC output, or use `--skip-qc` to bypass QC entirely.

The batch script automatically makes its `scripts/` directory available on `PATH` and defaults `--spades-data` to the repository's `data/` directory.

## Testing and troubleshooting

### Run the bundled examples

```bash
cd test
./test_run.sh
```

The test script exercises ONT, single-end, paired-end, `--detection`, `--skip-qc`, and streaming workflows using files in `test/` and the bundled SPADES data. Inspect the generated directories under `test/` for outputs. Ensure the environment and reference data expected by the tests are available.

### Common issues

| Symptom | What to check |
| --- | --- |
| **Database file not found** | Pass the database **base path** and verify all companion files required for the selected profiling mode exist side by side. |
| **`.mmi` missing with `--std-profile`** | Download the optional minimap2 index separately and place it next to the `.stats` and `.tax.tsv` files. |
| **BAM cannot be re-profiled** | Confirm the BAM is coordinate sorted and has an index named exactly `<bam>.bai`. |
| **Unexpected QC behavior** | Check `--skip-qc`, input FASTA vs FASTQ, and `--auto-skip-qc-ratio` (batch default `0.4`; streaming default `0.2`). |
| **Very slow standard profiling** | Standard mode maps without the fast-profile prefilter; use the default mode for routine screening when appropriate. |
| **Streaming input not detected** | Check the watched directory, supported file extensions, recursion settings, and whether the file has been stable for `--settle-seconds`. |
| **Streaming results differ after restart** | Resume with the same `--std-profile` and `--detection` options recorded in `stream_state.json`, or start a new output directory. |
| **Intermediate files missing** | A run with `--clean` removes the entire `intermediate/` directory after success. |

For command-level help, run `./run_SPADES.sh --help` or `./stream_spades.py --help`.
