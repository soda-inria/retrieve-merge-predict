# Retrieve, Merge, Predict: Augmenting Tables with Data Lakes

This repository contains the code of a benchmark for **table augmentation**: given a small table with a column to predict, it searches a large collection of tables for useful extra columns, joins them to the small table, and measures whether prediction improves. The large collection is a **data lake** and the small table is a **base table**; joining lake columns onto the base table adds **features** that a model can use. The code is the one behind the paper *Retrieve, Merge, Predict: Augmenting Tables with Data Lakes* (published in TMLR, available [here](https://doi.org/10.48550/arXiv.2402.06282)); it is for people who want to run that benchmark, reproduce parts of it, or test their own retrieval and join methods on a data lake.

If you have five minutes, go to [Quick start](#quick-start): it runs the whole pipeline on a small example data lake. All technical terms are defined in [Key terms](#key-terms).

## NOTICE: refactor and differences from the TMLR results

This repository was refactored on **2026-12-19** by an AI coding agent working with the maintainer. The environment setup moved from conda/pip files to [pixi](https://pixi.sh), the code was ported to current library versions, and this README was rewritten.

What changed, and what was checked, compared with the TMLR paper:

- **Code.** Between the paper's tag (`tmlr-submission`) and the current code there is no change to models, selectors, preprocessing, hyperparameters or random seeds. The only behaviour-changing source edit is `maintain_order="left"` on the joins that build the augmented table. It is needed on polars 1.0 and later to keep the joined rows aligned with the target; on the tag's polars 0.20.5 it has no effect. The other source changes only adapt calls to newer library APIs.
- **Libraries.** The `latest` environment (used for the current code) has newer libraries than the paper: polars 2.2, pandas 2.3, scikit-learn 1.10, skrub 0.12, datasketch 2.0, CatBoost 1.2.10. MinHash (an approximate search method) selects slightly different candidates under datasketch 2, and MinHash indices built with datasketch 1.x cannot be queried with datasketch 2. The `tmlr` environment keeps the paper's versions.
- **Checks on the small lake.** On `binary_update`, with 2 base tables and 2-3 folds, CatBoost was compared with the published 10-fold results: 17 of 20 (table x retrieval method x selector) cells fell inside the published min-max range, 2 more were within 0.001 of it, and 12 of 20 inside the interquartile range. One cell was clearly outside: Company Employees, MinHash, highest containment, -0.003 against a published median of 0.054. Most medians were within 0.02 R2 of the published median; two were 0.03 and 0.04 away.
- **RidgeCV.** The published `full_join` values are often hugely negative, and this is confirmed in the port. This instability is also in the paper's data and is acknowledged in the paper's appendix; see the [WARNING](#warning-results-will-not-match-the-paper-exactly).
- **Neural models.** RealMLP and ResNet were run on one fold only. Their values are in the same range as the published ones; this is not a thorough check.
- **Not checked.** The other data lakes, Open Data US, Starmie, Lazo, the `dfs` aggregation, and runtime/memory numbers.

## WARNING: results will not match the paper exactly

Results obtained with this code may differ from the numbers in the paper, and that is expected. The reasons are:

- **The splits have no seed.** The train/test splits (`GroupShuffleSplit`) are called without a random seed, so the folds are different on every run. Per-run values cannot be reproduced exactly; only distributions can be compared.
- **Library versions differ.** Even with the same source code, newer libraries change numerical details. MinHash candidate sets shift because datasketch 2 uses a different hash scheme.
- **MinHash candidates differ.** A different candidate set changes which tables are joined, and therefore the score.
- **RidgeCV is numerically unstable on wide joins.** It can give extremely negative R2, in both the paper's runs and the test runs that were executed for the port. In the paper's experimental campaign, runs show the same problem (down to about -1.2e17, and -7e27 in one row), and the appendix acknowledges it.
- **Timing depends on hardware.** Runtime and memory numbers from a laptop are not comparable with the cluster used for the paper.

The original full experiments ran on a computing cluster that the authors can no longer access, so **the full experimental campaign cannot be reproduced exactly today**. What you can do is run the pipeline end to end on the small `binary_update` data lake (and on other lakes you obtain) and compare distributions, not exact per-run values.

The per-run result files of the paper are not included in this repository.

## Which version should I use?

The TMLR paper is the main target of this repository. The VLDB version is much older and is kept for reference only.

| I want to... | Code to use | pixi environment |
| --- | --- | --- |
| Run the TMLR paper's experiments | git tag `tmlr-submission` | `tmlr` |
| Build on the code, or run new experiments | the current code (`main`) | `latest` |
| Look at the older VLDB version (reference only) | git tag `vldb_revision` | `legacy` |

The reason for the split: the `tmlr` environment has the paper's old library pins, and the current code uses newer library names that those pins do not provide. So the paper's code runs on the tag, and the current code runs on `latest`; they are not interchangeable. [Reproducing the TMLR paper](#reproducing-the-tmlr-paper) gives the exact commands.

## Quick start

This runs metadata creation, index preparation, querying and an evaluation on the small `binary_update` data lake (YADL Binary), using one base table, one fold, CatBoost and two join selectors.

1. **Install pixi** (a package manager that creates the environments):

   ```sh
   curl -fsSL https://pixi.sh/install.sh | bash
   ```

2. **Install the current environment**, from the root of this repository:

   ```sh
   pixi install -e latest
   ```

   The first install downloads packages and can take several minutes. Always pass `-e` to specify the environment to use; there is no default environment.

3. **Download and unpack the small data lake** (about 300 MB, 295 MiB). The archive is `binary.tar.gz` in the Zenodo record and contains the folder `binary_update/`:

   ```sh
   curl -L -o data/binary_update.tar.gz \
     "https://zenodo.org/records/12607873/files/binary.tar.gz?download=1"
   tar xzf data/binary_update.tar.gz -C data/
   ```

   This creates `data/binary_update/` with 70 parquet tables. If your checkout already contains `data/binary_update.tar.gz`, skip the download.

4. **Build the metadata** for the lake:

   ```sh
   pixi run -e latest create-metadata -- data/binary_update
   ```

5. **Build the index for exact matching**:

   ```sh
   pixi run -e latest prepare-retrieval -- config/retrieval/prepare/prepare-exact_matching-binary_update.toml
   ```

6. **Query the index** for the base tables:

   ```sh
   pixi run -e latest query -- config/retrieval/query/query-exact_matching-binary_update.toml
   ```

7. **Run a small evaluation.** Save the following as `config/evaluation/general/config-quickstart.toml`:

   ```toml
   ["run_parameters"]
   task = "regression"
   debug = false
   n_splits = [1]
   test_size = 0.2
   split_kind = "group_shuffle"

   ["join_parameters"]
   join_strategy = "left"
   aggregation = ["first"]

   ["evaluation_models"]
   chosen_model = ["catboost"]
   catboost.iterations = 300
   catboost.od_type = "Iter"
   catboost.od_wait = 10
   catboost.l2_leaf_reg = 0.01

   ["estimators"]
   no_join.active = false
   best_single_join.active = true
   full_join.active = true

   ["query_cases"]
   data_lake = ["binary_update"]
   join_discovery_method = ["exact_matching"]
   table_path = ["data/source_tables/yadl/company_employees-yadl-depleted.parquet"]
   query_column = "col_to_embed"
   top_k = [30]
   ```

   Then run it:

   ```sh
   pixi run -e latest run -- --input_path config/evaluation/general/config-quickstart.toml
   ```

8. **Find the results.** Each run prints a run name (for example `0000-q3jb7xc3`) and writes its output under `results/logs/<run-name>/`: the per-run JSON files are in `json/`, the logs in `run_logs/`, and the config in `<run-name>.cfg`. Query results are under `results/query_results/binary_update/`.

Measured on a M3 Macbook Air: metadata about 20 s, exact-matching index about 30 s, query about 1 s, evaluation about 30 s (one fold, two selectors). The numbers in the evaluation differ between runs because the split has no seed. To run MinHash as well, use `prepare-minhash-binary_update.toml` (slower to index) and `query-minhash-binary_update.toml`, then add `"minhash"` to `join_discovery_method` in the evaluation config.

## Key terms

- **Data lake**: a large collection of tables that are not designed to be used together.
- **Base table**: the table you want to predict on. It must contain a column named `target` (the value to predict) and a **query column** (a column whose values are used to search the lake, such as a name, county or title).
- **Join candidate**: a pair of columns, one in the base table and one in a lake table, whose values overlap enough to be joinable.
- **Containment**: for a query column Q and a candidate column X, the fraction of distinct values of Q that also appear in X: `|Q ∩ X| / |Q|`.
- **Retrieval method**: the algorithm that finds join candidates. `exact_matching` compares values exactly; `minhash` approximates the comparison with hashing (a technique called LSH) and is faster on large lakes; `minhash_hybrid` re-ranks MinHash candidates at query time.
- **Join selector**: the rule that decides which candidates to join and builds the augmented table.
- **Aggregation**: when several lake rows match one base row, how those rows are reduced to one (for example `first`, `mean`, or `dfs`).
- **Fold**: one train/test split of the base table. The paper reports results over 10 folds.
- **R2**: the coefficient of determination. 1 is a perfect prediction, 0 is no better than predicting the mean, and a negative value is worse than that.
- **YADL**: *Yet Another Data Lake*, a synthetic data lake built from the YAGO3 knowledge base.

## How the pipeline works

The pipeline is split into four steps so that slow operations can be done once and reused.

### Step 1: metadata

The script `scripts/preparation/metadata_creation.py` scans a data lake folder and writes a small JSON description for every `.parquet` file it finds. The metadata is used by all later steps. It assumes that all lake tables are parquet files and stops with an error if it finds none.

```sh
pixi run -e latest create-metadata -- PATH_DATA_FOLDER
```

The folder name is used as the name of the data lake throughout the pipeline: `data/binary_update` becomes `binary_update`. Add `--flat` to scan only the top folder, not subfolders. Output goes to `data/metadata/DATA_LAKE_NAME/`, with an index in `data/metadata/_mdi/md_index_DATA_LAKE_NAME.pickle`.

### Step 2: retrieval indices

This offline step builds the data structures used by each retrieval method. Depending on the method it can take a long time and a lot of disk space, so it is done once per data lake and method.

```sh
pixi run -e latest prepare-retrieval -- [--repeats REPEATS] CONFIG_FILE
```

`--repeats` repeats the preparation, which is only useful for timing it. In a configuration file, `n_jobs` is the number of parallel jobs; `-1` means all available CPU cores. Sample configurations are in `config/retrieval/prepare/` (files whose names start with `prepare`).

A MinHash configuration:

```toml
[["minhash"]]
metadata_dir="data/metadata/wordnet_full"
num_perm=128
n_jobs=-1
```

`ExactMatchingIndex` supports one query column per case, so each base table and query column needs its own entry:

```toml
[["exact_matching"]]
metadata_dir="data/metadata/wordnet_full"
base_table_path="data/source_tables/yadl/company_employees-yadl.parquet"
query_column="col_to_embed"
n_jobs=-1

[["exact_matching"]]
metadata_dir="data/metadata/open_data_us"
base_table_path="data/source_tables/open_data_us/housing_prices-open_data.parquet"
query_column="County"
n_jobs=-1
```

The indices are written to `data/metadata/_indices/DATA_LAKE_NAME/`.

### Step 3: queries

Querying is separate from indexing because it is much faster and because some methods (such as MinHash) do most of the work during indexing. Queries are run offline and stored, so the evaluation can load them without recomputing.

```sh
pixi run -e latest query -- CONFIG_FILE
```

Sample configurations are in `config/retrieval/query/`. Query results go to `results/query_results/DATA_LAKE_NAME/`. For Hybrid MinHash, set `hybrid=true` in the query configuration; the re-ranking then happens at query time.

### Step 4: evaluation

`main.py` reads an evaluation configuration, loads the precomputed queries, builds the augmented tables with each active join selector, trains the model on each fold, and records the metrics.

```sh
pixi run -e latest run -- --input_path CONFIG_FILE
```

Evaluation configs are in `config/evaluation/`: `general/` for the default-parameter experiments and `aggregation/` for the aggregation experiments. The older VLDB tag also has `config/evaluation/other/`. A config lists:

- `run_parameters`: task (`regression` or `classification`), number of folds (`n_splits`), test size, and split kind.
- `join_parameters`: the join strategy (always `left`) and the `aggregation`.
- `evaluation_models`: one or more of `catboost`, `ridgecv`, `realmlp`, `resnet`.
- `estimators`: which join selectors are active, and their parameters. `no_join` is the baseline with no join; `best_single_join` keeps the candidate with the best validation score; `full_join` joins all candidates; `highest_containment` joins the candidate with the highest containment; `stepwise_greedy_join` adds candidates one at a time, keeping the ones that help.
- `query_cases`: the data lake, the retrieval method, the base table path, the query column and the number of candidates (`top_k`).

Very large configurations (all tables, all retrieval methods, all selectors, 10 folds, several models) take many hours per lake.

## Reproducing the TMLR paper

The paper's code is the git tag `tmlr-submission`, and it must be run with the `tmlr` environment. The current code cannot run in `tmlr`, because it uses newer library names that the paper's pins do not provide; the tag's code is not supported on `latest`. The two are not interchangeable.

To get a copy of the tag, use a git worktree and copy the pixi files into it. This leaves your working tree untouched:

```sh
git worktree add ../rmp-tmlr tmlr-submission
cp pixi.toml pixi.lock ../rmp-tmlr/
cd ../rmp-tmlr
pixi install -e tmlr
```

At the tag, the entry scripts are at the root of the repository (`metadata_creation.py`, `prepare_retrieval_methods.py`, `query_indices.py`, `main.py`). Run them as plain `python` commands, not with the pixi tasks: the tasks point to the current layout (`scripts/preparation/...`), which does not exist at the tag.

```sh
pixi run -e tmlr python metadata_creation.py data/binary_update
pixi run -e tmlr python prepare_retrieval_methods.py config/retrieval/prepare/prepare-exact_matching-binary_update.toml
pixi run -e tmlr python query_indices.py config/retrieval/query/query-exact_matching-binary_update.toml
pixi run -e tmlr python main.py --input_path config/evaluation/general/config-quickstart.toml
```

The worktree contains only the base tables, because `data/` and `results/` are not versioned. Put the data lake there (step 3 of the quick start) and prepare the metadata and queries inside the worktree, or copy the prepared `data/metadata/` and `results/query_results/` folders in. If you created `config/evaluation/general/config-quickstart.toml` in the main checkout, copy that file into the worktree too; the tag ships only the paper's configs.

For the paper's own configurations, start from `config-binary.toml` (CatBoost; change `chosen_model = ["linear"]` to `["catboost"]` first, see [Known limitations](#known-limitations)) and `config-base.toml` (RealMLP and ResNet). Both are in `config/evaluation/general/`.

What to expect:

- The `tmlr` environment is the closest you can get to the paper's numbers.
- The splits have no seed, so a rerun gives different folds. Compare distributions, not exact per-run values.
- Even with the authors' per-run files, only the prediction columns of the paper's tables and figures can be regenerated exactly; the runtime table cannot.

The older VLDB version is the tag `vldb_revision`, run with the `legacy` environment, using the same worktree recipe. It is kept for reference only.

## Repository layout

```
README.md                 this file
LICENSE                   Apache-2.0
pixi.toml, pixi.lock      environments and tasks
main.py                   run an evaluation config
main_slurm.py             run it on a SLURM cluster
query_indices.py          query prepared retrieval indices
profile_retrieval.py      profile retrieval time and memory
config/
  retrieval/prepare/      index preparation configs
  retrieval/query/        query configs
  evaluation/             experiment configs (general/, aggregation/)
data/
  source_tables/          base tables (the only versioned data)
scripts/
  preparation/            metadata, index preparation, Starmie import
  evaluation/             result summaries
  plotting/               paper figures
src/                      pipeline code
legacy/                   pre-pixi environment files (reference only)
results/                  run outputs (not versioned)
```

## Environments and tasks

Install [pixi](https://pixi.sh), then install the environment you need from the root of the repository:

```sh
pixi install -e latest
pixi install -e tmlr
pixi install -e legacy
```

There is no automatic default environment: bare `pixi install` or `pixi run` targets an empty `default` environment, so always pass `-e latest`, `-e tmlr` or `-e legacy`.

| Environment | Contents | Use it for |
| --- | --- | --- |
| `latest` | Current libraries on Python 3.12: polars 2.2, pandas 2.3, scikit-learn 1.10, skrub 0.12, datasketch 2.0, CatBoost 1.2.10. | The current code, new experiments, data preparation. |
| `tmlr` | The TMLR freeze on Python 3.10: polars 0.20.5, pandas 2.2.2, numpy 1.26.4, scikit-learn 1.5.1, torch 2.4.1 (CPU), pytabkit 0.0.1, datasketch 1.5.9. | The tag `tmlr-submission`. Only `osx-arm64` and `linux-64`. |
| `legacy` | The VLDB-era pins on Python 3.10: pandas 1.5.3, polars 0.20.5, scikit-learn 1.2.2, datasketch 1.5.9, woodwork 0.24, featuretools 1.26. | The tag `vldb_revision` (reference only). |

Commands are run through pixi with `pixi run -e <env> <task>`. Most steps also have a named task:

| Task | Command | Purpose |
| --- | --- | --- |
| `run` | `python main.py` | Run the experiment pipeline from a config file. |
| `slurm` | `python main_slurm.py` | Submit experiments to a SLURM cluster with `submitit`. |
| `create-metadata` | `PYTHONPATH=. python scripts/preparation/metadata_creation.py` | Build the metadata index for a data lake. |
| `prepare-retrieval` | `PYTHONPATH=. python scripts/preparation/prepare_retrieval_methods.py` | Prepare retrieval-method indices. |
| `query` | `python query_indices.py` | Query prepared retrieval indices. |
| `profile-retrieval` | `python profile_retrieval.py` | Profile retrieval time and memory. |
| `lint` | `pre-commit run --all-files` | Run the pre-commit hooks. |

Add arguments after `--`, for example `pixi run -e latest run -- --input_path CONFIG_FILE`.

Notes:

- Supported platforms are `osx-arm64`, `linux-64` and `osx-64`. The `tmlr` environment is locked only for `osx-arm64` and `linux-64`, because torch 2.4.1 has no `osx-64` build. Running on another platform requires editing `platforms` in `pixi.toml` and re-locking.
- The tasks always run the code currently in the repository. To run a tag, use the worktree recipe and plain `python` commands.
- `results/` and the contents of `data/` (the lake, metadata, indices, queries) are not versioned. Only `data/source_tables/` is in the repository.
- `main.py` and `main_slurm.py` force `POLARS_MAX_THREADS=32`, which can oversubscribe the cores when several runs execute at once.
- `slurm` needs `submitit` and `apprise` (not installed in `legacy`) and a `discord_credentials.txt` file in the working directory: `main_slurm.py` reads it at the start, before parsing arguments. Use `main.py` if you do not have it.
- `setuptools` is pinned below 81 because `woodwork` imports `pkg_resources` at import time.
- `pandas` is pinned below 3 in `latest`, because the latest `woodwork`/`featuretools` releases do not support pandas 3; this keeps the `dfs` aggregation working. `tmlr` does not include `woodwork`/`featuretools` at all (the frozen versions need pandas < 2), so `dfs` is not available there; use `latest` or `legacy`.
- The pre-pixi environment files are in `legacy/` for reference; see `legacy/README.md`. Update `pixi.toml`, not those files.

## Data

**YADL** (Yet Another Data Lake) is a synthetic data lake built from the YAGO3 knowledge base. Four variants are used in the paper. They are on Zenodo in record [12607873](https://zenodo.org/records/12607873) (the TMLR upload, with anonymised file names) and, under the names used by the code, in record [10624396](https://zenodo.org/doi/10.5281/zenodo.10600047). The two records contain the same archives.

| Paper name | Name in the code | Archive in record 12607873 | Size |
| --- | --- | --- | --- |
| YADL Binary | `binary_update` | `binary.tar.gz` | 295 MiB |
| YADL Base | `wordnet_full` | `yadl_base.tar.gz` | 9.1 GiB |
| YADL 10k | `wordnet_vldb_10` | `yadl_10k.tar.gz` | 4.5 GiB |
| YADL 50k | `wordnet_vldb_50` | `yadl_50k.tar.gz` | 22.6 GiB |

The small `binary_update` lake (about 300 MB) should be used for setting up the environment and debugging. Only the YADL archives are on Zenodo. **Open Data US** is a real data lake used in earlier work (Nargesian et al. 2018; Metam), but it is not part of these Zenodo records and not included in this repository, so the Open Data experiments cannot be run without obtaining it separately.

The base tables are in `data/source_tables/`, which is the only versioned part of `data/`. They come from:

- *Company Employees* — [Kaggle](https://www.kaggle.com/datasets/iqmansingh/company-employee-dataset), CC0.
- *Housing Prices* — [Zillow Research](https://www.zillow.com/research/data/).
- *US Accidents* — [Kaggle](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents), CC BY-NC-SA 4.0.
- *US Elections* — [Harvard Dataverse](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/VOQCHQ), CC0.
- *Schools* — an internal table from the Open Data US lake.
- *US County Population* — an internal table from YADL.

The tables were pre-processed before the experiments; the steps are described in this repository and in the [YADL preparation repository](https://github.com/rcap107/YADL).

Two requirements apply to any new table:

- All tables (base tables and lake tables) must be stored as **parquet**; the pipeline reads them with `pl.read_parquet`.
- Every base table must contain a column named **`target`** with the value to predict. Rename your prediction column to `target` before using it.

YADL is derived from YAGO3 ([source](https://yago-knowledge.org/getting-started)) and shares its CC BY 4.0 licence.

## Known limitations

- **Results differ between runs.** The splits are not seeded (`GroupShuffleSplit` in `src/methods/evaluation.py`), so folds change on every run. See the [WARNING](#warning-results-will-not-match-the-paper-exactly).
- **`chosen_model = ["linear"]` does not work.** `config/evaluation/general/config-binary.toml` and the two `config/evaluation/general/config-vldb-new_tables-*.toml` files set it, but `linear` is not a model that the code can build. Change it to `catboost` or `ridgecv` before running. `ridgecv` is the TMLR paper's model (scikit-learn `RidgeCV`); it is the VLDB paper's `linear` model that it does not reproduce.
- **RidgeCV can blow up.** On wide joins, `ridgecv` can give extremely negative R2. This is in the paper's data too and is acknowledged in its appendix; it is not caused by the refactor.
- **`top_k_full_join` is not implemented.** No `TopKFullJoin` class exists, so that selector fails if enabled. Most evaluation configs disable it; use `full_join` instead.
- **`execute_join(on=...)` returns `None`.** The `on=` branch of `execute_join` in `src/utils/joining.py` is missing its `return`. The pipeline never uses that branch (it uses `left_on`/`right_on`), so this does not affect the results.
- **Three old scripts import modules that no longer exist**: `scripts/evaluate_minhash_indices.py`, `scripts/prototype_countvectorizer.py` and `scripts/join_aggregator_metrics.py.py`. They are not part of the pipeline.
- **Evaluation is slow.** A RealMLP fit on CPU can take about 10 minutes, and the paper's full grid takes many hours per data lake. On macOS, much of the time is `memory_profiler` spawning a process per call, plus the per-candidate refits.
- **MinHash indices are version-specific.** Indices built with datasketch 1.x (`tmlr`, `legacy`) cannot be queried with datasketch 2 (`latest`): the permutation schemes differ. Rebuild the indices in the environment you will query them from.
- **The `movies` table is not the paper's Movies.** The repository's `movies` table has 3,837 rows; the paper's "Movies" statistics (7,397 rows) correspond to `movies_large`. The paper's main text also names fewer base tables than the configs list.
- **Lazo and Starmie need external services** and were not tested; see the next section.

## Starmie and Lazo

**Starmie** is a separate system that is not managed by pixi. To use it, run it from the fork that contains the modifications for this pipeline: [rcap107/starmie](https://github.com/rcap107/starmie), a fork of the [original repository](https://github.com/megagonlabs/starmie). Then import its results:

```sh
PYTHONPATH=. python scripts/preparation/import_from_starmie.py PATH_TO_STARMIE_RESULTS
```

The script reads the Starmie parquet files and writes the index pickles that the pipeline loads; the directory name becomes the data lake name. Starmie was not tested in the refactor.

**Lazo** is not managed by pixi either. `lazo-index-service` is only a client; it needs a running Lazo server, at `localhost:15449` by default. It was not tested in the refactor.

## Citation and licence

If you use this code or data, please cite:

> Riccardo Cappuzzo, Aimee Coelho, Félix Lefebvre, Paolo Papotti, Gaël Varoquaux: Retrieve, Merge, Predict: Augmenting Tables with Data Lakes. Trans. Mach. Learn. Res. 2025 (2025)

```
@article{
cappuzzo2025retrieve,
title={Retrieve, Merge, Predict: Augmenting Tables with Data Lakes},
author={Riccardo Cappuzzo and Aimee Coelho and F{\'e}lix Lefebvre and Paolo Papotti and Ga{\"e}l Varoquaux},
journal={Transactions on Machine Learning Research},
issn={2835-8856},
year={2025},
url={https://openreview.net/forum?id=4uPJN6yfY1},
note={}
}
```

The code is released under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0); see `LICENSE`. The datasets keep their own licences, listed in [Data](#data).

## Contributing and questions

Questions, bug reports and pull requests are welcome: open an issue at <https://github.com/soda-inria/retrieve-merge-predict/issues>.
