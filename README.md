[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001226-blue)](https://doi.org/10.82901/nemar.nm001226)

# Replication data for: The role of ongoing oscillation in pain perception: Absence of modulation by cognitive load

## What this dataset is

BIDS (raw) EEG dataset: **Replication data for: The role of ongoing oscillation in pain perception: Absence of modulation by cognitive load**, converted from Harvard Dataverse deposit https://doi.org/10.7910/DVN/YNRKQH (**Version 3.0**, released `2023-01-25`, 109 upstream files).

This BIDS dataset contains **96 raw BioSemi BDF recordings** (**30.964444 h** / 111,472 s total measured from BDF headers) from **24 participants** (`sub-01`..`sub-24`, corresponding to upstream `S1`..`S24`).

*Upstream Dataverse Version 3.0 record summary (note: the upstream Dataverse archive bundles both these raw BDF recordings and companion analysis/stimulus files; the companion scripts and tables listed under "What was left out" are omitted from this BIDS raw deposit):*
> "Raw data files for the Registered Report (CORTEX-D-22-00215R1) as well as necessary pipelines to replicate the pre-processing of the data (Letswave files, a MATLAB extension) and analysis of the data (R scripts). We also added a pdf illustrating the necessary steps for data pre-processing."

## Participant count and demographics

Per the associated Registered Report (Leu et al., *Cortex* 168 (2023) 114-129, https://doi.org/10.1016/j.cortex.2023.08.005, Section 2.1):
- **25** healthy right-handed participants (aged 18-35 years) were recruited; **1 participant had to be removed from the data set due to artifacted EEG signals** and is **not present in the upstream Dataverse Version 3.0 record**.
- The **24 released participants** (`n = 24`, upstream `S1`..`S24` mapped to `sub-01`..`sub-24`) were `23 ± 3.4` (mean ± sd) years old and `7` participants were male. Individual per-subject age and sex are not itemized in Dataverse Version 3.0, so `participants.tsv` lists subject labels only.

## Tasks and experimental conditions

Each participant completed 4 recordings (`thermobase`, `thermodistr`, `vibrobase`, `vibrodistr`) derived directly from upstream folder names (`thermo base`, `thermo distr`, `vibro base`, `vibro distr`). Per *Cortex* 168 (2023) Sections 2.2-2.5, each block comprised **10 sustained periodic 75-s trials at 0.2 Hz** (`15` sinusoidal `5-s` cycles/trial):

- `thermobase`: Thermonociceptive stimulation (`TCS II` thermal cutaneous stimulator, `35-50 °C` sinusoidal at `0.2 Hz` on the right volar forearm) under **baseline** condition (no specific cognitive task).
- `thermodistr`: Thermonociceptive stimulation (`TCS II`, `35-50 °C` sinusoidal at `0.2 Hz`) under **distraction** condition (continuous serial subtraction of `7` from random 3-digit numbers `100-999`).
- `vibrobase`: Vibrotactile non-nociceptive stimulation (`Haptuator` `251 Hz` carrier amplitude-modulated at `0.2 Hz` between right index finger and thumb) under **baseline** condition.
- `vibrodistr`: Vibrotactile non-nociceptive stimulation (`Haptuator`, `0.2 Hz`) under **distraction** condition.

## Recording hardware, sampling frequencies, channels, and events

- **Acquisition system**: BioSemi ActiView (`73` channels in every `.bdf`: `64` scalp 10-10 `EEG` electrodes + `8` external `EXG1`..`EXG8` inputs + `1` `Status` `TRIG` channel).
- **Sampling frequency**: **`1024.0 Hz`** across **`92` recordings (`sub-01`..`sub-23`)**, and **`8192.0 Hz`** across **`4` recordings (`sub-24`)** (`RecordingDuration` preserved per file from BDF headers).
- **External `EXG` channel typing**: Paper Section 2.7 states that eye movements were recorded using two additional electrodes (one on a zygomatic process, one between the eyebrows), without naming BioSemi port indices. Upstream Letswave script `1 batch_processing_toICA.lw_script` (`FLW_selection`) selects **`EXG2`** and **`EXG4`** alongside the `64` scalp electrodes prior to ocular ICA (`FLW_compute_ICA_merged`) and omits `EXG1, EXG3, EXG5..EXG8`. Accordingly, every `*_channels.tsv` and `*_eeg.json` types **`EXG2` and `EXG4` as `EOG` (`EOGChannelCount: 2`)** and **`EXG1, EXG3, EXG5..EXG8` as `MISC` (`MiscChannelCount: 6`)**, with `EEGChannelCount: 64` and `TriggerChannelCount: 1`.
- **Events (`*_events.tsv`, 959 total edges across 96 files)**: Extracted directly from the BioSemi `Status` channel (`16-bit` masked transitions via `mne.find_events(..., uint_cast=True)`). Observed trigger codes across all 96 recordings are `65531 (40x), 65533 (480x), 65534 (439x)`. Hardware trigger integer definitions are marked `'not documented upstream'` in `events.json` because neither `SSEP_Attention_VAS.m` nor the publication specifies the numeric Status channel codes.

## What was converted

- All `96` BioSemi `.bdf` recordings from Dataverse Version `3.0` (`4` conditions × `S1`..`S24`), converted from upstream recordings with only BDF header `patient` (`X X X X`), `recording` (`Startdate X X X X`), `startdate` (`01.01.85`), and `starttime` (`00.00.00`) anonymized.

## What was left out

The `13` non-BDF companion files in Harvard Dataverse `10.7910/DVN/YNRKQH` **Version 3.0** (`109` total files - `96` BDFs) are omitted from this BIDS raw deposit and remain available at the source DOI:
- **`7 .lw_script` Letswave MATLAB preprocessing scripts**: `1 batch_processing_toICA.lw_script`, `2 batch_processing_ICAcheck_toSNR.lw_script`, `2a batch_processing_alpha.lw_script`, `2b batch_processing_beta.lw_script`, `2c batch_processing_theta.lw_script`, `3 batch_processing_chunking.lw_script`, `4 batch_processing_for_ttest.lw_script`
- **`2 .Rmd` R Markdown analysis scripts**: `R_script_LMM.Rmd`, `power_calculation.Rmd`
- **`1 .m` MATLAB acquisition script**: `SSEP_Attention_VAS.m`
- **`1 .tab` behavioral rating table**: `IntensityRatings_removedOutlier.tab`
- **`1 .xlsx` arithmetic task table**: `arithmetic task results.xlsx`
- **`1 .pdf` preprocessing diagram**: `Supplementary Figure 1_processing pipeline.pdf`

## Citation and ethics

- **Source**: Leu, Chiara (2023). *Replication data for: The role of ongoing oscillation in pain perception: Absence of modulation by cognitive load*. Harvard Dataverse, **Version 3.0**. https://doi.org/10.7910/DVN/YNRKQH (License: `CC0-1.0`, retrieved `2026-12-06`).
- **Publication**: Leu, C., Courtin, A., Cussac, C., & Liberati, G. (2023). The role of ongoing oscillation in pain perception: Absence of modulation by a concomitant arithmetic task. *Cortex*, 168, 114-129. https://doi.org/10.1016/j.cortex.2023.08.005.
- **Ethics**: `The local Research Ethics Committee approved all experimental procedures (Commission d'Ethique Hospitalo-Facultaire Saint-Luc UCLouvain, B403201316436).`
  *(Verified verbatim against published Elsevier PDF `Cortex` 168 (2023), p. 115, Section 2.1, which uses ASCII apostrophe `'` in `d'Ethique`; the UCLouvain DIAL accepted manuscript `hdl:2078.1/283814` renders the same sentence with typographic apostrophe `’` U+2019 in `d’Ethique`.)*
