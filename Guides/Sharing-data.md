# Sharing and organising data

[← Back to the main guidelines](../README.md)

> [!CAUTION]
> ### ⚠️ Participant data require explicit approval
>
> **Do not upload any participant data to GitHub without explicit permission from Ori (PI).**
>
> Removing names or replacing them with participant numbers does not necessarily make a dataset anonymous. Before sharing any data, make sure that:
>
> - You have received explicit permission from Ori.
> - The data have been appropriately anonymised.
> - Sharing is permitted by the study's consent and ethical approval.
>
> This applies to raw data, processed data, metadata and analysis outputs, in both public and private repositories.
>
> **If you are unsure, do not upload the data. Ask first.**

Pay particular attention to:

- Video and audio recordings.
- Photographs and identifiable images.
- Dates of birth and recording dates.
- Demographic information.
- Participant identifiers and any files linking codes to identities.
- Metadata embedded in recording files.
- Free-text responses.
- Identifiable information in derived datasets, notebooks or figures.

> [!WARNING]
> Deleting a file from GitHub does not necessarily remove it from the repository's history. If something sensitive has been uploaded by mistake, contact Tommaso straight away.

## What if I can't share my data?

You can still share your analysis scripts! Many projects cannot share data publicly, and that's completely fine.

In that case, include a `Data/README.md` explaining:

- What data are required.
- How the data should be organised.
- What each file contains.
- Which variables are expected.
- How eligible researchers can request access, if applicable.

Where possible, you could also include a small example or simulated dataset so others can test that the scripts run.

## How should I organise my data?

If you have permission to share data, keep things consistent and easy to understand:

- Use consistent participant identifiers (e.g. `sub-001`, `sub-002`).
- Separate different recording types into their own folders.
- Keep raw data separate from processed data.
- Keep original recordings unchanged.
- Explain variable names, units and missing values.
- Keep any identification keys separately in an approved secure location — never in the repository.

## BIDS

For projects involving EEG, MRI or other neuroimaging and behavioural recordings, you may have heard of the **Brain Imaging Data Structure (BIDS)**. BIDS is a standard way of naming and organising data files.

You can think of it as a shared folder layout: each participant has a folder, and inside are subfolders for the different kinds of recordings, named in a consistent way.

For example:

```text
Data/
├── README.md
├── dataset_description.json
├── participants.tsv
│
├── sub-001/
│   ├── eeg/
│   │   ├── sub-001_task-reaching_eeg.edf
│   │   ├── sub-001_task-reaching_eeg.json
│   │   ├── sub-001_task-reaching_channels.tsv
│   │   └── sub-001_task-reaching_events.tsv
│   └── beh/
│       └── sub-001_task-reaching_beh.tsv
│
├── sub-002/
│   ├── eeg/
│   └── beh/
│
└── derivatives/
    └── preprocessing/
```

If your study has multiple sessions, you add one more level:

```text
sub-001/
├── ses-01/
│   ├── eeg/
│   └── beh/
└── ses-02/
    ├── eeg/
    └── beh/
```

This is a simplified example. Using a BIDS-like structure is not compulsory — and if you do want your dataset to be formally BIDS-compliant, check the [BIDS specification](https://bids-specification.readthedocs.io/) and the [BIDS Validator](https://bids-standard.github.io/bids-validator/).

Even if BIDS isn't right for your data, the same ideas are useful: **one folder per participant, one folder per technique**. That way anyone opening the folder can quickly see what belongs to whom.

## Large datasets

GitHub is not designed for storing large datasets, and files over 100 MB are rejected.

When data sharing has been approved, share the data through a suitable data repository, such as:

- [OSF](https://osf.io/)
- [Zenodo](https://zenodo.org/)
- An approved institutional repository

Then put the link or DOI in your README, and explain where any downloaded files should be placed.

## Keeping data out of Git

A `.gitignore` file tells Git which files to ignore, so they don't get uploaded by accident. For example:

```gitignore
# Ignore data by default, but keep the README
Data/*
!Data/README.md

# Large or generated files
Results/

# Local settings and secrets
.env
```

> [!IMPORTANT]
> `.gitignore` only works for files that haven't been uploaded yet. Always check which files you are committing.

[← Back to the main guidelines](../README.md)
