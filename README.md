[![SPADES logo](docs/SPADES_logo_icon.png)](docs/SPADES_logo_icon.png)

# SPADES

**Sequence-based Pathogen-Agnostic Diagnostics/Detection Solution**

SPADES is a metagenomic screening workflow that detects organisms and highlights potential pathogens in DNA sequencing data. It combines **GOTTCHA2** taxonomic profiling, pathogen annotations, signature/genome coverage summaries, and interactive reports for rapid review of results.

SPADES supports Illumina and Oxford Nanopore Technologies (ONT) reads, existing GOTTCHA2 BAM alignments, and continuous ONT directory monitoring.

## Documentation

| Start here | Description |
| --- | --- |
| [Quick start](#quick-start) | Installation, database download, and first analysis. |
| [Installation](#installation) | System requirements, Conda/Mamba, and Docker. |
| [Reference database](#reference-database) | Database downloads and files required by each profiling mode. |
| [Analysis examples and outputs](docs/USAGE.md) | Illumina, ONT, BAM, detection mode, and results interpretation. |
| [Real-time ONT streaming](docs/ONT_STREAMING.md) | Watch an ONT directory and inspect a cumulative dashboard. |
| [CLI reference and troubleshooting](docs/REFERENCE.md) | All options, GOTTCHA2 thresholds, QC settings, tests, and troubleshooting. |
| [Docker guide](Docker.md) | Mount input files, reference data, and output directories in containers. |

## Quick start

The following example uses **Conda/Mamba**, the recommended SPADES **fast-profile** database, and single-end FASTQ reads. For other inputs, see the [usage guide](docs/USAGE.md).

### 1. Install

```bash
git clone https://github.com/poeli-lanl/SPADES.git
cd SPADES
mamba env create -f environment.yml
mamba activate spades
./post_install.sh
./scripts/check_install.sh
```

The installation checker validates dependencies, bundled data, and Krona taxonomy configuration without running the analysis pipeline.

### 2. Download the reference database

The recommended database release is **November 20, 2026 (`20261120`)**. Update older databases before running new analyses.

```bash
mkdir -p spades-db
cd spades-db
DB_URL=https://ref-db.edgebioinformatics.org/spades-g2
DATE=20261120
wget -c "$DB_URL/spades-g2.$DATE.tar" "$DB_URL/spades-g2.$DATE.tar.sha256sum"
sha256sum -c "spades-g2.$DATE.tar.sha256sum"
tar -xf "spades-g2.$DATE.tar"
cd ..
```

On macOS, substitute `shasum -a 256 -c` for `sha256sum -c`.

Find the database base path (without `.stats`):

```bash
DB_STATS="$(find "$PWD/spades-db" -type f -name 'gottcha_db.species.fna.stats' -print -quit)"
DB_BASE="${DB_STATS%.stats}"
printf 'Database base: %s\n' "$DB_BASE"
```

If `DB_BASE` is empty, verify the archive was extracted and the database files are present. More details: [Reference database](#reference-database).

### 3. Run SPADES

Replace the FASTQ path with your own sequencing input (ONT platform):

```bash
./run_SPADES.sh \
  -i /path/to/reads.fastq.gz \
  -o results/sample \
  -p sample \
  -d "$DB_BASE" \
  --ont \
  -t 4
```

### 4. Open the results

| Output | What it shows |
| --- | --- |
| `results/sample/sample.pathogen.tsv` | Qualified detections annotated with pathogen information. |
| `results/sample/sample.pathogen.summary.txt` | A text-based summary of pathogens detected in the sample. |
| `results/sample/sample.taxonomy.tsv` |  Taxonomic profiling results for taxa meet the qualification criteria. |
| `results/sample/sample.taxonomy.unfiltered.tsv` |  All detected taxa. |
| `results/sample/results_html/sample.results_viewer.html` | Interactive taxonomic results viewer. |
| `results/sample/results_html/sample.results_krona.html` | Interactive Krona visualization. |
| `results/sample/results_html/sample.coverage_browser.html` | Coverage analysis and available variants. |

Open the `.html` files locally in a browser. See the [output guide](docs/USAGE.md#understanding-the-results) for the full file reference.

## Installation

### Requirements

- **Environment:** Conda/Mamba (recommended) or Docker.
- **Software:** Dependencies defined in `environment.yml`, including Python 3.12, minimap2, samtools, and Krona.
- **Reference data:** GOTTCHA2 database files and the pathogen/taxonomy resources bundled in `data/`.
- **Baseline hardware:** 4 CPU cores, 24 GB RAM, and 100 GB disk space for basic fast-profile runs. Larger data and standard profiling may require substantially more resources.

### Conda/Mamba

```bash
mamba env create -f environment.yml
mamba activate spades
./post_install.sh
./scripts/check_install.sh
```

`post_install.sh` links the Krona taxonomy folder to `data/taxonomy_db`. Use `conda` instead of `mamba` if needed.

### Docker

```bash
docker build -t spades-g2:latest .
docker run --rm -it spades-g2:latest ./scripts/check_install.sh
```

For volume mounts and a complete Docker analysis command, see [Docker.md](Docker.md).

## Reference database

Download database archives and checksums from the [SPADES database page](https://ref-db.edgebioinformatics.org/spades-g2/).

> **Recommended:** `spades-g2.20261120.tar`. The optional full minimap2 index (`gottcha_db.species.fna.mmi`) is provided separately.

| Profiling mode | Required database companion files |
| --- | --- |
| **Default fast-profile (FASTA/FASTQ)** | `.syldb`, `.zip`, `.stats`, `.tax.tsv` |
| **Standard profile (`--std-profile`)** | `.mmi`, `.stats`, `.tax.tsv` |
| **Existing GOTTCHA2 BAM** | `.stats`, `.tax.tsv` |

Supply the **database base path**, such as `/data/spades-db/gottcha_db.species.fna`, via `-d`/`--db-path`. SPADES also accepts filenames ending in `.syldb`, `.mmi`, `.zip`, `.stats`, or `.tax.tsv` and removes the extension automatically.

To obtain the additional standard-profile index:

```bash
DB_URL=https://ref-db.edgebioinformatics.org/spades-g2
wget -c "$DB_URL/gottcha_db.species.fna.mmi" \
        "$DB_URL/gottcha_db.species.fna.mmi.sha256sum"
sha256sum -c gottcha_db.species.fna.mmi.sha256sum
```

Store the `.mmi` file alongside the extracted database companions. Use `shasum -a 256 -c` on macOS.

### Which profiling mode should I use?

| Mode | Key behavior |
| --- | --- |
| **Default** | `gottcha2 fast-profile` prefilters candidate references using Sylph before mapping; recommended for routine screening. |
| **`--detection`** | Relaxes filters to increase sensitivity; can be applied to either profiling mode. |
| **`--std-profile`** | Bypasses the Sylph prefilter and maps against the full signature index; requires the `.mmi` file and more computation. |
| **`--std-profile --detection`** | Combines full-index mapping with relaxed thresholds; best suited to sensitivity-focused screening with careful validation. |

More sensitive modes may also report more false positives. Inspect mapping support and coverage before interpreting an organism as present. For complete command examples, see [analysis examples](docs/USAGE.md).

## Analysis workflows

**Illumina single-end or paired-end:** Use `-i` for one FASTA/FASTQ file, or `-1` and `-2` for paired reads.

**ONT:** Use `-i reads.fastq.gz --ont`; long-read QC uses `fastplong`.

**Existing GOTTCHA2 BAM:** Use `--bam file.bam` with a coordinate-sorted BAM and `<bam>.bai` index to regenerate reports without re-mapping.

**Increased detection sensitivity:** Add `--detection`, optionally together with `--std-profile` after downloading `.mmi`.

**Real-time ONT sequencing:** Use `stream_spades.py` to watch a directory and generate cumulative results and a self-contained status dashboard.

See [analysis examples and outputs](docs/USAGE.md) or the [real-time streaming tutorial](docs/ONT_STREAMING.md) for commands and detailed behavior.

## Testing and help

Run the bundled workflow examples after installing dependencies and required test references:

```bash
cd test
./test_run.sh
```

See [troubleshooting](docs/REFERENCE.md#testing-and-troubleshooting) for common database, BAM, QC, and streaming problems. The CLI help is available using `./run_SPADES.sh --help` and `./stream_spades.py --help`.

## Additional resources

- [SPADES reference database downloads](https://ref-db.edgebioinformatics.org/spades-g2/)
- [GOTTCHA2 wiki](https://github.com/poeli/GOTTCHA2/wiki)
- [Docker guide](Docker.md)
- [Command-line reference](docs/REFERENCE.md)

## License

### Notice of Copyright Assertion (O5123)
This program is Open-Source under the BSD-3 License.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.