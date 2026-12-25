# How to write a README

[← Back to the main guidelines](../README.md)

A `README.md` is the first thing someone sees when they open your repository on GitHub.

Think of it as a short introduction: **what** is this project, **where** is everything, and **how** can I use it?

It doesn't need to be long or perfect. Even a few clear sentences can make a huge difference.

## A simple template

You can copy this and fill in the blanks:

```markdown
# Project title

A short description of the project: what question did the study ask, and what was investigated?

## Authors

- Your name
- Other contributors

## What is in this repository?

- `Analysis/` — Scripts for preprocessing and analysing the data.
- `Data/` — Description of the data, or how to request access.
- `Study/` — Experimental script, stimuli and documentation.
- `Results/` — Figures and tables.
- `Manuscript/` — Manuscript files.

## How to run the analysis

1. Install the required software (e.g. R 4.4 and RStudio).
2. Run `Analysis/01_preprocessing.R`.
3. Run `Analysis/02_statistics.R`.
4. Run `Analysis/03_figures.R`.

## Data availability

Data are available on request / are stored here / are not shared publicly. (Choose one and explain briefly.)

## Publication

Link to the paper or preprint, if available.

## Contact

Your name — your email address
```

## A few tips

- **Write for someone who has never seen your project.** Assume they don't know your study, your folder names or your shorthand.
- **Keep it short at first.** You can always add more detail later.
- **Use headings and bullet points.** They make a README easy to scan.
- **Link to the paper** if there is one.
- **Mention the software you used** (e.g. R, Python, MATLAB, PsychoPy).

## README files inside folders

You can also add a README inside a folder when it needs more explanation.

This is especially helpful when:

- A folder contains several scripts.
- Scripts need to be run in a particular order.
- A folder contains different types of data or analyses.

For example:

```text
README.md
    General description of the project.

Analysis/README.md
    Overview of the analysis pipeline and the order of the scripts.

Analysis/EEG/README.md
    Instructions for preprocessing the EEG data.

Analysis/EyeTracking/README.md
    Instructions for processing the eye-tracking data.
```

### Example: `Analysis/README.md`

> The analysis is divided into three stages:
>
> 1. **EEG preprocessing** — Follow the instructions in `EEG/` to preprocess the recordings and extract the relevant features.
> 2. **Eye-tracking preprocessing** — Follow the instructions in `EyeTracking/` to extract fixations.
> 3. **Statistical analysis** — Once both preprocessing pipelines are complete, run the scripts in `Statistics/` in numerical order.
>
> The final figures and tables will be saved in `Results/`.

There's no need to add a README to every folder. Add one whenever someone might reasonably need a bit more guidance.

[← Back to the main guidelines](../README.md)
