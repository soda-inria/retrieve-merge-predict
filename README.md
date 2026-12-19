Retrieve, Merge, Predict: Augmenting Tables with Data Lakes
===
This repository contains the code for implementing and running the pipeline 
described in the paper "Retrieve, Merge, Predict: Augmenting Tables with Data Lakes".

We model a scenaro where the user wants to apply a ML predictor on a base table, 
after augmenting it by adding features found in a data lake. 

This repository includes code necessary for: 
- Preparing and indexing an arbitrary data lake so that the tables it contains 
can be used by the pipeline
- Indexing the data lake using different retrieval methods, and querying the 
indices given a specific base table
- Run the evaluation pipeline on a given base table and data lake
- Track all the experimental runs
- Study the results and prepare the plots and tables used in the main paper


We use YADL as our data lake, a synthetic data lake based on the YAGO3 knowledge base. The YADL variants used in the paper
are available [on Zenodo](https://zenodo.org/doi/10.5281/zenodo.10600047).
The code for preparing the YADL variants can be found in [this repo]
(https://github.com/rcap107/YADL).

The base tables used for the experiments are provided in `data/source_tables/`.

**NOTE:** The repository relies heavily on the `parquet` format 
[ref](https://parquet.apache.org/docs/file-format/), and will expect all tables 
(both source tables, and data lake tables) to be stored in `parquet` format. 
Please convert your data to parquet before working on the pipeline.

**NOTE:** We recommend to use the smaller `binary_update` data lake and its 
corresponding configurations to set up the data structures and debug potential
issues, as all preparation steps are significantly faster than with larger data lakes.

# Dataset info
We used the following sources for our dataset:
- *Company Employees* [source](https://www.kaggle.com/datasets/iqmansingh/company-employee-dataset) - CC0
- *Housing Prices* [source](https://www.zillow.com/research/data/)
- *US Accidents* [source](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents) - CC BY-NC-SA 4.0
- *US Elections* [source](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/VOQCHQ) - CC0

The *Schools* dataset is an internal dataset found in the Open Data US data lake. 
The *US County Population* dataset is an internal dataset found in YADL.

YADL is derived from YAGO3 [source](https://yago-knowledge.org/getting-started) 
and shares its CC BY 4.0 license.

Datasets were pre-processed before they were used in our experiments. Pre-processing 
steps are reported in the [preparation repository](https://github.com/rcap107/YADL) 
and this repository.

**Important**: in the current version of the code, all base tables are expected 
to include a column named `target` that contains the variable that should
be predicted by the ML model. Please process any new input table so that the 
prediction column is named `target`.

### Starmie
To implement Starmie in our pipeline, we implemented modifications that are tracked in a 
[fork](https://github.com/megagonlabs/starmie) of the 
[original repository](https://github.com/rcap107/starmie).

The fork includes some additional bindings that we added to produce results in the
format required by the pipeline. 

Starmie is not managed by the pixi environments: it runs outside this
repository (from the fork), and its results are imported with
`scripts/preparation/import_from_starmie.py` (run as
`PYTHONPATH=. python scripts/preparation/import_from_starmie.py <STARMIE_DIR>`),
which reads the Starmie parquet files and writes the index pickles that the
pipeline loads.


# Installing the requirements
The Python environments are managed with [pixi](https://pixi.sh). Install pixi
(e.g. `curl -fsSL https://pixi.sh/install.sh | bash`, see the pixi documentation
for other platforms), then install the environment you need from the root of this
repository. There is no automatic default environment: bare `pixi install` or
`pixi run` target an empty `default` environment, so always pass `-e latest`,
`-e legacy` or `-e tmlr`.

`pixi.toml` defines three separate environments:

| Environment | Contents | Use it for |
| --- | --- | --- |
| `latest` | Current versions of the dependencies on Python 3.12, including `skrub` and `pytabkit`. | Working on HEAD, running new experiments, preparing data lakes. |
| `legacy` | The paper-era pins (Python 3.10, pandas 1.5.3, polars 0.20.5, ...). Does not include `skrub` or `pytabkit`. | Reproducing the VLDB results at the git tag `vldb_revision` (CatBoost and linear models only). |
| `tmlr` | The TMLR freeze (Python 3.10, pandas 2.2.2, scikit-learn 1.5.1, torch 2.4.1, pytabkit 0.0.1, ...). | Reproducing the neural-network runs at the git tag `tmlr-submission` (CatBoost, linear, RealMLP and ResNet models). Only on `osx-arm64` and `linux-64`. |

`latest` has been run end to end on the `binary_update` data lake. Results were
checked against the published ones for CatBoost (exact matching and MinHash,
full join and stepwise greedy): medians of 3 folds within about 0.02 R2 on two
base tables. The row order of the join result matters for this comparison;
`src/utils/joining.py` therefore passes `maintain_order="left"` on the joins that
build the augmented table (polars 1.x and later do not keep the left row order
by default, and the target is held separately from the joined features).

Install the environment you need:
```
pixi install -e latest
pixi install -e legacy
pixi install -e tmlr
```

Commands are run through pixi with `pixi run -e <env> <command>`. For example:
```
pixi run -e latest python main.py --input_path config/evaluation/general/config-binary.toml
```

Most steps also have a named task, so the same command can be written as
`pixi run -e latest run -- --input_path config/evaluation/general/config-binary.toml`.
Anything after `--` is passed to the script as a command line argument.

| Task | Command | Purpose |
| --- | --- | --- |
| `run` | `python main.py` | Run the experiment pipeline from a configuration file. |
| `slurm` | `python main_slurm.py` | Submit experiments to a SLURM cluster with `submitit`. |
| `create-metadata` | `PYTHONPATH=. python scripts/preparation/metadata_creation.py` | Build the metadata index for a data lake folder. |
| `prepare-retrieval` | `PYTHONPATH=. python scripts/preparation/prepare_retrieval_methods.py` | Prepare the retrieval-method indices from a configuration file. |
| `query` | `python query_indices.py` | Query the prepared retrieval indices from a configuration file. |
| `profile-retrieval` | `python profile_retrieval.py` | Profile runtime and peak memory of the retrieval methods. |
| `lint` | `pre-commit run --all-files` | Run the pre-commit hooks on all files. |

The tasks are available in all three environments, but `slurm` needs `submitit`
and `apprise`, which `legacy` does not install, and it expects a
`discord_credentials.txt` file in the working directory (read by `get_apobj()` at
the start of `main_slurm.py`'s `__main__` block, before argument parsing).

The tasks always run the code currently in this repository (HEAD). To run the
code from a paper tag, extract the tag into a separate directory and call the
scripts directly with the matching environment (`legacy` or `tmlr`), as described
in [Reproducing the paper](#reproducing-the-paper).

A few notes on the environments:

- Supported platforms are `osx-arm64`, `linux-64` and `osx-64`. The `tmlr`
  environment is only locked for `osx-arm64` and `linux-64`, because torch 2.4.1
  has no `osx-64` build. Running on a different platform requires editing
  `platforms` in `pixi.toml` and re-locking.
- `setuptools` is pinned below version 81 in `legacy` and `latest` because
  `woodwork` imports `pkg_resources` at import time, and newer setuptools no
  longer ships it.
- `results/` is not versioned, and neither are the data lake contents and the
  prepared metadata in `data/` (only the base tables in `data/source_tables/`
  are in the repository).
- Lazo is not managed by pixi: `lazo-index-service` is installed as a client,
  but it needs a separate Lazo server running, at `localhost:15449` by default.

The pre-pixi environment files (`environment.yaml`, `requirements.txt`,
`requirements-torch.txt`, `uv.lock`) have been moved to `legacy/` for reference;
see `legacy/README.md`.

### Known limitations of `latest`

- `pandas` is pinned below 3 for now. woodwork 0.31 / featuretools 1.31 (the
  latest releases) do not support pandas 3, which breaks the `dfs` aggregation.
  The pin can be lifted once woodwork supports pandas 3.
- MinHash index pickles built with `legacy` (datasketch 1.5.9, `legacy`
  permutation scheme) cannot be queried in `latest`: datasketch 2.x defaults to
  the `affine32` scheme, and comparing the two raises `ValueError: Cannot compute
  Jaccard given MinHash with different permutation schemes`. Rebuild the indices
  with `latest`; they use different hash values, so they select slightly
  different approximate candidates than the `legacy` indices.
- `config/evaluation/general/config-binary.toml` and
  `config-vldb-new_tables-*.toml` set `chosen_model = ["linear"]`, which is not
  one of the `SUPPORTED_MODELS` in `src/utils/constants.py`; change it (e.g. to
  `catboost`) before running those configs.
- `chosen_model = "ridgecv"` at HEAD does not reproduce the paper's `linear`
  baseline: `BaseJoinSelector.build_linear` uses `RidgeCV`, not
  `LinearRegression`. With HEAD's preprocessing (TableVectorizer:
  high-cardinality one-hot + PCA, numeric StandardScaler), RidgeCV scored about
  -0.35 and plain LinearRegression about 0 on the same 30-candidate join, versus
  0.19 for the paper's OneHotEncoder + LinearRegression. RidgeCV is also
  numerically unstable on wide joins (R2 down to -1e7 with `full_join` and
  `highest_containment` in the `tmlr` environment).
- Evaluation takes minutes per fold: about 25-115 s per estimator-fold for
  CatBoost on `binary_update`, and up to ~600 s for one `best_single_join`
  RealMLP fit on CPU. Most of that is `memory_profiler` spawning a process per
  call on macOS, plus the per-candidate refits, so the 10-fold, 7-table
  comparison takes hours.
- The train/test splits (`GroupShuffleSplit` in `src/methods/evaluation.py`) are
  not seeded, so reruns produce different folds.
- `main.py` forces `POLARS_MAX_THREADS=32`, which oversubscribes the cores when
  several processes run at once; set it to a smaller value when sharding runs.
- Lazo and Starmie are not managed by pixi. `lazo-index-service` is only a client
  and needs a running Lazo server; Starmie runs from its fork outside this
  repository.

### Known limitations of `tmlr`

- `woodwork` and `featuretools` are not installed. The frozen versions (woodwork
  0.24.0, featuretools 1.26.0) require pandas < 2 and cannot be installed next to
  the frozen pandas 2.2.2; the TMLR environment can only have had them via
  `--no-deps`. The tag imports them lazily, only for the `dfs` aggregation, which
  none of the TMLR evaluation configs use (they all set `aggregation = "first"`).
  Use `legacy` for the `dfs` aggregation.
- The freeze is only pinned for the packages with a direct role in the tag's
  code. `pytabkit`'s own optional backends (`dask`, `smac`, `hyperopt`, ...)
  resolve to newer versions than the freeze. They do not affect the RealMLP and
  ResNet runs.
- `pytorch` is a CPU build from conda-forge. `torch.cuda.is_available()` is
  therefore false: running on the GPU cluster needs a CUDA-enabled build.
- `datasketch` is pinned to 1.5.9, as in the freeze, so MinHash indices are
  compatible with the paper's index pickles (the same caveat as `legacy`: they
  cannot be queried with `latest`).
- The tag's `top_k_full_join` estimator is broken:
  `src/methods/evaluation.py` refers to an undefined `TopKFullJoin` class. All the
  TMLR evaluation configs disable it (`top_k_full_join.active = false`); use
  `full_join` instead.
- The tag's plotting scripts were written against the TMLR run outputs, which use
  different file names than the `results/` folder of this repository. Of the
  scripts that read `results/overall/*.parquet`, `plot_time_breakdown.py` runs;
  `plot_retrieval_time.py` expects `wordnet-10k_first.parquet` (this repository
  has `wordnet_10k-first.parquet`) and reads a `query_logging.txt` that mixes int
  and float values, and `build_master_list.py` needs a `results/logs/` folder
  (not versioned). These are data-layout problems, not environment problems.

## Reproducing the paper
The `legacy` environment reproduces the VLDB version of the paper (git tag
`vldb_revision`) and only works with the code from that tag. HEAD needs the newer
pins: it imports `skrub` and `pytabkit`, which `legacy` does not contain, and it
uses scikit-learn functions that do not exist in the pinned version 1.2.2.
Running HEAD with `pixi run -e legacy` therefore fails.

The `tmlr` environment reproduces the neural-network runs of the TMLR paper (git
tag `tmlr-submission`). It is built from `legacy/requirements-torch.txt`, the
freeze recorded for those runs (pandas 2.2.2, numpy 1.26.4, scikit-learn 1.5.1,
pyarrow 17, pytabkit 0.0.1, torch 2.4.1, polars 0.20.5). The freeze was made on
Python 3.10: it contains `exceptiongroup` and `tomli` (only needed before Python
3.11), `async-timeout` and the `3.10` pins of `environment.yaml`, and packages
such as IPython 8.27 that already require Python >= 3.10. Like `legacy`, `tmlr`
only works with the code from that tag; it cannot run HEAD (HEAD uses the polars 2
API). It is only available for `osx-arm64` and `linux-64`.

To get a copy of a tag without touching your working tree, use a git worktree and
copy the pixi files into it:
```
git worktree add ../rmp-vldb vldb_revision
cp pixi.toml pixi.lock ../rmp-vldb/
cd ../rmp-vldb
pixi install -e legacy
pixi run -e legacy run -- --input_path config/evaluation/general/config-binary.toml
```
The copied `pixi.toml` and `pixi.lock` stay untracked. Since `data/` and
`results/` are not versioned, the worktree only contains the base tables: the
data lake, the metadata and the query results have to be prepared again (or
copied in). At the tags, the preparation scripts still live in the repository
root, so run them directly, e.g.
`pixi run -e legacy python metadata_creation.py PATH_DATA_FOLDER`.

Calling the scripts in the worktree with the manifest from the main checkout also
works, as long as you name the script yourself:
```
pixi run --manifest-path ../retrieve-merge-predict/pixi.toml -e legacy python main.py --input_path config/evaluation/general/config-binary.toml
```
Do not use the named tasks this way: a raw `python` command runs in your current
(tag) directory and picks the tag's files, but a named task runs in the directory
that holds the manifest, so `pixi run --manifest-path ... -e legacy run` would
execute HEAD's `main.py` with HEAD's `src/`.

The same recipe reproduces the TMLR neural-network runs, with the `tmlr`
environment and the `tmlr-submission` tag:
```
git worktree add ../rmp-tmlr tmlr-submission
cp pixi.toml pixi.lock ../rmp-tmlr/
cd ../rmp-tmlr
pixi install -e tmlr
pixi run -e tmlr python metadata_creation.py PATH_DATA_FOLDER
pixi run -e tmlr python prepare_retrieval_methods.py config/retrieval/prepare/prepare-exact_matching-open_data.toml
pixi run -e tmlr python query_indices.py config/retrieval/query/query-exact_matching-open_data.toml
pixi run -e tmlr python main.py --input_path config/evaluation/general/config-open_data-regression.toml
```
or, without copying the pixi files, from the extracted tag:
```
pixi run --manifest-path ../retrieve-merge-predict/pixi.toml -e tmlr python main.py --input_path config/evaluation/general/config-open_data-regression.toml
```

# Downloading YADL
It is possible to download YADL from [the zenodo repository](https://zenodo.org/records/12607873) 

# Preparing the environment
Once the required python environment has been prepared it is necessary to prepare
 the files required
for the execution of the pipeline.

For efficiency reasons and to avoid running unnecessary operations when testing 
different components, the pipeline has
been split in different modules that have to be run in sequence.

## Preparing the metadata
Given a data lake version to evaluate, the first step is preparing a metadata file 
for each table in the data lake. This
metadata is used in all steps of the pipeline.

The script `scripts/preparation/metadata_creation.py` is used to generate the
files for a given data lake case.

**NOTE:** This scripts assumes that all tables are saved in `.parquet` format, and 
will raise an error if it finds no `.parquet`
files in the given path. Please convert your files to parquet before running this 
script.

Use the command:
```
pixi run -e latest create-metadata -- PATH_DATA_FOLDER
```
where `PATH_DATA_FOLDER` is the root path of the data lake. This is equivalent to
`PYTHONPATH=. python scripts/preparation/metadata_creation.py PATH_DATA_FOLDER`. The stem of 
`PATH_DATA_FOLDER` 
will be used as identifier for
the data lake throughout the program (e.g., for `data/binary_update`, the data lake 
will be stored under the name `binary_update`).

The script will recursively scan all folders found in `PATH_DATA_FOLDER` and 
generate a json file for each parquet file
encountered. By providing the `--flat` parameter, it is possible to scan only the
 files in the root directory rather than
working on all folders and files.

Metadata will be saved in `data/metadata/DATA_LAKE_NAME`, with an auxiliary file
 stored in `data/metadata/_mdi/md_index_DATA_LAKE_NAME.pickle`.

## Preparing the Retrieval methods
This step is an offline operation during which the retrieval methods are prepared 
by building the data structures they rely on to function. This operation can require
 a long time and a large amount of disk space (depending on the method); it is not 
 required for
the querying step and thus it can be executed only once for each data lake (and 
retrieval method).

Different retrieval methods require different data structures and different starting
 configurations, which should be stored in `config/retrieval/prepare`. In all
  configurations,
`n_jobs` is the number of parallel jobs that will be executed; if it set to -1, 
all available
CPU cores will be used.

```sh
pixi run -e latest prepare-retrieval -- [--repeats REPEATS] config_file
```
`config_file` is the path to the configuration file. `repeats` is a parameter 
that can be
added to re-run the current configuration `repeats` times (this should be used only 
for measuring the time required
for running the indexing operation). The plain form is
`PYTHONPATH=. python scripts/preparation/prepare_retrieval_methods.py [--repeats REPEATS] config_file`.

### Config files
Here is a sample configuration for MinHash.
```toml
[["minhash"]]
metadata_dir="data/metadata/wordnet_full"
num_perm=128
n_jobs=-1
```

`ExactMatchingIndex` works only for single query columns. As such,
each case `queryt_table-query_column` must be defined independently:

```toml
[["exact_matching"]]
metadata_dir="data/metadata/wordnet_full"
base_table_path="data/source_tables/yadl/company_employees-yadl.parquet"
query_column="col_to_embed"
n_jobs=-1

[["exact_matching"]]
metadata_dir="data/metadata/open_data_us"
base_table_path="data/source_tables/housing_prices-open_data.parquet"
query_column="County"
n_jobs=-1
```

The configuration parser will prepare the data structures (specifically, the counts)
 for each case provided in the configuration file.

Configuration files whose name start with `prepare` in `config/retrieval/prepare`
 are example configuration files for the index preparation step.

To prepare the retrieval methods for data lake `binary_update`:
```sh
pixi run -e latest prepare-retrieval -- config/retrieval/prepare/prepare-exact_matching-binary_update.toml
pixi run -e latest prepare-retrieval -- config/retrieval/prepare/prepare-minhash-binary_update.toml
```
This will create the index structures for the different retrieval methods in 
`data/metadata/_indices/binary_update`.

Data lake preparation should be repeated for any new data lake, and each data lake
 will have its own directory in `data/metadata/_indices/`.

## Querying the retrieval methods
The querying operation is decoupled from the indexing step for practical reasons
 (querying is much faster than indexing).
Moreover, methods such as MinHash attempt to optimize the query operation by building
 the data structures offline in the indexing
step.

For these reason, querying is done using the `query_indices.py` script and is based
 on the configurations in `config/retrieval/query`.

In principle, queries could be done at runtime during the pipeline execution. For
 efficiency and simplicity, they are executed
offline and stored in `results/query_results`. The pipeline then loads the appropriate
query at runtime.

To build the queries for `binary_update`:
```sh
pixi run -e latest query -- config/retrieval/query/query-minhash-binary_update.toml
pixi run -e latest query -- config/retrieval/query/query-minhash_hybrid-binary_update.toml
pixi run -e latest query -- config/retrieval/query/query-exact_matching-binary_update.toml
```
This is equivalent to `python query_indices.py config_file`.

### Hybrid MinHash
To use the Hybrid MinHash variant, the `query` configuration file should include the 
parameter `hybrid=true`: the re-ranking
operation is done at query time.

# Executing the pipeline
The configurations used to run the experiments in the paper are available in 
directory `config/evaluation`.

The experiment configurations that tested default parameters are stored in 
`config/evaluation/general`; experiment configurations
testing aggregation are in `config/evaluation/aggregation`. The tag
`vldb_revision` also has a `config/evaluation/other` directory with additional
experiments that test specific parameters and scenarios.

To run experiments with `binary_update`:
```sh
pixi run -e latest run -- --input_path config/evaluation/general/config-binary.toml
```
This is equivalent to
`python main.py --input_path config/evaluation/general/config-binary.toml`.

**NOTE:** `chosen_model = ["linear"]` in that file is not one of the
`SUPPORTED_MODELS` listed in `src/utils/constants.py`, so change it to a
supported value (e.g. `catboost`) before running it.

# Evaluation of the results and plotting
Due to the large scale of the experimental campaign, a number of scripts in the 
repository are used to check the correctness of the results, and to prepare the 
final result datasets. They read the files in `results/` and are meant to be run
interactively (they are made of `# %%` cells) rather than from the command line:
`recheck.py` checks the experiments against `results/master_list.csv`, and
`results_pivot.py` pivots `results/results_*.parquet` into
`results/results_pivot_<variable>.csv`. The plotting scripts are in
`scripts/plotting`.
