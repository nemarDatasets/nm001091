[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001091-blue)](https://doi.org/10.82901/nemar.nm001091)

# Multimodal brain, autonomic and phenomenological data for the acute effects of N,N-dimethyltryptamine (DMT)

BIDS conversion of the BrainVision recordings of the Zenodo record "Multimodal brain, autonomic and phenomenological data for the acute effects of N,N-dimethyltryptamine (DMT)" (D'Amelio et al.), version 1.1.0: scalp EEG, EOG, ECG, respiration belt and electrodermal activity recorded together in 19 healthy adults during two sessions of inhaled freebase DMT.

## Source

- Converted version: Zenodo record 23111171, version 1.1.0 (published 2026-10-02), https://doi.org/10.5281/zenodo.23111171. All-versions (concept) DOI, for reference only: 10.5281/zenodo.19893950.
- Licence: CC BY 4.0, as stated on the Zenodo record; this copy is released under the same licence (`License`: CC-BY-4.0).
- Associated article: D'Amelio, T. A. et al. *Multimodal autonomic arousal tracks dose-dependent affective dynamics during the acute effects of DMT* (submitted), which analyses the ECG, respiration and electrodermal channels. The EEG is analysed in Lewis-Healey, E. et al. (2025), *Journal of Cognitive Neuroscience*, doi:10.1162/jocn.a.2423.
- Analysis code of the authors: https://github.com/tomdamelio/dmt-emotions

## Study design (from the source record)

Within-participant design: each participant took part in two sessions, at least 14 days apart. Each session began with a 10-minute eyes-closed resting-state baseline, followed by a single inhalation of 20 mg or 40 mg freebase DMT and 20 minutes of recording. The dose order was counterbalanced across participants. Recordings used a Brain Products BrainAmp ExG MR amplifier and BrainVision Recorder.

## What is in this dataset

- 19 participants, `sub-01` to `sub-20` (there is no `sub-14`: the source states that the identifier S14 was reserved during enrolment but never used).
- 2 sessions per participant (`ses-01`, `ses-02`, in order of administration) and 2 recordings per session: `task-rest` (eyes-closed resting baseline) and `task-dmt` (post-inhalation block). 76 BrainVision recordings in all, 250 Hz, 36 channels each, 20.46 h in total.
- Mapping from the source folders of `original.zip`: `Reposo_1` -> `ses-01` `task-rest`, `DMT_1` -> `ses-01` `task-dmt`, `Reposo_2` -> `ses-02` `task-rest`, `DMT_2` -> `ses-02` `task-dmt`; source subject `S<NN>` -> `sub-<NN>`.
- Channels (`*_channels.tsv`): 28 scalp EEG channels (10-20 names, µV); `Eog` (channel 29, an unconnected auxiliary input that the authors did not use; type MISC); `Ekg1`, `Ekg2` (cardiac reference) and `ECG` (modified lead II), type ECG; `R_EYE`, `L_EYE` (EOG); `RESP` (thoracic respiration belt) and `GSR` (finger electrodermal activity), type MISC.
- `participants.tsv` is the participants table of the source record unchanged: dose given in each session, the dose each participant guessed, and whether each participant's ECG, EDA, respiration and TET data were included in the authors' analyses. It holds no age or sex.
- EEG reference electrode: not stated in the source record (`EEGReference` says so).

## Conversion

- The 76 recordings were read from `original/physiology/` of `original.zip` (version 1.1.0) and written with MNE-BIDS (pybv), which stores samples as 32-bit floats instead of the source's 16-bit integers. On 2026-12-05 every recording was compared with its source file: all samples are the same physical values (µV for the electrode channels, the source units for `RESP` and `GSR`).
- Units as stored. Electrode channels: µV. `RESP` and `GSR`: the stored numbers are the source values in the source header units, ARU (arbitrary respiration units) and µS; because BIDS has no unit for ARU, `units` is `n/a` and the description column names the source unit. `Eog` is stored in volts (`units` V). In the six session-1 recordings of `sub-01`, `sub-02` and `sub-03`, the source header labels channels 35 and 36 `36` and `37` with unit µV; they are named `RESP` and `GSR` here following the channel layout of the source README, and are stored in volts (`units` V). The authors excluded the physiology of these three participants from their analyses.
- Filter settings in `*_channels.tsv` are those of each source header's amplifier table: a 10 s time constant (0.0159 Hz) and a 1000 Hz high cutoff for the electrode channels, DC and 1000 Hz for `RESP` and `GSR` (in the six session-1 recordings of `sub-01` to `sub-03`, channels 35 and 36 carry the 10 s setting of the electrode channels). The two source headers of `sub-06` and `sub-07` `ses-01` `task-rest` have no amplifier table, so their cutoffs are `n/a`.

## Markers, timestamps and acquisition dates

- In the source, every `.vmrk` file begins with a `New Segment` marker that carries the full acquisition date and time, and the `.vhdr` comment section holds the amplifier setup and an impedance table with a clock time. Six source recordings also contain a second `New Segment` marker with its own timestamp after a `Buffer Overflow` comment (three markers in one of them).
- In this conversion no acquisition date or clock time is kept. None of the 76 committed `.vmrk` files contains a `New Segment` marker or any date/time stamp (70 `.vmrk` files contain zero `Mk` markers; the 6 discontinuous recordings listed below carry only 14 untimed `Stimulus` (`S  1` / `S  2`) markers written by MNE-BIDS to mark segment boundaries and buffer overflows), the `.vhdr` comment section is empty across all 76 recordings, and `acq_time` in `*_scans.tsv` is `n/a` throughout.
- The six mid-recording segment starts and their `Buffer Overflow` comments are kept, without timestamps, in the `*_events.tsv` of those recordings (`sub-05` `ses-01` `task-dmt`, `sub-06` `ses-01` `task-rest`, `sub-07` `ses-01` `task-rest`, `sub-07` `ses-02` `task-dmt`, `sub-18` `ses-01` `task-rest`, `sub-20` `ses-02` `task-rest`). Data on either side of these boundaries are joined end to end, so these six recordings are marked `RecordingType` `discontinuous`. No other recording has an events file.

## Not included

From the Zenodo record, only the BrainVision recordings and the participants table were converted. Not included: the TET phenomenological reports (`original/reports/`, MATLAB files), the preprocessed ECG, EDA and respiration derivatives (`derivatives.zip`), the figure source data (`source_data.zip`), and the record's `CITATION.cff`, `CHANGELOG.md` and `sha256sums.txt`. They remain available from the Zenodo record.

## Ethics

The source record (`README.md`, §7) states: "Approval: Research Ethics Committee at Hospital General de Agudos José María Ramos Mejía, Buenos Aires, Argentina (code CE000005). Conducted in accordance with the Declaration of Helsinki. All participants provided written informed consent." This complete approval and informed-consent statement is recorded verbatim in `EthicsApprovals` of `dataset_description.json`.

## Citation

Please cite the dataset (https://doi.org/10.5281/zenodo.23111171) and the associated article, as asked in `HowToAcknowledge`.
