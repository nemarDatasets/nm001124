[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001124-blue)](https://doi.org/10.82901/nemar.nm001124)

# A Continuous Multi-night EEG Sleep Database

## What this dataset is

BIDS (raw) EEG dataset: A Continuous Multi-night EEG Sleep Database. This deposit contains 20 participant(s); 3 session label(s); 58 EEG recording(s); task(s): sleep. Source record: https://osf.io/gx36m/.
Whole-night recordings from 20 healthy adults over three consecutive nights (58 nights, 512.9 h in total), with sleep staging by three
independent physician experts (AASM criteria, 30 s epochs).


## Citation and contact

Shaofei Ying, Junze Fu, Lin Wang, Haokai Zhang, Yue Yu, Hongqiong Wang, Jiaxin Xie, Tiejun Liu. "A Continuous Multi-night EEG Sleep Database". https://osf.io/gx36m/. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream release: Ying S., "A Continuous Multi-night EEG Sleep Database", Open Science Framework, https://doi.org/10.17605/OSF.IO/GX36M (OSF node licence CC0 1.0 Universal; OSF
files as downloaded on 2026-12-05). Data descriptor: https://doi.org/10.1038/s41597-025-05202-6 (Ying et al., Scientific Data 2025).

## What was converted
- One subject per upstream participant folder (SLP001 to SLP020), one session per recorded night (`ses-1`, `ses-2`, `ses-3` = upstream Day1 to Day3; SLP004 and SLP020
  have no second night upstream). The EDF files are copied unmodified (500 Hz, no resampling or filtering by us); only the EDF header date, patient and
  recording fields were anonymised. The data providers applied a 0.3-40 Hz band-pass filter before EDF export (data descriptor).
- Channels per night: five EEG (F4-A1, C4-A1, FT8-A1, O2-A1, P4-A1), two EOG (EOG-R, EOG-L), one chin EMG; channel order differs between nights and
  is preserved from each file.
- Sleep stage labels of the three experts (`*_Expert{1,2,3}.txt`) become `events.tsv` (columns onset, duration, trial_type, annotator).
- Sex and age from `Details information for subjects by Expert1.xlsx` become `participants.tsv`.

## What was left out
The upstream per-30-second `.csv` label files (same labels as the `.txt` files), the three `Details information ... .xlsx` workbooks (only sex and age
used), the spindle/slow-wave feature description workbook, normality-test workbook, `Code availability.zip` and `Readme.txt`.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 500.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC0-1.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The experiment received approval from UESTC Ethics Committee (Ethics approval number: 1061420210617002), and all procedures were conducted in accordance with the Helsinki Declaration. Furthermore, consent for data publication was obtained from all participants.

## At a glance

- 20 participant(s); 3 session(s); 58 EEG recording(s); task(s): sleep; device (sidecar): n/a; sampling 500.0 Hz (conversion is signal-identical; details in Conversion above).
