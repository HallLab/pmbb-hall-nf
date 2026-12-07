# pmbb-hall-nf

ExWAS and rare-variant burden (SAIGE) on PMBB, for any phenotype defined in a phenotype
catalog. Hall Lab. Design and decisions: [`ARCHITECTURE.md`](ARCHITECTURE.md).

**Status: skeleton.** Only input checking runs. Blocks B1–B6 are not built yet.

This repo is the **tool**. It holds no project-specific phenotypes or run sheets. Those
live in the analysis repo that calls it, such as
[HallLab/hl](https://github.com/HallLab/hl) (`config/phenotypes.yaml`, `config/runs/`).
The test catalog in `tests/phenotypes.yaml` is a copy pinned to the synthetic data.

## Run

```bash
module use /project/hall_shared/env/modulefiles
module load nextflow/26.04.6

# synthetic data, local, seconds
nextflow run /project/hall/tools/pmbb-hall-nf -profile test

# PMBB on the LPC -- from a login node, inside tmux
nextflow run /project/hall/tools/pmbb-hall-nf -profile lpc,pmbb_v4 \
    --phenotypes /project/hall/analysis/hl/config/phenotypes.yaml \
    --runs       /project/hall/analysis/hl/config/runs/pmbb_hl.csv \
    --outdir     <dir>
```

## Inputs

| | what | flag |
|---|---|---|
| phenotype catalog | what each phenotype is | `--phenotypes` (required) |
| run sheet | what to run on which phenotype | `--runs` (required) |

Run sheet columns: `unit, phenotype, sample_filter, ancestries, arms, mask_schemes`.
Lists are `;`-separated. The fixed values are:

- ancestries: `combined`, `EUR` and `AFR` (all three when empty)
- arms: `exwas`, `burden`
- mask schemes: `custom`, `brava` and `brava_am` (all three when empty and burden is on)

The `syn` synonymous control is added to every burden unit automatically.

## Relation to PMBB-NF

[`pmbb-nf-toolkit-saige-family`](https://github.com/PMBB-Informatics-and-Genomics/pmbb-nf-toolkit-saige-family)
is cloned at `/project/hall/tools/pmbb-nf` and pinned at commit `9959270`. It is **not
forked**: upstream publishes a single-commit scrubbed mirror, which rewrites history on
every publish. It is the candidate engine for B4 (SAIGE step 1/2). See ARCHITECTURE.md
§0 for what must be shown before it is adopted.

## Layout

```
main.nf                 entry point
nextflow.config         params, profiles
conf/                   base (resources), lpc (LSF), pmbb_v4 (release paths), test
modules/local/          one process per file
bin/                    the Python each process calls
containers/             our images (Dockerfile + VERSION), pushed to ghcr.io/halllab by CI
tests/                  make_test_data.py, the synthetic data it writes, the test catalog
```

## Containers

Every process runs in a container; the pipeline never activates a venv. Our own images
live in `containers/<name>/` and are built by `.github/workflows/containers.yml`:

| image | used by | tag |
|---|---|---|
| `ghcr.io/halllab/hall-py` | `bin/*.py` | `containers/hall-py/VERSION` |

Tags are immutable: CI refuses to push a VERSION that already exists. To change an
image, edit it and bump its VERSION in the same commit. SAIGE is pinned at 1.5.0
(`/project/hall/tools/saige/1.5.0/saige_1.5.0.sif` on the LPC).

## Tests

`tests/make_test_data.py` writes ~120 synthetic people, each following a hand-written
scenario with its expected status per phenotype (`tests/data/expected_cohorts.tsv`).
The expectations are written by hand on purpose. If they were computed by the code under
test, they would test nothing. Rerunning it rewrites the same bytes.
