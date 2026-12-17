# DMSRoute tutorials

These five guided notebooks use the public Python API of **DMSRoute 0.1.2**. They show how to discover source datasets, acquire and standardize them, process raw local tables directly, inspect variants and scores, and run a YAML collection. Follow them in order for context; each notebook acquires its own inputs.

| Notebook | Main workflow |
| --- | --- |
| [01 — Dataset discovery](01_dms_dataset_discovery.ipynb) | Search ProteinGym and MaveDB catalogs; inspect exact-ID metadata. |
| [02 — Dataset acquisition](02_dataset_acquisition.ipynb) | Acquire one score set and source-specific batches; inspect bundles; resolve optional snapshot metadata. |
| [03 — Standardization and quality](03_standardization_and_quality.ipynb) | Compare source-specific and common columns; build directly from raw local source tables; validate rows. |
| [04 — Variants, scores, and quality control](04_variants_scores_and_quality_control.ipynb) | Reconstruct variants, inspect row status, transform one assay's scores, and plot. |
| [05 — YAML collection](05_yaml_pipeline_and_reproducible_collection.ipynb) | Validate the tracked [pipeline descriptor](configs/pipeline.yml), dry-run, and execute two sources. |

These guided notebooks complement the four [standalone examples](../examples/) and the `dmsroute` CLI. The CLI and notebooks use the same library; `run_pipeline()` is the Python entry point for YAML-driven collection.

## Install from a clone

DMSRoute requires Python 3.11 or newer. From the repository root, create and activate a virtual environment, then install the local checkout and Jupyter:

```bash
python -m venv .venv
# Activate .venv for your shell, then:
python -m pip install -e . jupyterlab ipykernel
python -m ipykernel install --user --name dmsroute-tutorials --display-name "DMSRoute tutorials"
python -m jupyter lab
```

Select the **DMSRoute tutorials** kernel. Notebook 04 additionally needs Matplotlib: `python -m pip install matplotlib`. With uv, `uv sync --group tutorials` installs all of these, and `uv run pytest --nbmake tutorials/` executes every notebook (this is what CI runs). DMSRoute's core dependencies in [`pyproject.toml`](../pyproject.toml) provide pandas, NumPy, Requests, PyYAML, PyArrow, and Typer. Each first setup cell prints the imported version; the validated version is 0.1.2. A mismatched or non-checkout import is explicitly flagged.

Launch Jupyter from the repository root or `tutorials/`. Both directories work. The notebooks discover the checkout with `pyproject.toml` and `dmsroute/_version.py` and do not require the former centralized tutorial repository. Their shared source cache is `~/.cache/dmsroute`; validated cache entries are reused without a forced refresh. Generated bundles, raw assay extracts, figures, summaries, and run configuration copies go under ignored `tutorials/outputs/<notebook>/<UTC-run-id>/`. The YAML pipeline also uses ignored `.cache/dmsroute_tutorials/` for its fixed local source paths. To rerun without downloading unchanged resources, retain these caches and run a fresh notebook kernel; each notebook writes to a new output directory.

## API coverage

| Public workflow | Notebook | Main APIs |
| --- | --- | --- |
| Catalog discovery | 01 | `list_datasets()`, `get_dataset_metadata()` |
| Cached individual and batch acquisition | 02; reused in 03–04 | `FilesystemCache`, `download_and_standardize_dataset()`, `download_and_standardize_datasets()` |
| Direct standardization of raw local tables | 03 | `build_proteingym_dataset()`, `build_proteingym_indel_dataset()`, `build_mavedb_dataset()`, `validate_standard_dataset()` |
| Variant parsing and reconstruction | 04 | `parse_variant()`, `parse_variant_series()`, `parse_hgvs_pro()`, `apply_mutations()`, `variant_to_sequence()`, `hgvs_to_sequence()` |
| Within-assay score processing | 04 | `compute_wt_score()`, `add_wt_relative_score()`, `add_zscore()`, `add_minmax()` |
| Configured collection | 05 | `load_pipeline_config()`, `validate_pipeline_config()`, `run_pipeline()` |

`add_pseudo_binary_label()` is available in the public API but is not needed to teach this collection: pseudo-labels require an explicitly chosen threshold and direction, and are not experimental classifications. The standalone [score-transform example](../examples/04_transforms_and_pseudo_labels.ipynb) covers that optional operation.

## Source IDs, network, and disk

The notebooks use ProteinGym `BRCA1_HUMAN_Findlay_2018` (substitutions), `PIN1_HUMAN_Tsuboyama_2023_1I6C` (multiple substitutions), and `ODP2_GEOSE_Tsuboyama_2023_1W4G_indels` (indels), plus MaveDB permanent score-set URNs `urn:mavedb:00000081-a-1` and `urn:mavedb:00000081-a-2`. The ProteinGym BRCA1 assay and MaveDB BRCA1 depletion score set are distinct experiments. Exact IDs provide catalog identity, not biological equivalence. Live catalog results, row counts, and metadata can change; inspect each run's summaries.

Live MaveDB API calls and uncached ProteinGym resources need internet access. ProteinGym downloads a shared benchmark resource rather than just the selected assay; current remote file sizes observed during this migration were about 92.7 MB for substitutions and 17.1 MB for indels. The first uncached run can therefore use more disk and network than the selected table suggests. Notebook 02 resolves metadata for [Zenodo record 20840937](https://zenodo.org/records/20840937), an approximately 1.91 GB MaveDB bulk snapshot. Its archive download and snapshot discovery branch remain **disabled by default**. To run that optional branch deliberately, set `DOWNLOAD_FULL_SNAPSHOT = True` in Notebook 02; it calls `fetch_mavedb_snapshot()`, opens the archive catalog with `MaveDBBulkCatalog`, and compares a selected historical score set with current API acquisition. Allow space and time for the full archive. The default MaveDB acquisition and the YAML pipeline use the current API, not the fixed snapshot.

## Scientific and redistribution boundaries

Source-specific scores can differ in direction, scale, normalization, and experimental endpoint. A common schema does not harmonize their biological meaning. `score_raw` retains the source value; Notebook 04 applies transformations only within one MaveDB assay and prints how many rows were excluded from numerical processing. A successful dataset acquisition can still contain rows with `Error` or `Unsupported` status. ProteinGym indel mutant sequences are source-provided; a missing positional variant string does not by itself indicate failure. The notebooks do not silently drop problematic rows.

The tracked [YAML descriptor](configs/pipeline.yml) configures ProteinGym indels and MaveDB API acquisition. Notebook 05 copies it and writes a resolved runtime configuration under its ignored output directory, leaving the tracked file unchanged during execution. It also reuses a checksum-validated cached ProteinGym resource if present.

DMSRoute's MIT **software** license does not grant redistribution rights for ProteinGym or MaveDB experimental tables. Source metadata and acquisition summaries should be retained with any downstream use. The tutorials keep downloaded tables and generated artifacts out of Git; verify each dataset's own terms before redistribution.
