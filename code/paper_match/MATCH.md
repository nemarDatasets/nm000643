# Paper/report match of this deposit

- Repository record: Ziyan Deng (first author) (2026). fNIRS experimental data; fNIRS实验数据. https://doi.org/10.57760/sciencedb.42071
- Association: no-paper (data statement: Science Data Bank record 'fNIRS experimental data' (this release) / deposit ReferencesAndLinks doi:10.57760/sciencedb.42071 and doi:10.1080/0014 [...]; N: not stated in the record / deposit 72 sub-* folders, 72 snirf; task: task-state recordings, task not named / deposit TaskName rumourcorrection; device: NIRSport2, 760/850 nm, 7.8125 Hz / deposit Manufacturer NIRx Medizintechnik GmbH, 8 src, 8 det, 23 pairs, 760/850 nm, 10.1725 Hz; authors: Ziyan Deng (record creator) / deposit Authors: Ziyan Deng; Name '(Ding et al. 2026)').
- Match made by the facts lane against commit 13e84b255403c2b3eb4dc80bd3f44296d1996fe7; written into the deposit by the paperenrich writer lane (subagent 9150a19c).
- Licence of the copy used: CC-BY-SA.
- Quotes are verbatim from the paper/report; quotes that the privacy screen flags are withheld (source/page kept).
- Verdicts: agree = same value; fill = stated by the paper/report, missing in the deposit; disagree = different value (the data are kept; see README Known issues).

| fact | deposit value | paper value | verdict | quote | source/page |
| --- | --- | --- | --- | --- | --- |
| device.make | NIRx Medizintechnik GmbH | Nanjing Jianchuang Technology Co., Ltd. | disagree (note: company as written in the record (probably the Chinese supplier); NIRSport2 is a NIRx model and the files' header says NIRx Medizintechnik GmbH) | "This dataset was collected using NIRSport2 near-infrared spectroscopy brain functional imaging equipment (Nanjing Jianchuang Technology Co., Ltd., China)" | doi:10.57760/sciencedb.42071, record > description (Abstract), paragraph 4 |
| device.model | not stated | NIRSport2 | fill | "This dataset was collected using NIRSport2 near-infrared spectroscopy brain functional imaging equipment (Nanjing Jianchuang Technology Co., Ltd., China)" | doi:10.57760/sciencedb.42071, record > description (Abstract), paragraph 4 |
| device.wavelengths_nm | 760, 850 | 760, 850 | agree | "The device is based on a dual wavelength detection system of 760nm and 850nm, with a sampling frequency of 7.8125Hz" | doi:10.57760/sciencedb.42071, record > description (Abstract), paragraph 4 |
| device.sampling_rate_hz | 10.1725 | 7.8125 | disagree (note: record value; the deposit's files run at 10.1725 Hz) | "The device is based on a dual wavelength detection system of 760nm and 850nm, with a sampling frequency of 7.8125Hz" | doi:10.57760/sciencedb.42071, record > description (Abstract), paragraph 4 |
