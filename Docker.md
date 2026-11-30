# Docker Usage

SPADES provides a two-stage Dockerfile that builds the `spades` Conda environment, installs the bundled GOTTCHA2 package, and copies runtime files into a slim Debian image.

For an overview and database download instructions, see [README.md](README.md).

## Build locally

From the repository root:

```bash
docker buildx build -t spades-g2:local .
```

Optional multi-platform build/publish examples:

```bash
docker buildx build --platform linux/arm64 -t spades-g2:[DATE]-arm64 .
docker buildx build --platform linux/amd64 -t spades-g2:[DATE]-amd64 .
docker buildx build --platform linux/amd64,linux/arm64 -t spades-g2:[DATE] -t spades-g2:latest .
```

## Verify the image

The container includes `data/`, `scripts/`, `run_SPADES.sh`, and `post_install.sh`. Run the lightweight installation check:

```bash
docker run --rm -it spades-g2:local ./scripts/check_install.sh
```

This verifies tools, Python imports, bundled files, and Krona taxonomy wiring without analyzing sequencing reads.

## Analyze reads

Mount the input directory and the reference database from the host. Mount the database read-only to prevent accidental modification.

```bash
docker run --rm -it \
  -v "$PWD":/work \
  -v /path/to/gottcha_db:/db:ro \
  -w /work \
  spades-g2:local \
  /app/run_SPADES.sh \
    -i /work/reads.fastq.gz \
    -o /work/outdir \
    -p sample \
    -d /db/gottcha_db.species.fna \
    -t 8
```

Use a host directory containing your reads as the working directory or adjust `-v` mounts and paths to suit your setup. The output will be written to the mounted host directory.

Database files required depend on the mode:

| Mode | Required files next to the database base path |
| --- | --- |
| Default fast-profile | `<db>.syldb`, `<db>.zip`, `<db>.stats`, `<db>.tax.tsv` |
| `--std-profile` | `<db>.mmi`, `<db>.stats`, `<db>.tax.tsv` |
| Existing GOTTCHA2 BAM | `<db>.stats`, `<db>.tax.tsv` |

The image already includes `data/taxonomy_db` and `data/pathogen.tsv`. Use `--ont` for ONT reads, `--detection` for relaxed GOTTCHA2 thresholds, or `--std-profile` for full-index standard profiling. The optional `.mmi` index must be downloaded separately. HTML reports are self-contained; `--js-external` is deprecated.

For a fuller list of modes and flags, see the [usage guide](docs/USAGE.md) and [CLI reference](docs/REFERENCE.md).

## Run the bundled tests

The runtime image does not include the entire `test/` directory. Mount the repository to run the test script:

```bash
docker run --rm -it \
  -v "$PWD":/work \
  -w /work/test \
  spades-g2:local \
  ./test_run.sh
```

Ensure the test data and expected database files are available before running the examples.
