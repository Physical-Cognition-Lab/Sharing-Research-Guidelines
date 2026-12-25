# Writing analysis scripts

[← Back to the main guidelines](../README.md)

Sharing your scripts is only useful if other people can follow and run them. The good news is that a few simple habits make a big difference.

## Name your scripts clearly

Give scripts names that explain what they do, and number them if they need to be run in order.

**Good:**

```text
01_load_data.R
02_clean_data.R
03_fit_models.R
04_generate_figures.R
```

**Less helpful:**

```text
analysis.R
analysis_new.R
analysis_final.R
analysis_final_FINAL2.R
```

If your analysis is divided into stages, explain the order in your README:

> Run `01_load_data.R`, then `02_clean_data.R`. Once these are done, run `03_fit_models.R` followed by `04_generate_figures.R`.

## Add comments

A few short comments at the start of a script — and before important steps — help others understand what is happening and why.

```r
# Preprocess EEG data for the reaching task
# Input:  Data/raw/sub-001_eeg.set
# Output: Results/sub-001_epochs.RData

# Remove participants who did not complete enough trials
# See Study/README.md for the exclusion criteria
```

Comments are especially helpful for documenting:

- Important preprocessing decisions.
- Exclusion criteria.
- Statistical modelling choices.
- Any manual steps that were needed.

## Avoid personal file paths

File paths that only work on your computer cause problems for everyone else.

❌ Avoid:

```r
data <- read.csv("C:/Users/Tommaso/Desktop/Project/Data/data.csv")
```

✅ Prefer:

```r
data <- read.csv("Data/data.csv")
```

And say in your README which folder scripts should be run from — ideally the main folder of the repository.

## Document packages and software

Mention which software was used and any packages people will need to install.

```r
# R version 4.4.1
# Packages: tidyverse, lme4, emmeans

library(tidyverse)
library(lme4)
```

If you use environments such as Pixi, uv, Conda or renv, you can share them too — but that's optional.

📖 [Sharing your environment](Sharing-environments.md)

## Random seeds

If your code involves simulations, random sampling or anything that involves randomness, set a seed so the results can be reproduced:

```python
import numpy as np
np.random.seed(42)
```

## Notebooks

If you use Jupyter or R Markdown / Quarto notebooks:

- Clear the output before sharing if the outputs contain large or sensitive content.
- Make sure the notebook runs from top to bottom.
- Explain in the README what each notebook is for.

## Keep scripts separate from raw data

Try not to edit original data files by hand or overwrite them inside scripts. Save any processed output in a separate place, such as `Results/` or `Data/derivatives/`, so the original data remain unchanged.

[← Back to the main guidelines](../README.md)
