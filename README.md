# fNIRS Dataset for Stroop Decoding

The original source files (sourcedata/) are not part of this NEMAR copy: they were removed on 2026-12-25. Statements below about sourcedata/ describe earlier versions.

BIDS-NIRS derivative copy of the public Figshare release by Lingwei Zeng ("fNIRS Dataset for Stroop Decoding",
`doi:10.6084/m9.figshare.31839673.v2`, CC-BY-4.0; companion paper `doi:10.1038/s41597-026-07800-4`). Version 2
(2026-05-29) is the release converted here.

## Overview

- **Subjects**: 55 (`sub-304` through `sub-425`, matching the numeric participant IDs in the release).
- **Sessions**: 0 BIDS session directories (`3` runs per participant, 165 SNIRF recordings total).
- **Duration and sampling rate**: `47.905` hours total across `165` continuous `task-stroop` SNIRF recordings, sampled at `25.641 Hz` (`25.64 Hz`).
- **Channels per recording**: Every recording contains **`70`** channels (**`35`** `NIRSCWHBO` + **`35`** `NIRSCWHBR` channels, `11,550` channels across all `165` runs).
- **Units**: `_channels.tsv` declares `mM.cm` (matching Shimadzu LABNIRS/FOIRE output documentation for Hb concentration change times optical path length). Note that `code/qc/units.json` flagged an automated magnitude check because the original source exports did not include an explicit unit header.

## Dataset type: derivative

`dataset_description.json` sets `DatasetType` to `derivative` because the source release distributes processed oxygenated haemoglobin (`HbO`) and deoxygenated haemoglobin (`HbR`) concentration changes rather than raw optical intensities. Converted signal values are copied unchanged from the Shimadzu text exports (`165` of `165` table files; `HbT` summary columns were omitted).

## Included and excluded files

- **Included BIDS recordings**: All `165` converted SNIRF recordings (with matching `_nirs.json`, `_channels.tsv`, `_events.tsv`, `_optodes.tsv`, and `_coordsystem.json` files) are included in `sub-304/`..`sub-425/`.
- **Excluded original archive**: The original Figshare v2 archive (`StroopDecData.zip`, `5,076,812,783` bytes, containing raw text exports, `.mat`, `.csv`, `.m`, `.sd`, behavioural data, and analysis scripts) is **not** included in `sourcedata/`. It was omitted during conversion because the archive contained embedded email addresses and acquisition dates; it remains available at the upstream Figshare record.
- **`sourcedata/` contents**: `sourcedata/figshare_31839673/` contains only `MANIFEST.tsv` and `EXCLUDED.tsv`, `sourcedata/README` and `sourcedata/LICENCE-source.txt` document provenance and licence terms, and `sourcedata/paper/` contains the extracted Figshare metadata text (`10.6084_m9.figshare.31839673.txt`) and `LICENSE.txt`.

## Optode positions

- Each `*_optodes.tsv` table and SNIRF file (`/nirs/probe/sourcePos2D`, `detectorPos2D`) stores **2D probe-plane layout coordinates in millimetres (`mm`)**, derived from `SD.SrcPos` and `SD.DetPos` in `ExpBehavData/SD2329-2.SD` of the Figshare release (`12` sources, `12` detectors, `35` source-detector pairs at `30.0 mm` separation; `z` is `n/a`).
- These are 2D probe-holder coordinates, **not** 3D head-surface positions; `*_coordsystem.json` therefore specifies `NIRSCoordinateSystem: "Other"` and `NIRSCoordinateUnits: "mm"`.

## Events

Across all `165` runs, `*_events.tsv` contains `6,156` block-level events extracted from the Shimadzu `Task` column (see `task-stroop_events.json` for `Levels`: `4` = meaning not stated in the source, `11` = neutral stimulus, `12` = congruent stimulus, `13` = incongruent stimulus, `101` = onset marker, `102` = end marker).

## Ethics and license

- **Ethics approval**: Medical Ethics Committee of the First Affiliated Hospital of the Fourth Military Medical University (Approval No. `KY20243578-1`).
- **License**: `CC-BY-4.0` (`LICENSE` contains the official Creative Commons Attribution 4.0 International legal text). Cite Lingwei Zeng, *"fNIRS Dataset for Stroop Decoding"*, `doi:10.6084/m9.figshare.31839673.v2` (and companion paper `doi:10.1038/s41597-026-07800-4`).

## Directory layout

```text
.
├── .bidsignore
├── .gitattributes
├── .github/workflows/{bids-validation.yml,pr-merge.yml,version-check.yml}
├── .nemar/metadata.json
├── CHANGES
├── LICENSE
├── README.md
├── code/{README,conversion/,facts.json,paper_match/,pipeline/,processing/,qc/,review/,summary.json,track2/}
├── dataset_description.json
├── derivatives/neuralreport/{README.md,dataset_description.json,report.html,summary.json}
├── participants.json
├── participants.tsv
├── sourcedata/{LICENCE-source.txt,README,figshare_31839673/{EXCLUDED.tsv,MANIFEST.tsv},paper/}
├── task-stroop_events.json
└── sub-304/ .. sub-425/ (55 subjects)
    └── nirs/
        ├── sub-XXX_coordsystem.json
        ├── sub-XXX_optodes.tsv
        └── (3 runs each: *_task-stroop_run-{1,2,3}_{nirs.snirf,nirs.json,channels.tsv,events.tsv})
```
