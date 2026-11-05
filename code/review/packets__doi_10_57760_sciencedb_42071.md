# Review packet: doi_10_57760_sciencedb_42071

- cid: doi:10.57760/sciencedb.42071 | family: snirf | census format: nirs; nirx; snirf | device: NIRx | licence: CC-BY-SA-4.0 | census hours 5.3 | census participants 72
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/doi_10_57760_sciencedb_42071/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/8f018278cb/scripts/fnirs_bids (commit 8f018278cb)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/8f018278cb/scripts/fnirs_bids/configs/doi_10_57760_sciencedb_42071.json

## Gate report
```json
{
 "id": "doi_10_57760_sciencedb_42071",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 2090,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1440,
   "warning:JSON_KEY_RECOMMENDED": 649,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 72,
  "ok": 72,
  "data_exact": 72,
  "n_times_ok": 72,
  "time_equal": 72,
  "mne_ok": 72
 },
 "events": {
  "expected": 922,
  "tsv": 922,
  "src_stim_rows": 922,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 438,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 438,
 "bytes": 41014769,
 "subjects": 72,
 "hours": 5.303,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 72, 'nirs': 72, 'nirx': 72, 'duplicates_by_fingerprint': 0}; selected 72; ok 72; fail 0; subjects 72 (census measured 72); hours 5.303; subject rules {'census': 72}
- errors: 0
- first and last recordings (of 72):
  - {"bids": "sub-h1/nirs/sub-h1_task-rumourcorrection_nirs.snirf", "n_times_src": 2902, "n_times_out": 2902, "n_ch_src": 46, "data_exact": true, "time_equal": true, "events_src": 13, "events_tsv": 13, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 285.278, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 46}}
  - {"bids": "sub-h10/nirs/sub-h10_task-rumourcorrection_nirs.snirf", "n_times_src": 1880, "n_times_out": 1880, "n_ch_src": 46, "data_exact": true, "time_equal": true, "events_src": 13, "events_tsv": 13, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 184.812, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 46}}
  - {"bids": "sub-h11/nirs/sub-h11_task-rumourcorrection_nirs.snirf", "n_times_src": 2984, "n_times_out": 2984, "n_ch_src": 46, "data_exact": true, "time_equal": true, "events_src": 13, "events_tsv": 13, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 293.339, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 46}}
  - {"bids": "sub-m8/nirs/sub-m8_task-rumourcorrection_nirs.snirf", "n_times_src": 2617, "n_times_out": 2617, "n_ch_src": 46, "data_exact": true, "time_equal": true, "events_src": 12, "events_tsv": 12, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 257.262, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 46}}
  - {"bids": "sub-m9/nirs/sub-m9_task-rumourcorrection_nirs.snirf", "n_times_src": 2580, "n_times_out": 2580, "n_ch_src": 46, "data_exact": true, "time_equal": true, "events_src": 12, "events_tsv": 12, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 253.624, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 46}}
- aggregates over recordings: {'data_exact': 72, 'time_equal': 72, 'mne_ok': 72, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 72, 'events_from_snirf_stim': 72}

## Tree (top level + first subject; tree total 438 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-h1
- sub-h10
- sub-h11
- sub-h12
- sub-h13
- sub-h14
- sub-h15
- sub-h16
- sub-h17
- sub-h18
- sub-h19
- sub-h2
- sub-h20
- sub-h21
- sub-h22
- sub-h23
- sub-h24
- sub-h3
- sub-h4
- sub-h5

## dataset_description.json
```
{
  "Name": "fNIRS experimental data",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-SA-4.0",
  "Authors": [
    "Ziyan Deng"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.57760/sciencedb.42071",
    "https://www.scidb.cn/detail?dataSetId=5c4581369d2a48a4a3e061c8e622ffc4",
    "https://doi.org/10.1080/00140139.2026.2734930"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "8f018278cb",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.57760/sciencedb.42071",
      "URL": "https://www.scidb.cn/detail?dataSetId=5c4581369d2a48a4a3e061c8e622ffc4"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1080/00140139.2026.2734930)."
}

```
## participants.tsv
```
participant_id
sub-h1
sub-h10
sub-h11
sub-h12
sub-h13
sub-h14
sub-h15
sub-h16
sub-h17
sub-h18
sub-h19
sub-h2
sub-h20
sub-h21
sub-h22
sub-h23
sub-h24
sub-h3
sub-h4
sub-h5
sub-h6
sub-h7
sub-h8
sub-h9
sub-l1
sub-l10
sub-l11
sub-l12
sub-l13
sub-l14
sub-l15
sub-l16
sub-l17
sub-l18
sub-l19
sub-l2
sub-l20
sub-l21
sub-l22
sub-l23
sub-l24
sub-l3
sub-l4
sub-l5
sub-l6
sub-l7
sub-l8
sub-l9
sub-m1
sub-m10
sub-m11
sub-m12
sub-m13
sub-m14
sub-m15
sub-m16
sub-m17
sub-m18
sub-m19
sub-m2
sub-m20
sub-m21
sub-m22
sub-m23
sub-m24
sub-m3
sub-m4
sub-m5
sub-m6
sub-m7
sub-m8
sub-m9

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
# fNIRS experimental data

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

This dataset was collected using NIRSport2 near-infrared spectroscopy brain functional imaging equipment (Nanjing Jianchuang Technology Co., Ltd., China), and recorded the concentration changes of oxygenated hemoglobin (HbO) and deoxygenated hemoglobin (HbR) in the cerebral cortex of participants [...]

## Source

- Repository: doi (doi:10.57760/sciencedb.42071)
- Dataset DOI: https://doi.org/10.57760/sciencedb.42071
- URL: https://www.scidb.cn/detail?dataSetId=5c4581369d2a48a4a3e061c8e622ffc4
- Creators (repository metadata): Ziyan Deng
- Publication year: 2026
- Licence stated by the source: CC-BY-SA-4.0 (https://creativecommons.org/licenses/by-sa/4.0/legalcode)
- Associated paper: doi:10.1080/00140139.2026.2734930 (Wired to believe: source-authority cues shape perceived AI capability and neural persuasion) [paper link (confirmed, repo)]

## Contents of this copy

- Recordings converted: 72 of 72 selected (snirf files in the release); subjects: 72; total duration: 5.303 h.
- fNIRS recording files found by the census, by format: {'snirf': 72, 'nirs': 72, 'nirx': 72}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 73, 'tri': 72, 'wl1': 72, 'wl2': 72, 'roh': 72, 'nirs': 72, 'hdr': 72}. They stay available from the source repository.
- Task label from the associated paper: evaluation of food-safety rumours before and after corrections delivered by a robot attributed to sources of differing authority. Event codes are integers as stored by the NIRx export; their meaning is not defined in the release.
- Tasks (BIDS task labels): rumourcorrection.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (Homer .nirs d); raw CW intensity (NIRx .wl1/.wl2); raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 3312}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 72 converted subjects. The release has no per-subject demographic table, so only participant_id is given.
- Census value, population: Healthy (source: paper (gold)).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 72 of 72 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (a) MNI / template 3D.

## Events

- 922 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.


```
## sample sub-h1/nirs/sub-h1_task-rumourcorrection_nirs.json
```
{
  "TaskName": "rumourcorrection",
  "SamplingFrequency": 10.1725,
  "NIRSChannelCount": 46,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 285.278,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH"
}

```
## sample sub-h1/nirs/sub-h1_task-rumourcorrection_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D3 760	NIRSCWAMPLITUDE	S1	D3	760.0	n/a	good
S1_D6 760	NIRSCWAMPLITUDE	S1	D6	760.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D2 760	NIRSCWAMPLITUDE	S2	D2	760.0	n/a	good
S2_D4 760	NIRSCWAMPLITUDE	S2	D4	760.0	n/a	good
S2_D7 760	NIRSCWAMPLITUDE	S2	D7	760.0	n/a	good
S3_D1 760	NIRSCWAMPLITUDE	S3	D1	760.0	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	n/a	good
S3_D4 760	NIRSCWAMPLITUDE	S3	D4	760.0	n/a	good
S3_D5 760	NIRSCWAMPLITUDE	S3	D5	760.0	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	n/a	good
S4_D5 760	NIRSCWAMPLITUDE	S4	D5	760.0	n/a	good
S5_D3 760	NIRSCWAMPLITUDE	S5	D3	760.0	n/a	good
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	n/a	good
S6_D1 760	NIRSCWAMPLITUDE	S6	D1	760.0	n/a	good
S6_D6 760	NIRSCWAMPLITUDE	S6	D6	760.0	n/a	good
S6_D7 760	NIRSCWAMPLITUDE	S6	D7	760.0	n/a	good
S6_D8 760	NIRSCWAMPLITUDE	S6	D8	760.0	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	n/a	good
S7_D8 760	NIRSCWAMPLITUDE	S7	D8	760.0	n/a	good
S8_D6 760	NIRSCWAMPLITUDE	S8	D6	760.0	n/a	good
S8_D8 760	NIRSCWAMPLITUDE	S8	D8	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S1_D3 850	NIRSCWAMPLITUDE	S1	D3	850.0	n/a	good
S1_D6 850	NIRSCWAMPLITUDE	S1	D6	850.0	n/a	good
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	n/a	good
S2_D2 850	NIRSCWAMPLITUDE	S2	D2	850.0	n/a	good
S2_D4 850	NIRSCWAMPLITUDE	S2	D4	850.0	n/a	good
S2_D7 850	NIRSCWAMPLITUDE	S2	D7	850.0	n/a	good
S3_D1 850	NIRSCWAMPLITUDE	S3	D1	
```
## sample sub-h1/nirs/sub-h1_task-rumourcorrection_events.tsv
```
onset	duration	trial_type	value
100.689	10.0	11	1.0
109.155	10.0	34	1.0
127.683	10.0	9	1.0
146.467	10.0	34	1.0
164.676	10.0	9	1.0
172.723	10.0	17	1.0
191.672	10.0	10	1.0
210.099	10.0	34	1.0
228.664	10.0	9	1.0
240.675	10.0	17	1.0
255.659	10.0	10	1.0
273.867	10.0	17	1.0
278.654	10.0	10	1.0

```
## sample sub-h1/nirs/sub-h1_optodes.tsv
```
name	type	x	y	z
S1	source	0.181	89.249	-7.826
S2	source	-0.235	62.434	65.513
S3	source	-35.609	78.819	16.092
S4	source	-51.83	55.753	37.164
S5	source	-54.498	68.788	-18.293
S6	source	35.272	78.97	16.408
S7	source	51.167	56.349	37.498
S8	source	54.021	69.084	-17.587
D1	detector	-0.04	83.39	31.683
D2	detector	-0.371	29.335	87.712
D3	detector	-29.23	85.182	-14.189
D4	detector	-29.48	60.438	57.351
D5	detector	-64.987	49.59	10.244
D6	detector	29.184	85.158	-13.797
D7	detector	28.847	60.759	57.469
D8	detector	64.38	50.37	10.803

```
## sample sub-h1/nirs/sub-h1_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
