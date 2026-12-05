# Multimodal brain, autonomic and phenomenological data for the acute effects of N,N-dimethyltryptamine (DMT)

## What this dataset is

BIDS (raw) EEG dataset: Multimodal brain, autonomic and phenomenological data for the acute effects of N,N-dimethyltryptamine (DMT). This deposit contains 19 participant(s); 2 session label(s); 76 EEG recording(s); task(s): dmt, rest. Source record: https://zenodo.org/records/23111171.
This repository contains the raw and preprocessed multimodal brain (EEG, EOG), peripheral physiological (ECG, EDA, respiration), and phenomenological dataset acquired in the study described in:

> D'Amelio, T. A. et al. *Multimodal autonomic arousal tracks dose-dependent affective dynamics during the acute effects of DMT* (submitted).

> **Note on scope of analyses.** Although the article above analyses only the peripheral physiological signals (ECG, EDA, respiration) together with the phenomenological reports, the deposited recordings also include 28 scalp-EEG channels and 2 EOG channels acquired simultaneously from the same participants. The EEG component of this dataset is analysed in the companion publication Lewis-Healey et al. (2025, *Journal of Cognitive Neuroscience*; doi:10.1162/jocn.a.2423). Both papers draw on the same raw BrainVision recordings deposited here.

If you use these data, please cite both this dataset (DOI: 10.5281/zenodo.23111171) and the associated article.

---

## 1. Overview

A within-participant 2 × 2 study (N = 19) recorded brain activity (EEG, EOG), peripheral physiology (ECG, EDA, respiration), and time-resolved retrospective phenomenological reports from healthy adult volunteers across two semi-naturalistic sessions, each comprising a 10-minute eyes-closed Resting State (RS) baseline followed by a single inhalation of 20 mg or 40 mg of freebase DMT and 20 minutes of post-inhalation recording. Dose order was counterbalanced across participants. Phenomenological dynamics were captured using the Temporal Experience Tracing (TET) method, in which participants retrospectively traced the time course of 15 experiential dimensions on a continuous canvas after each block.

This dataset includes:

- **Raw recordings** (1.3 GB) — BrainVision-format multichannel recordings from a Brain Products BrainAmp ExG MR amplifier (sampling rate 250 Hz, 36 channels per recording: 28 scalp EEG, 2 EOG, 2 EKG cardiac-reference, 1 dedicated ECG, 1 auxiliary (unused), 1 respiration belt, 1 EDA/GSR), and MATLAB files with TET phenomenological time series (sampling rate 0.25 Hz). The full channel-to-modality mapping is in `channels.tsv`.
- **Preprocessed derivatives** (7.2 GB) — per-subject CSV time series of cleaned ECG, EDA (cvxEDA-decomposed), and respiratory signals, together with JSON sidecars containing peak indices, processing parameters, and quality metrics. Preprocessed EEG derivatives are **not** included in this deposit; the EEG preprocessing and analyses are documented in Lewis-Healey et al. (2025), and the raw EEG channels are available within the BrainVision files in `original/physiology/`.
- **Source data** — the numerical values behind every figure panel of the associated article (Supplementary Data 1), as an Excel workbook with one worksheet per panel and as one CSV per worksheet (`source_data.zip`).

Analysis code that reproduces the main and supplementary figures from the raw data is available at `https://github.com/tomdamelio/dmt-emotions`; the version that accompanies the article (v1.1.0) is archived at https://github.com/tomdamelio/dmt-emotions.

---

## 2. Repository layout

```
.
├── README.md                  ← this file
├── LICENSE                    ← CC-BY-4.0
├── CITATION.cff               ← citation metadata
├── dataset_description.json   ← BIDS-style dataset metadata
├── channels.tsv               ← channel-to-modality mapping for the BrainVision recordings
├── participants.tsv           ← per-subject metadata (dose order, modality inclusion)
├── CHANGELOG.md               ← deposit version history
├── sha256sums.txt             ← integrity checksums for the two zip files
├── original.zip               ← raw recordings (see §3)
├── source_data.zip            ← Supplementary Data 1 (Source_Data.xlsx + csv/)
└── derivatives.zip            ← preprocessed signals (see §4)
```

After unzipping, the directory layout is:

```
original/
├── physiology/
│   ├── DMT_1/                 ← Session 1, DMT acute-effects block
│   │   └── S{NN}/
│   │       ├── S{NN}_DMT_Session1_DMT.eeg
│   │       ├── S{NN}_DMT_Session1_DMT.vhdr   ← BrainVision header
│   │       └── S{NN}_DMT_Session1_DMT.vmrk   ← markers
│   ├── DMT_2/                 ← Session 2, DMT acute-effects block
│   ├── Reposo_1/              ← Session 1, Resting State (eyes closed) block
│   └── Reposo_2/              ← Session 2, Resting State block
└── reports/
    └── resampled/
        └── s{NN}_{block}_Session{N}_{state}.mat
            ← TET phenomenological traces, 15-column matrix
              (rows = time samples at 0.25 Hz; columns = TET dimensions)

derivatives/
└── preprocessing/
    └── phys/
        ├── ecg/
        │   ├── dmt_high/      ← 40-mg session: DMT and Resting State recordings
        │   └── dmt_low/       ← 20-mg session: DMT and Resting State recordings
        ├── eda/                (same two-folder layout)
        └── resp/               (same two-folder layout)
```

Files in `derivatives/preprocessing/phys/` follow the naming convention
`{subject}_{state}_session{N}_{dose}.csv` (and `_info.json` sidecar), where:

- `subject` ∈ {S01, …, S20} (S14 absent — see §5).
- `state` ∈ {`dmt`, `rs`}.
- `session` ∈ {1, 2} — session number, in order of administration.
- `dose` ∈ {`high`, `low`} — `high` = 40 mg freebase DMT, `low` = 20 mg.

Note that `session` and `dose` are independent: the dose-to-session assignment was counterbalanced across participants. The mapping is given in `participants.tsv` (columns `session1_dose_mg` and `session2_dose_mg`).

---

## 3. `original/` — raw recordings

### 3.1 Physiology (`original/physiology/`)

Continuous multichannel recordings from a Brain Products BrainAmp ExG MR amplifier at 250 Hz, stored in the BrainVision file triplet (`.eeg` binary + `.vhdr` text header + `.vmrk` text markers). Each subject has up to four recordings per modality:

- `DMT_1/` — Session 1, DMT acute-effects block (20 min post-inhalation).
- `DMT_2/` — Session 2, DMT acute-effects block.
- `Reposo_1/` — Session 1, eyes-closed Resting State (10 min, pre-inhalation).
- `Reposo_2/` — Session 2, eyes-closed Resting State.

The `_DMT_` and `_EC_` suffixes in some filenames are residual from internal naming conventions; the operative information is the parent folder.

**Channel layout (36 channels total, see `channels.tsv` for the canonical mapping):**

- **28 scalp EEG channels** (10–20 system: Fp1, Fp2, F3, F4, C3, C4, P3, P4, O1, O2, F7, F8, T7, T8, P7, P8, Fz, Cz, Pz, FC2, CP1, CP2, FC5, FC6, CP5, CP6, TP9, TP10).
- **1 auxiliary channel** (`Eog`, ch. 29; default BrainAmp label, electrode not connected — not used in any analysis).
- **2 EKG cardiac-reference channels** (`Ekg1`, `Ekg2`, ch. 30–31).
- **1 dedicated ECG channel** (`ECG`, ch. 32; modified lead II bipolar montage, electrodes below the clavicles) — primary cardiac signal used in the paper.
- **2 EOG channels** (`R_EYE`, `L_EYE`, ch. 33–34) for vertical/horizontal eye-movement artefact reference.
- **1 respiration channel** (`RESP`, ch. 35; thoracic effort belt at the level of maximal expansion).
- **1 electrodermal-activity channel** (`GSR`, ch. 36; finger electrodes).

The analyses reported in the associated paper (D'Amelio et al., 2026) use only the dedicated ECG (ch. 32), RESP (ch. 35), and GSR (ch. 36) channels. The 28 scalp EEG channels and the 2 EOG channels (R\_EYE, L\_EYE) are deposited here in full — they are analysed in the companion paper Lewis-Healey et al. (2025); reusers wishing to perform new EEG analyses can do so directly from `original/physiology/`. Channel names are also encoded in each `.vhdr` file.

Each `.vmrk` file contains a `New Segment` marker at the start of the recording with the recording timestamp in `YYYYMMDDHHMMSSXXXXXX` format. These timestamps are retained as standard practice in neuroscience open data; they do not directly identify any participant.

### 3.2 Reports (`original/reports/resampled/`)

MATLAB `.mat` files containing the phenomenological TET data. Each file holds a single variable, `dimensions`, of shape `(T, 15)`, where:

- `T` = 150 for Resting State files (10 min × 0.25 Hz).
- `T` = 300 for DMT files (20 min × 0.25 Hz).
- The 15 columns are the original TET dimensions (Spanish-language instrument); the affective subset analysed in the paper (Pleasantness, Unpleasantness, Emotional Intensity, Interoception, Bliss, Anxiety) corresponds to a fixed subset of these columns. The exact column-to-dimension mapping is documented in the analysis code (`src/preprocess_tet_data.py` in the analysis repository) and in the Supplementary Methods of Lewis-Healey et al. (2025, *Journal of Cognitive Neuroscience*), who used the same TET battery.

Filename convention: `s{NN}_{block}_Session{N}_{state}.mat`.

- `s{NN}` = lowercase subject code (S01 → s01, etc.).
- `block` ∈ {`DMT`, `RS`}.
- `Session{N}` = 1 or 2.
- `state` is a redundant tag matching `block`.

---

## 4. `derivatives/` — preprocessed signals

Outputs of the preprocessing pipeline implemented in `src/preprocess_phys.py` of the analysis repository. Briefly:

- **ECG**: cleaned with NeuroKit2's default pipeline (0.5 Hz high-pass Butterworth, 5th-order; 50 Hz powerline notch). R-peaks detected with the Pan–Tompkins algorithm; instantaneous heart rate (bpm) derived from inter-beat intervals via cubic interpolation back to 250 Hz.
- **EDA**: decomposed with `cvxEDA` (Greco et al., 2016) as implemented in BioSPPy. The phasic component is further deconvolved into sudomotor nerve activity (SMNA).
- **Respiration**: peak detection with the `Khodadad et al. (2018)` algorithm in NeuroKit2; respiratory volume per time (RVT) computed following Birn et al. (2006) as the product of respiratory amplitude and rate.

Each CSV contains a time column plus all NeuroKit2-derived signals (raw, cleaned, rate, quality, peak indicators, etc.). Each `_info.json` sidecar holds peak indices, the detection algorithm name, and any other parameters returned by NeuroKit2.

For the analyses reported in the paper, derivatives were further summarised within non-overlapping 30-s windows aligned to the inhalation onset (t₀); the analysis code performs this aggregation downstream.

---

## 5. Participants

Per-subject structural metadata is in `participants.tsv` (tab-separated). Columns:

| Column | Description |
|---|---|
| `participant_id` | `sub-NN` (corresponds to `S{NN}` in filenames; `sub-14` absent) |
| `session1_dose_mg` | Dose administered in session 1 (20 or 40 mg freebase DMT) |
| `session2_dose_mg` | Dose administered in session 2 |
| `included_ecg` | Whether the participant's ECG was included in the analyses (n = 11) |
| `included_eda` | Whether the participant's EDA was included (n = 11) |
| `included_resp` | Whether the participant's respiration was included (n = 12) |
| `included_tet` | Whether the participant's TET data was included (n = 18) |
| `session1_dose_guess_mg` | Dose the participant believed they had received in session 1 (20 or 40 mg), reported after both sessions were completed |
| `session2_dose_guess_mg` | Same, for session 2 |

### Demographics (group-level only)

Per-subject age is **not included** in this deposit or in the analysis repository. In a sample of N = 19, recruited from the relatively small Buenos Aires community of experienced DMT users, it would constitute a quasi-identifier. Per-subject self-reported sex and number of prior DMT occasions, which enter the analyses of the associated article, are available in the analysis repository (`metadata/participants_sex.tsv` and `metadata/prior_dmt_use_session1.tsv`). Group-level statistics are:

| Variable | Statistic |
|---|---|
| Sample size | N = 19 enrolled (sub-14 absent — see below) |
| Sex (self-reported) | 17 male, 2 female |
| Age (years) | M = 33.9, SD = 4.8 |
| Prior DMT exposure (occasions) | M = 4.6, SD = 5.5 (median 2, range 0–20) |

These same statistics are reported in the associated paper (Methods → Participants). Researchers requiring per-subject age for legitimate analytical reasons may contact the corresponding author; access will be granted subject to IRB approval at Hospital General de Agudos José María Ramos Mejía.

### Notes on subject IDs

- `sub-14` is **not present** in the dataset (the ID `S14` was reserved during enrollment but never used).
- `sub-01`, `sub-02`, `sub-03` were enrolled and have raw recordings, but their physiology was excluded from all three modality-level analyses due to missing or non-recoverable channels.
- `sub-12` lacks usable TET data.

---

## 6. Inclusion criteria and analyzed subsets

A participant was excluded from a given physiological modality if either of their two sessions contained data losses or non-recoverable artefacts (e.g., excessive movement, sensor disconnection, missing data files). No participant or session was excluded post hoc on the basis of statistical results. The final modality-specific subsets are encoded in `participants.tsv` (`included_*` columns) and were:

- ECG: n = 11 (S04, S06, S07, S08, S10, S11, S15, S16, S18, S19, S20)
- EDA: n = 11 (S04, S05, S06, S07, S09, S13, S16, S17, S18, S19, S20)
- Respiration: n = 12 (S04, S05, S06, S07, S09, S13, S15, S16, S17, S18, S19, S20)
- TET: n = 18 (all enrolled subjects except S12, S14)

The multivariate integration analyses (Physiological Arousal Index and CCA) were performed on the intersection of the three physiological subsets (n = 7: S04, S06, S07, S16, S18, S19, S20).

---

## 7. Recording protocol summary

- Sessions: 2 per participant, separated by ≥ 14 days.
- Each session: 10-min eyes-closed RS baseline → single prolonged inhalation of freebase DMT → 20 min of post-inhalation continuous recording.
- DMT dose: 20 mg or 40 mg freebase, in counterbalanced order across sessions.
- Auditory chimes were delivered every 2 min during recording as temporal anchors for the retrospective TET tracing.
- TET tracing was performed retrospectively after each block, at the participant's own pace, on a 2D canvas (Human Experience Dynamics Ltd. mobile application), separately for each of 15 predefined experiential dimensions translated into Spanish.
- Approval: Research Ethics Committee at Hospital General de Agudos José María Ramos Mejía, Buenos Aires, Argentina (code CE000005). Conducted in accordance with the Declaration of Helsinki. All participants provided written informed consent.

---

## 8. Reproducing the analyses

The analysis code is at `https://github.com/tomdamelio/dmt-emotions` (v1.1.0: https://github.com/tomdamelio/dmt-emotions). The pipeline expects a directory structure equivalent to this dataset; once unzipped, point the analysis configuration to the unzipped roots of `original/` and `derivatives/`.

The full pipeline is described in the analysis repository's README; `src/run_figures.py` regenerates Figures 1–5 and Supplementary Figures 1–7, and `src/make_source_data.py` regenerates the Source Data (Supplementary Data 1).

---

## 9. License

This dataset is released under the **Creative Commons Attribution 4.0 International (CC-BY-4.0)** license. You are free to share and adapt the data for any purpose, including commercial, provided you give appropriate credit by citing both the dataset DOI and the associated paper. Full license text is in `LICENSE`.

---

## 10. Contact

For questions about the dataset, please contact the corresponding author:

- **Tomás Ariel D'Amelio** — `dameliotomas@gmail.com`

## Citation and contact

Tomás Ariel D'Amelio, Tomás Gil Garbagnoli, Jerónimo Rodríguez Cuello, Evan Lewis-Healey, Carla Pallavicini, Federico Cavanna, Nicolás Marcelo Bruno, Laura Alethia De La Fuente, Stephanie Müller, Débora Copa, Tristan Bekinschtein, Diego Vidaurre, Enzo Tagliazucchi. "Multimodal brain, autonomic and phenomenological data for the acute effects of N,N-dimethyltryptamine (DMT)". https://zenodo.org/records/23111171. This deposit is a signal-identical BIDS conversion of that release.

## Conversion

Converted to BIDS EEG (`DatasetType`: `raw`) using MNE-BIDS without altering the underlying signal values. Sidecar sampling frequency: 250.0 Hz.

## Licence and ethics status (2026-12-04)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Research Ethics Committee at Hospital General de Agudos José María Ramos Mejía, Buenos Aires, Argentina (code CE000005). Conducted in accordance with the Declaration of Helsinki.

## At a glance

- 19 participant(s); 2 session(s); 76 EEG recording(s); task(s): dmt, rest; device (sidecar): Brain Products; sampling 250.0 Hz (conversion is signal-identical; details in Conversion above).

## Exact source version

Converted from Zenodo record 23111171, version 1.1.0 (DOI 10.5281/zenodo.23111171, https://zenodo.org/records/23111171). The all-versions (concept) DOI 10.5281/zenodo.19893950 is listed here only as a pointer to the other releases; the data in this deposit come from version 1.1.0.
