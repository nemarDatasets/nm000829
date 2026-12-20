# Review packet: figshare_31839673

- cid: figshare:31839673 | family: table | census format: generic:mat; generic:txt | device: unknown | licence: CC-BY-4.0 | census hours 47.9 | census participants 55
- BIDS tree: <WORK_DIR>
- converter snapshot: <WORK_DIR> (commit ca02b73ce3)
- dataset config: <WORK_DIR>

## Gate report
```json
{
 "id": "figshare_31839673",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 3797,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 3300,
   "warning:JSON_KEY_RECOMMENDED": 496,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 165,
  "ok": 165,
  "data_exact": 165,
  "n_times_ok": 165,
  "time_equal": 165,
  "mne_ok": 165
 },
 "events": {
  "expected": 6156,
  "tsv": 6156,
  "src_stim_rows": 6156,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0,
  "onsets_beyond_recording": 0,
  "onset_unparsable": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 776,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 1
 },
 "files": 776,
 "bytes": 2550227664,
 "subjects": 55,
 "hours": 47.905,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 165, 'duplicates_by_fingerprint': 0}; selected 165; ok 165; fail 0; subjects 55 (census measured 55); hours 47.905; subject rules {'auto:census': 165}
- errors: 0
- first and last recordings (of 165):
  - {"bids": "sub-304/nirs/sub-304_task-stroop_run-1_nirs.snirf", "n_times_src": 30496, "n_times_out": 30496, "n_ch_src": 70, "data_exact": true, "time_equal": true, "events_src": 40, "events_tsv": 40, "events_from": "reader_stim", "fs": 25.641, "duration_s": 1189.34, "pos_dim": 0, "mne_ok": true, "notes": ["source/detector pairs from the export header pair list (35 pairs)", "events from the Shimadzu Task column (one event per block of a non-zero task code; duration = block length); the Mark column holds no codes", "Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "probe wavelengths [780.0, 805.0, 830.0] nm 
  - {"bids": "sub-305/nirs/sub-305_task-stroop_run-1_nirs.snirf", "n_times_src": 28966, "n_times_out": 28966, "n_ch_src": 70, "data_exact": true, "time_equal": true, "events_src": 42, "events_tsv": 42, "events_from": "reader_stim", "fs": 25.641, "duration_s": 1129.67, "pos_dim": 0, "mne_ok": true, "notes": ["source/detector pairs from the export header pair list (35 pairs)", "events from the Shimadzu Task column (one event per block of a non-zero task code; duration = block length); the Mark column holds no codes", "Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "probe wavelengths [780.0, 805.0, 830.0] nm 
  - {"bids": "sub-306/nirs/sub-306_task-stroop_run-1_nirs.snirf", "n_times_src": 34014, "n_times_out": 34014, "n_ch_src": 70, "data_exact": true, "time_equal": true, "events_src": 45, "events_tsv": 45, "events_from": "reader_stim", "fs": 25.641, "duration_s": 1326.55, "pos_dim": 0, "mne_ok": true, "notes": ["source/detector pairs from the export header pair list (35 pairs)", "events from the Shimadzu Task column (one event per block of a non-zero task code; duration = block length); the Mark column holds no codes", "Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "probe wavelengths [780.0, 805.0, 830.0] nm 
  - {"bids": "sub-424/nirs/sub-424_task-stroop_run-3_nirs.snirf", "n_times_src": 28173, "n_times_out": 28173, "n_ch_src": 70, "data_exact": true, "time_equal": true, "events_src": 41, "events_tsv": 41, "events_from": "reader_stim", "fs": 25.641, "duration_s": 1098.75, "pos_dim": 0, "mne_ok": true, "notes": ["source/detector pairs from the export header pair list (35 pairs)", "events from the Shimadzu Task column (one event per block of a non-zero task code; duration = block length); the Mark column holds no codes", "Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "probe wavelengths [780.0, 805.0, 830.0] nm 
  - {"bids": "sub-425/nirs/sub-425_task-stroop_run-3_nirs.snirf", "n_times_src": 25450, "n_times_out": 25450, "n_ch_src": 70, "data_exact": true, "time_equal": true, "events_src": 37, "events_tsv": 37, "events_from": "reader_stim", "fs": 25.641, "duration_s": 992.55, "pos_dim": 0, "mne_ok": true, "notes": ["source/detector pairs from the export header pair list (35 pairs)", "events from the Shimadzu Task column (one event per block of a non-zero task code; duration = block length); the Mark column holds no codes", "Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "probe wavelengths [780.0, 805.0, 830.0] nm (
- aggregates over recordings: {'data_exact': 165, 'time_equal': 165, 'mne_ok': 165, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 165, 'events_from_reader_stim': 165}

## Tree (top level + first subject; tree total 776 files)
- .bidsignore
- .git
- .gitignore
- .nemar
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-304
- sub-305
- sub-306
- sub-307
- sub-308
- sub-309
- sub-310
- sub-311
- sub-313
- sub-314
- sub-315
- sub-316
- sub-317
- sub-319
- sub-320
- sub-321

## dataset_description.json
```
{
  "Name": "fNIRS Dataset for Stroop Decoding",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Lingwei, Zeng"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.31839673",
    "https://figshare.com/articles/dataset/fNIRS_Dataset_for_Stroop_Decoding/31839673"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "ca02b73ce3",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.31839673",
      "URL": "https://figshare.com/articles/dataset/fNIRS_Dataset_for_Stroop_Decoding/31839673"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
}

```
## participants.tsv
```
participant_id
sub-304
sub-305
sub-306
sub-307
sub-308
sub-309
sub-310
sub-311
sub-313
sub-314
sub-315
sub-316
sub-317
sub-319
sub-320
sub-321
sub-322
sub-324
sub-325
sub-326
sub-327
sub-328
sub-330
sub-331
sub-332
sub-333
sub-334
sub-335
sub-337
sub-338
sub-339
sub-340
sub-341
sub-342
sub-403
sub-404
sub-406
sub-407
sub-408
sub-409
sub-410
sub-411
sub-412
sub-413
sub-414
sub-415
sub-416
sub-417
sub-418
sub-419
sub-420
sub-422
sub-423
sub-424
sub-425

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# fNIRS Dataset for Stroop Decoding

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Cognitive state decoding is key to brain-computer interface technology, serves as a promising tool for psychiatric diagnosis and rehabilitation, and offers a novel perspective for neuroscientific study. Datasets for decoding cognitive states using optical neuroimaging modalities remain scarce. To [...]

## Source

- Repository: figshare (figshare:31839673)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.31839673
- URL: https://figshare.com/articles/dataset/fNIRS_Dataset_for_Stroop_Decoding/31839673
- Creators (repository metadata): Lingwei, Zeng
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)

## Contents of this copy

- Recordings converted: 165 of 165 selected (table files in the release); subjects: 55; total duration: 47.905 h.
- fNIRS recording files found by the census, by format: {'table': 165}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 171, 'csv': 165, 'm': 21, '': 1, 'sd': 1}. They stay available from the source repository.
- Preprocessed exports (NirsData/test*/prep), MATLAB copies, behavioural data (ExpBehavData) and analysis code (Code/) are not converted; they remain available from the source.
- Tasks (BIDS task labels): stroop.
- Signal type (census): Hb concentration (table names/headers).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 5775, 'NIRSCWHBR': 5775}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 55 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Census value, sex split: 3 F (source: metadata/paper text).

## Conversion

- Shimadzu LABNIRS/FOIRE text exports were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR; BIDS types NIRSCWHBO/NIRSCWHBR; the HbT columns were left out, see the notes); values are unchanged. Source/detector indices are the probe pairs listed in the export header; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Shimadzu text exports; only files whose header ends in a Time(sec)/oxyHb table are signals.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal; for channels left out by the dataset config, see the notes, the comparison is with the source without them), and by counting events independently in the source.
- 165 of 165 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt); Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events; events from the Shimadzu Task column (one event per block of a non-zero task code; duration = block length); the Mark column holds no codes; probe wavelengths [780.0, 805.0, 830.0] nm (hemoglobin-only source file) from paper: "an optical brain function imaging device (LABNIRS, Shimadzu Corp., Japan) was used to monitor the concentration of hemoglobin in the frontal cortex via a three-wavelength near-infrared semiconductor laser (780 nm, 805 nm, and 830 nm)." (Sci Data data descriptor "An fNIRS Dataset for Cognitive Decoding during a Multi-day Block-design ..." (Europe PMC fullTextXML PMC13443585, PMID 42557261), section Methods > Instruments); source/detector pairs from the export header pair list (35 pairs).

## Known issues

- The release does not state the unit of the HbO/HbR values: channels.tsv gives units n/a and the values are stored as released (their magnitudes alone do not identify the unit).

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (c) 2D layout only.

## Events

- 6156 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- The Mark column of these Shimadzu exports is empty; events are converted from the Task column: one event per block of a non-zero Task code (onset = first sample of the block, duration = block length), trial_type = the code (11, 12, 13, 101, 102). The meaning of each code is not stated in the converted files.

## Known gaps

- no associated paper identified.


```
## sample sub-304/nirs/sub-304_task-stroop_run-1_nirs.json
```
{
  "TaskName": "stroop",
  "SamplingFrequency": 25.641,
  "NIRSChannelCount": 70,
  "NIRSSourceOptodeCount": 12,
  "NIRSDetectorOptodeCount": 12,
  "RecordingDuration": 1189.34,
  "RecordingType": "continuous",
  "Manufacturer": "Shimadzu"
}

```
## sample sub-304/nirs/sub-304_task-stroop_run-1_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 hbo	NIRSCWHBO	S1	D1	n/a	n/a	good
S1_D1 hbr	NIRSCWHBR	S1	D1	n/a	n/a	good
S2_D1 hbo	NIRSCWHBO	S2	D1	n/a	n/a	good
S2_D1 hbr	NIRSCWHBR	S2	D1	n/a	n/a	good
S2_D2 hbo	NIRSCWHBO	S2	D2	n/a	n/a	good
S2_D2 hbr	NIRSCWHBR	S2	D2	n/a	n/a	good
S3_D2 hbo	NIRSCWHBO	S3	D2	n/a	n/a	good
S3_D2 hbr	NIRSCWHBR	S3	D2	n/a	n/a	good
S3_D3 hbo	NIRSCWHBO	S3	D3	n/a	n/a	good
S3_D3 hbr	NIRSCWHBR	S3	D3	n/a	n/a	good
S4_D3 hbo	NIRSCWHBO	S4	D3	n/a	n/a	good
S4_D3 hbr	NIRSCWHBR	S4	D3	n/a	n/a	good
S4_D4 hbo	NIRSCWHBO	S4	D4	n/a	n/a	good
S4_D4 hbr	NIRSCWHBR	S4	D4	n/a	n/a	good
S5_D4 hbo	NIRSCWHBO	S5	D4	n/a	n/a	good
S5_D4 hbr	NIRSCWHBR	S5	D4	n/a	n/a	good
S1_D5 hbo	NIRSCWHBO	S1	D5	n/a	n/a	good
S1_D5 hbr	NIRSCWHBR	S1	D5	n/a	n/a	good
S6_D1 hbo	NIRSCWHBO	S6	D1	n/a	n/a	good
S6_D1 hbr	NIRSCWHBR	S6	D1	n/a	n/a	good
S2_D6 hbo	NIRSCWHBO	S2	D6	n/a	n/a	good
S2_D6 hbr	NIRSCWHBR	S2	D6	n/a	n/a	good
S7_D2 hbo	NIRSCWHBO	S7	D2	n/a	n/a	good
S7_D2 hbr	NIRSCWHBR	S7	D2	n/a	n/a	good
S3_D7 hbo	NIRSCWHBO	S3	D7	n/a	n/a	good
S3_D7 hbr	NIRSCWHBR	S3	D7	n/a	n/a	good
S8_D3 hbo	NIRSCWHBO	S8	D3	n/a	n/a	good
S8_D3 hbr	NIRSCWHBR	S8	D3	n/a	n/a	good
S4_D8 hbo	NIRSCWHBO	S4	D8	n/a	n/a	good
S4_D8 hbr	NIRSCWHBR	S4	D8	n/a	n/a	good
S9_D4 hbo	NIRSCWHBO	S9	D4	n/a	n/a	good
S9_D4 hbr	NIRSCWHBR	S9	D4	n/a	n/a	good
S5_D9 hbo	NIRSCWHBO	S5	D9	n/a	n/a	good
S5_D9 hbr	NIRSCWHBR	S5	D9	n/a	n/a	good
S6_D5 hbo	NIRSCWHBO	S6	D5	n/a	n/a	good
S6_D5 hbr	NIRSCWHBR	S6	D5	n/a	n/a	good
S6_D6 hbo	NIRSCWHBO	S6	D6	n/a	n/a	good
```
## sample sub-304/nirs/sub-304_task-stroop_run-1_events.tsv
```
onset	duration	trial_type	value
73.905	0.039	101	1.0
316.641	0.039	11	1.0
338.559	0.039	12	1.0
360.555	0.039	13	1.0
382.629	0.039	12	1.0
407.667	0.039	11	1.0
429.663	0.039	12	1.0
451.581	0.039	13	1.0
473.655	0.039	12	1.0
484.809	0.039	101	1.0
502.905	0.039	13	1.0
524.901	0.039	12	1.0
546.975	0.039	12	1.0
568.893	0.039	13	1.0
590.811	0.039	11	1.0
612.807	0.039	13	1.0
634.842	0.039	12	1.0
656.721	0.039	12	1.0
678.639	0.039	12	1.0
722.67	0.039	11	1.0
744.627	0.039	11	1.0
766.545	0.039	13	1.0
788.541	0.039	12	1.0
810.615	0.039	11	1.0
832.533	0.039	12	1.0
854.529	0.039	11	1.0
876.447	0.039	13	1.0
898.443	0.039	13	1.0
920.478	0.039	12	1.0
942.435	0.039	11	1.0
964.431	0.039	11	1.0
986.349	0.039	13	1.0
1008.345	0.039	11	1.0
1030.263	0.039	13	1.0
1052.337	0.039	12	1.0
1074.333	0.039	12	1.0
1096.251	0.039	11	1.0
1118.208	0.039	13	1.0
1140.165	0.039	13	1.0
1168.479	0.039	102	1.0

```
## sample sub-304/nirs/sub-304_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
S6	source	n/a	n/a	n/a	n/a	n/a	n/a
S7	source	n/a	n/a	n/a	n/a	n/a	n/a
S8	source	n/a	n/a	n/a	n/a	n/a	n/a
S9	source	n/a	n/a	n/a	n/a	n/a	n/a
S10	source	n/a	n/a	n/a	n/a	n/a	n/a
S11	source	n/a	n/a	n/a	n/a	n/a	n/a
S12	source	n/a	n/a	n/a	n/a	n/a	n/a
D1	detector	n/a	n/a	n/a	n/a	n/a	n/a
D2	detector	n/a	n/a	n/a	n/a	n/a	n/a
D3	detector	n/a	n/a	n/a	n/a	n/a	n/a
D4	detector	n/a	n/a	n/a	n/a	n/a	n/a
D5	detector	n/a	n/a	n/a	n/a	n/a	n/a
D6	detector	n/a	n/a	n/a	n/a	n/a	n/a
D7	detector	n/a	n/a	n/a	n/a	n/a	n/a
D8	detector	n/a	n/a	n/a	n/a	n/a	n/a
D9	detector	n/a	n/a	n/a	n/a	n/a	n/a
D10	detector	n/a	n/a	n/a	n/a	n/a	n/a
D11	detector	n/a	n/a	n/a	n/a	n/a	n/a
D12	detector	n/a	n/a	n/a	n/a	n/a	n/a

```
## sample sub-304/nirs/sub-304_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
