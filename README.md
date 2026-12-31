[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000643-blue)](https://doi.org/10.82901/nemar.nm000643)

# fNIRS experimental data (Deng et al., 2026): food-safety rumour correction task, 72 participants

This BIDS-NIRS conversion contains raw continuous-wave light intensities from 72 recordings of a food-safety rumour correction task. Each recording corresponds to one participant folder in the ScienceDB release.

## Source

Ziyan Deng (2026). *fNIRS experimental data*. Science Data Bank, V1.
[Dataset record](https://www.scidb.cn/detail?dataSetId=5c4581369d2a48a4a3e061c8e622ffc4) · [DOI 10.57760/sciencedb.42071](https://doi.org/10.57760/sciencedb.42071).

The dataset record names Ziyan Deng as its only creator. The related article has Yi Ding as first author and Ziyan Deng as second, so the two are cited under different names.

The data are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Please cite the dataset and Ding et al. (2026), [Wired to believe: source-authority cues shape perceived AI capability and neural persuasion](https://doi.org/10.1080/00140139.2026.2734930), *Ergonomics*.

## Scope and privacy

All 72 SNIRF recordings were converted, one per participant across three groups of 24. The article abstract reports 70 adults. This release retains all 72 source recordings without inferring which participants contributed to the reported analysis. The letters in the subject labels distinguish source groups. Their correspondence to the experimental conditions is undocumented.

The current tree omits the separate collection of 865 original files, including 72 ZIP archives and the unmodified SNIRFs. The 793 non-SNIRF files were excluded from conversion. The BIDS copies use participant labels in SubjectID and omit MeasurementDate and MeasurementTime. The intensity samples, relative time vectors, probe geometry and stimulus data match the source SNIRFs. The 72 recordings total 5.303 hours.

## Acquisition and task

The label `rumourcorrection` denotes judgements before and after a robot delivered corrections attributed to social media users, local news outlets or national regulators. The 922 events retain the source trigger codes 9, 10, 11, 12, 13, 17 and 34. The source provides no condition key. The uniform 10-second durations come from the export and should not be interpreted as measured response times.

Each recording contains 46 amplitude channels from 23 source–detector pairs at 760 and 850 nm, with eight sources and eight detectors. The SNIRF headers identify NIRx Medizintechnik GmbH and the time vectors give 10.1725 Hz (10.17 Hz rounded). The ScienceDB description lists NIRSport2, Nanjing Jianchuang Technology Co., Ltd. and 7.8125 Hz. The sidecars use the header manufacturer and measured rate. The conversion did not resample the signals or apply the haemoglobin processing described in the record.

## Ethics

Ding et al. (2026), participant methods and ethical approval statement, as quoted in the conversion record

> Written informed consent was obtained from all participants prior to participation. The study received prior approval from the Ethics Committee of the Institute of Neuroscience and Cognitive Psychology, Anhui Polytechnic University (No. AHPU-SEM-2023-002).

## Code and derivatives

The `code/` directory contains historical conversion, processing and quality-control scripts. Reproduction requires the original data and additional census inputs outside this tree. The acquisition comparison in `code/qc/source_comparison.md` summarizes the differences between the record and the files. The montage derivative provides estimated optode and channel positions. NeuralReport quality checks are in `derivatives/neuralreport/`.

## Channel QC

Eight low-signal channel records (`S3_D4 760` and `S3_D4 850` in `sub-h6`, `sub-l3`, `sub-l15`, and `sub-l18`) are marked `status="bad"` in their respective `*_channels.tsv` files with `status_description` noting low signal.

Six more channels in five recordings are marked `bad`, because they receive almost no light and show no heartbeat in two tests: `S2_D2 760` in `sub-h6`, `S3_D4 760` in `sub-l13`, `sub-m11` and `sub-m13`, and `S3_D4` at both wavelengths in `sub-m4`. Seven others are as dark and stay `good`; check them before use. Six show a heartbeat: `S2_D2 850` in `sub-h6`, `S7_D7 760` in `sub-l6`, `S4_D4 760` in `sub-m2`, `S3_D4 760` in `sub-m8`, `S8_D8 760` in `sub-m15` and `S3_D5 760` in `sub-m19`. For `S3_D4 760` in `sub-h7` the two tests disagree.
