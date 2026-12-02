[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001006-blue)](https://doi.org/10.82901/nemar.nm001006)

# Perceived Mental Workload Detection using Multimodal Physiological Data - Deep Learning, GitHub Linked

BIDS-formatted FNIRS dataset prepared for open release on NEMAR under **CC0-1.0**.
## Dataset type: derivative
- dataset_description.json says DatasetType "derivative" because the release holds oxygenated haemoglobin (HbO) and deoxygenated haemoglobin (HbR) concentration changes, not measured light intensities. The values are those of the release, unchanged.
- Processing not described by the source: neither the repository record nor the files of the release say how these values were produced from the measured intensities.

## Citation and contact

Tenzing Dolmans, Mannes Poel, Jan-Willem van 't Klooster, Bernard P. Veldkamp. "Perceived Mental Workload Detection using Multimodal Physiological Data - Deep Learning, GitHub Linked". 4TU.ResearchData, version 1, https://doi.org/10.4121/12932801.v1 (https://data.4tu.nl/articles/_/12932801/1). This deposit is a signal-identical BIDS conversion of that CC0 release.

## Source & Attribution

- **Source URL:** https://data.4tu.nl/articles/_/12932801/1
- **Source DOI:** 10.4121/12932801.v1 (https://doi.org/10.4121/12932801.v1, version 1)
- **License:** CC0-1.0

## Ethics Approval

> The studies involving human participants were reviewed and approved by University of Twente Behavioural, Management and Social Sciences Ethics Committee. The patients/participants provided their written informed consent to participate in this study. (europepmc:PMC7829255 (doi:10.3389/fnhum.2020.609096))
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- HbO and HbR are in `/nirs/data1`, ordered by source-detector pair. No value was changed.
- Optode positions are not given by the source and are stored as NaN in the SNIRF probe.
- All 22 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.

## Overview

- Study: mental workload while solving logic puzzles. The data were collected in June/July 2020 in the Behavioural, Management and Social Sciences Lab of the University of Twente (source README). Participants solved up to five zebra puzzles (verbal logic puzzles) in random order within one hour and rated each puzzle's difficulty from 1 to 7 (paper doi:10.3389/fnhum.2020.609096).
- Recording: four modalities were streamed with LabStreamingLayer and saved by LabRecorder as one XDF file per participant: fNIRS (Artinis Brite24; 27 channels from 10 transmitters and 8 receivers; 756 and 853 nm; 10 Hz), photoplethysmography and galvanic skin response (Shimmer3 GSR+, 256 Hz) and eye tracking (Tobii Pro X3-120, 120 Hz). The fNIRS stream holds oxygenated (O2Hb) and deoxygenated (HHb) haemoglobin values computed by the acquisition software (paper: Beer-Lambert modified optical densities).
- Cohort (aggregate): 22 participants. The paper reports 23 recorded (11 male, 12 female; mean age 24.7, range 20-57 years), one excluded for poor data quality. participants.tsv: Gender 10 F, 9 M, 3 n/a; Age given for 19 (20-57 years).
- Source release: 4TU.ResearchData doi:10.4121/12932801.v1, version 1 (CC0): Data.rar, with the raw recordings (folder all/: one XDF file per participant with all streams and markers), marker files, per-participant epoch csv files, TFRecord files and weights, and README.md. These raw recordings are not part of this deposit.
- This deposit: only the fNIRS signals, as 22 SNIRF files (sub-<NN>/nirs/sub-<NN>_task-nirs_nirs.snirf), each with 54 channels (27 channels x HbO and HbR; BIDS types NIRSCWHBO and NIRSCWHBR), sampled at about 10.02 Hz (from each file's time vector), with channels.tsv, events.tsv, optodes.tsv (no positions) and coordsystem.json. PPG, GSR and eye tracking are not included.

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC0-1.0 (matching the CC0 licence confirmed on the 4TU.ResearchData version 1 source record, doi:10.4121/12932801.v1).
- Ethics approvals recorded in dataset_description.json: The studies involving human participants were reviewed and approved by University of Twente Behavioural, Management and Social Sciences Ethics Committee. The patients/participants provided their written informed consent to participate in this study. (europepmc:PMC7829255 (doi:10.3389/fnhum.2020.609096)).

## At a glance

- 22 participant(s); 22 SNIRF recording(s); task(s): nirs; device (sidecar): Artinis Medical Systems B.V.; sampling 10.0247 Hz (conversion is signal-identical; see SNIRF container notes and Overview above).
