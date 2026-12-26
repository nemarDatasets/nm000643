# ScienceDB V1 acquisition metadata

[Ziyan Deng, fNIRS experimental data](https://doi.org/10.57760/sciencedb.42071). This comparison records the original sidecar values before the model name was added. The current files use the header manufacturer and the sampling frequency derived from the time vectors. The record supplies the NIRSport2 model name. See source_comparison.json for the corresponding source quotations.

| fact | deposit value | record value | verdict | quote | source/page |
| --- | --- | --- | --- | --- | --- |
| device.make | NIRx Medizintechnik GmbH | Nanjing Jianchuang Technology Co., Ltd. | disagree | "This dataset was collected using NIRSport2 near-infrared spectroscopy brain functional imaging equipment (Nanjing Jianchuang Technology Co., Ltd., China)" | doi:10.57760/sciencedb.42071, record > description (Abstract), paragraph 4 |
| device.model | not stated | NIRSport2 | fill | "This dataset was collected using NIRSport2 near-infrared spectroscopy brain functional imaging equipment (Nanjing Jianchuang Technology Co., Ltd., China)" | doi:10.57760/sciencedb.42071, record > description (Abstract), paragraph 4 |
| device.wavelengths_nm | 760, 850 | 760, 850 | agree | "The device is based on a dual wavelength detection system of 760nm and 850nm, with a sampling frequency of 7.8125Hz" | doi:10.57760/sciencedb.42071, record > description (Abstract), paragraph 4 |
| device.sampling_rate_hz | 10.1725 | 7.8125 | disagree | "The device is based on a dual wavelength detection system of 760nm and 850nm, with a sampling frequency of 7.8125Hz" | doi:10.57760/sciencedb.42071, record > description (Abstract), paragraph 4 |
