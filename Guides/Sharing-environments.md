# Sharing your environment

[← Back to the main guidelines](../README.md)

Have you ever tried to run someone else's script and discovered that you were missing a package? Or that something that worked perfectly a year ago suddenly doesn't work anymore?

This is where environments can help.

## What is an environment?

When you work on a project, you use a particular combination of software and packages.

For example, you might be using Python 3.12 with MNE, NumPy and pandas, or R 4.4 with lme4 and ggplot2.

An **environment** is simply a way of keeping track of those packages and their versions. Sharing the file that describes your environment makes it easier for someone else to recreate the same setup on their computer.

> [!TIP]
> If you haven't used environments before, that's absolutely fine! You can start by listing the software and packages you used in your README.

## Which environment manager should I use?

If you are already using an environment manager, we encourage you to share its files with your project. **There is no need to change the tools you are comfortable with.**

If you haven't used environments before and would like to get started, here are some options.

### ⭐ Our suggestion: Pixi

[Pixi](https://pixi.sh/) is a great option for managing and sharing computational environments.

One reason we particularly like Pixi is that it can manage multiple programming languages in the same project. This is especially useful in our lab, where we often combine different tools for preprocessing and statistical analysis.

For example, you could use Python to preprocess your EEG data and R to run your statistical analyses, all within the same environment.

Pixi works particularly well with Python and also supports R, although R package management currently has some limitations. For example, it works best when R packages are available through Conda; packages that only exist on CRAN may need to be installed separately.

### Other great options

- **[uv](https://docs.astral.sh/uv/)** — A fast and convenient option if you work primarily with Python.
- **[renv](https://rstudio.github.io/renv/)** — A great option if you work primarily with R and RStudio.
- **[Conda](https://docs.conda.io/)** — A widely used environment manager supporting multiple programming languages.

> [!TIP]
> The best environment manager is the one you feel comfortable using. If you already have a workflow that works for you, keep using it!

## What should I share?

You don't need to upload the actual installed environment (such as `.venv/` or `.pixi/`). Just share the small file(s) that describe it.

| If you use… | Consider sharing… |
|---|---|
| [Pixi](https://pixi.sh/) | `pixi.toml` and `pixi.lock` |
| [uv](https://docs.astral.sh/uv/) | `pyproject.toml` and `uv.lock` |
| [renv](https://rstudio.github.io/renv/) | `renv.lock`, `renv/` and `.Rprofile` |
| [Conda](https://docs.conda.io/) | `environment.yml` |
| pip | `requirements.txt` |

You only need to share the files associated with the tool you use.

## Where should I put these files?

### If the whole project uses the same environment

Place the environment files in the main folder of your repository:

```text
My-Project/
├── README.md
├── pixi.toml
├── pixi.lock
└── Analysis/
    ├── EEG/
    └── EyeTracking/
```

### If different analyses use different environments

Place each environment inside the relevant folder.

For example, you might use Python to preprocess EEG data and R to run your statistics:

```text
My-Project/
├── README.md
└── Analysis/
    ├── EEG/
    │   ├── README.md
    │   ├── environment.yml
    │   └── 01_preprocess.py
    └── Statistics/
        ├── README.md
        ├── renv.lock
        ├── renv/
        └── 01_fit_models.R
```

In either case, a short note in the README explaining which file belongs to which part of the analysis is really helpful.

## How to restore an environment

So that others know what to do with your files, it helps to add the command to your README.

**Pixi**

```bash
pixi install
pixi run python Analysis/EEG/01_preprocess.py
```

**uv**

```bash
uv sync
uv run python Analysis/01_preprocess.py
```

**renv** (in R)

```r
renv::restore()
```

**Conda**

```bash
conda env create -f environment.yml
conda activate my-project
```

## If you don't use an environment

No problem! In your README, simply mention:

- Which software and version you used (e.g. R 4.4.1, Python 3.12, MATLAB R2024a).
- Which main packages you used (e.g. lme4, tidyverse, MNE, FieldTrip).

That alone is already very helpful.

[← Back to the main guidelines](../README.md)
