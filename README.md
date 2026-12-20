# fNIRS Dataset for Stroop Decoding

In short: fNIRS during a colour-word Stroop task for cognitive state decoding in young adults (Zeng 2026).

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

Original data release: Zeng (2026). fNIRS Dataset for Stroop Decoding. figshare. https://doi.org/10.6084/m9.figshare.31839673.v2 (version 2 of 2026-05-29, the version converted here; version 1 held a .rar archive).
## Dataset type: derivative
- dataset_description.json says DatasetType "derivative" because the release holds oxygenated haemoglobin (HbO) and deoxygenated haemoglobin (HbR) concentration changes, not measured light intensities. The values are those of the release, unchanged.
- Processing not described by the source: neither the repository record nor the files of the release say how these values were produced from the measured intensities. Source format as read by the converter: Shimadzu LABNIRS/FOIRE text exports.
## Original description (repository metadata, shortened)

Cognitive state decoding is key to brain-computer interface technology, serves as a promising tool for psychiatric diagnosis and rehabilitation, and offers a novel perspective for neuroscientific study. Datasets for decoding cognitive states using optical neuroimaging modalities remain scarce. To [...]


## Citation and contact

Lingwei, Zeng. "fNIRS Dataset for Stroop Decoding". https://figshare.com/articles/dataset/fNIRS_Dataset_for_Stroop_Decoding/31839673. This deposit is a converted from upstream recordings BIDS conversion of that release.

## Source

- Repository: figshare (figshare:31839673)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.31839673.v2 (version 2)
- URL: https://figshare.com/articles/dataset/fNIRS_Dataset_for_Stroop_Decoding/31839673
- Creators (repository metadata): Lingwei, Zeng
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-4.0. (matching the open CC-BY-4.0 licence stated by the upstream Figshare v2 record 10.6084/m9.figshare.31839673.v2).
- Ethics approvals recorded in dataset_description.json: Medical Ethics Committee of the First Affiliated Hospital of the Fourth Military Medical University (Approval No. KY20243578-1).


## At a glance

- 55 participant(s); 165 SNIRF recording(s); task(s): stroop; device (sidecar): Shimadzu; sampling 25.641 Hz (conversion is converted from upstream recordings; details in Conversion below).

## Contents of this copy

- Recordings converted: 165 of 165 selected (table files in the release); subjects: 55; total duration: 47.905 h.
- fNIRS recording files found by the census, by format: {'table': 165}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 171, 'csv': 165, 'm': 21, '': 1, 'sd': 1}. They stay available from the source repository.
- Preprocessed exports (NirsData/test*/prep), MATLAB copies, behavioural data (ExpBehavData) and analysis code (Code/) are not converted; they remain available from the source.
- Tasks (BIDS task labels): stroop.
- Signal type (census): Hb concentration (table names/headers).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 5775, 'NIRSCWHBR': 5775}. channels.tsv units are n/a unless the SNIRF file states a dataUnit or the Data provenance section below gives the unit.

## Participants

- participants.tsv lists the 55 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Census value, sex split: 3 F (source: metadata/paper text).

## Conversion

- Shimadzu LABNIRS/FOIRE text exports were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR; BIDS types NIRSCWHBO/NIRSCWHBR; the HbT columns were left out, see the notes); values are unchanged. Source/detector indices are the probe pairs listed in the export header. The export files hold no positions; the optode positions now in the files are the 2D probe-plane layout from the release's Homer probe file, in millimetres (see Optode positions). Event codes from the marker (or Task) column became stim groups.
- Shimadzu text exports; only files whose header ends in a Time(sec)/oxyHb table are signals.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. Source numeric participant IDs (e.g. 304 -> sub-304) are preserved directly as anonymized BIDS subject labels; no separate crosswalk table is shipped.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal; for channels left out by the dataset config, see the notes, the comparison is with the source without them), and by counting events independently in the source.
- The release archive StroopDecData.zip (5,076,812,783 bytes; figshare version 2) is not included under sourcedata/: the privacy screen left it out (reason classes email and forbidden_token, listed in sourcedata/figshare_31839673/EXCLUDED.tsv). No original file is included; sourcedata/figshare_31839673/ holds only MANIFEST.tsv and EXCLUDED.tsv, and the archive remains available from the source record.

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Hemoglobin unit | mM*cm | Shimadzu brochure C297-E089C, Near-Infrared Optical Brain-Function Imaging Systems (2023), p.4 and p.13: https://www.shimadzu.com/an/sites/shimadzu.com.an/fi... | "Since the exact path traversed by the light through the body (optical path length) cannot be determined, it is not possible to calculate the Hb concentration as an absolute value. Therefore, the change in Hb (change in Hb concentration multiplied by the path length) is determined instead." Fig. axis: "Hb concentration fluctuations (mM cm)" | software-convention |

- Flag: Hemoglobin unit not stated by the release or its paper; the value comes from the device specification, a software convention or a test on the data (see Confidence), not from the dataset.

## Optode positions

- The recording files now carry optode positions (SNIRF probe/sourcePos2D and detectorPos2D, millimetres) and optodes.tsv lists the same coordinates (z is n/a).
- Source: SD.SrcPos and SD.DetPos of the Homer probe file of the release (figshare 31839673, archive StroopDecData.zip, file ExpBehavData/SD2329-2.SD (a Homer probe file; its MeasList holds exactly the 35 source-detector pairs of the recordings)). The single probe file gives the layout (12 sources, 12 detectors).
- These are 2D probe-plane layout coordinates (every z is 0); they describe the arrangement of the optodes on the probe holder, not positions on the head. No head coordinate frame is stated; coordsystem.json says Other.
- Unit: SD.SpatialUnit in the file says 'mm'.
- Source-detector distances computed from these positions: 30.0-30.0 mm (median 30.0 mm) over the 35 measured source-detector pairs.

## Events

- 6156 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- The Mark column of these Shimadzu exports is empty; events are converted from the Task column: one event per block of a non-zero Task code (onset = first sample of the block, duration = block length), trial_type = the code (11, 12, 13, 101, 102). The meaning of each code is not stated in the converted files.

## Known gaps

- Associated data paper: doi:10.1038/s41597-026-07800-4 (listed in ReferencesAndLinks).

## Source data, code and quality checks (version 1.0.3)

- sourcedata/figshare_31839673/: no original release file (see Conversion); MANIFEST.tsv and EXCLUDED.tsv describe the left-out archive. sourcedata/README gives the origin, retrieval date and licence.
- code/: the conversion code and inputs used for this copy, run.sh to reproduce it from sourcedata/, review and gate reports.
- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check FLAG (hbo: declared unit implies median SD 267 uM (outside 0.005-50.0 uM); magnitudes fit uM (scaling factor ~1e+4); declared unit implies median SD 186 uM (outside 0.005-50.0 uM); magnitudes fit uM (scaling factor ~1e+4); hbr: declared unit implies median SD 210 uM (outside 0.005-50.0 uM); magnitudes fit); channel layout CONSISTENT, 10 outlier recordings.

## Paper and verification

- Repository record: Lingwei, Zeng (first author) (2026). fNIRS Dataset for Stroop Decoding. https://doi.org/10.6084/m9.figshare.31839673
- Association with this dataset: no-paper (data statement: figshare record 'fNIRS Dataset for Stroop Decoding' (this release) / deposit ReferencesAndLinks doi:10.6084/m9.figshare.31839673; N: 55 young adults, three sessions each / deposit 55 sub-* folders, 165 recordings; task: colour-word Stroop / deposit TaskName stroop; authors: Lingwei, Zeng / deposit Authors: Lingwei, Zeng).
- Checked against this deposit at commit e1b979dfe0a7 (match in code/paper_match/match.json; every fact with deposit value, paper value, verdict, quote and source/page in code/paper_match/MATCH.md).
- Copy in this deposit: sourcedata/paper/10.6084_m9.figshare.31839673.txt (CC-BY; see sourcedata/paper/LICENSE.txt).
- Agrees (1): participants.n (55).
- Filled in from the repository record (0): no BIDS metadata field.
- Stated by the repository record, not in the BIDS metadata of this deposit (documented in MATCH.md, not written into data or participant files) (2): participants.population (adults); placement.regions (frontal cortex).
- Disagrees (0): nothing.
## SNIRF container notes
- HbO and HbR are in `/nirs/data1`, ordered by source-detector pair. No value was changed.
- All 165 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.


## Directory layout

- `sub-304/` .. (`55` subjects): Each subject directory contains `nirs/` with 3 runs of `*_task-stroop_nirs.snirf` (`165` SNIRF recordings total, `47.905` h), `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv` (2D probe-plane coordinates in mm), and `*_coordsystem.json`.
- `participants.tsv`, `participants.json`: Participant IDs (`55` subjects).
- `derivatives/neuralreport/`: 4-file NeuralReport QC summary.
- `sourcedata/`: Source release manifest, exclusion inventory (`StroopDecData.zip` excluded during conversion due to embedded email/dates), licence notes, and paper text copy.
- `code/`: Conversion scripts, processing pipeline, and QC outputs.
- `dataset_description.json`, `CHANGES`, `README.md`: Root BIDS metadata.
