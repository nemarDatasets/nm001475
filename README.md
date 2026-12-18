[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001475-blue)](https://doi.org/10.82901/nemar.nm001475)

# Datasets for: Shedding light on the frontal hemodynamics of spatial working memory using functional near-infrared spectroscopy

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1016%2Fj.neuropsychologia.2020.107570-blue)](https://doi.org/10.1016/j.neuropsychologia.2020.107570)

BIDS-NIRS (`DatasetType`: `raw`, BIDS `1.10.0`, SNIRF `1.1`, release version `1.0.2`) conversion of the open PsychArchives fNIRS dataset by Geißler, Domes, and Frings (2020). Please cite both the original PsychArchives dataset release (`10.23668/psycharchives.3133`) and the associated *Neuropsychologia* paper (`10.1016/j.neuropsychologia.2020.107570`).

## Citation and source

- **Dataset citation**: Geißler, Christoph; Domes, Gregor; Frings, Christian (2020). *Datasets for: Shedding light on the frontal hemodynamics of spatial working memory using functional near-infrared spectroscopy*. PsychArchives. https://doi.org/10.23668/psycharchives.3133 (`https://www.psycharchives.org/handle/20.500.12034/2749`).
- **Associated paper**: Geissler, C. F., Domes, G., & Frings, C. (2020). Shedding light on the frontal hemodynamics of spatial working memory using functional near-infrared spectroscopy. *Neuropsychologia*, 146, 107570. https://doi.org/10.1016/j.neuropsychologia.2020.107570
- **Authors' upstream analysis code (separate public record)**: PsychArchives `10.23668/psycharchives.3134` (https://doi.org/10.23668/psycharchives.3134 — E-Prime experiment, MATLAB NIRS Toolbox processing pipeline, and SPSS syntax).

## Licence and ethics

- **Licence**: `CC-BY-SA-4.0` (matching the Creative Commons Attribution-ShareAlike 4.0 International licence declared on PsychArchives record `10.23668/psycharchives.3133`).
- **Ethics approvals**: `"the local ethical review committee at the University of Trier evaluated and approved the study (Decision to motion 72/2018, December 11, 2018)"`, with written informed consent from all participants prior to examination (Geissler et al., 2020, *Neuropsychologia*, Methods, paragraph 19).

## Contents of this BIDS release (version `1.0.2`)

- **Participants and recordings**: `20` participants (`sub-01` through `sub-20` in `participants.tsv` and `20` `sub-*` directories), `1` continuous fNIRS recording per participant (`20` `sub-*/nirs/*_task-spatialnback_nirs.snirf` files), `47,352.41 s` (`13.15 h`) total header-verified recording duration. (In Geissler et al., 2020, `25` participants were tested behaviourally and `5` were excluded prior to fNIRS dataset release for chance-level 3-back performance, yielding the `20` fNIRS recordings in `n-Back Task Neuro Data.mat`.)
- **Subject-level BIDS files (`120` files across `20` subjects, `6` files per subject)**:
  - `20` `*_task-spatialnback_nirs.snirf`: SNIRF `1.1` containers storing unmodified raw continuous-wave (`CW`) light-intensity time series at `760` and `850` nm (`SNIRF dataType 1`), sampled at `7.8125` Hz (`0.128 s` step).
  - `20` `*_task-spatialnback_nirs.json`: acquisition metadata (`NIRx NIRSport` with `NIRScap`, `SamplingFrequency = 7.8125`, `NIRSSourceOptodeCount = 8`, `NIRSDetectorOptodeCount = 8`, `NIRSChannelCount = 36`, `RecordingDuration`, `NIRSPlacementScheme` over middle frontal gyrus relative to 10-10 positions `AF3`, `AF4`, `AF7`, `AF8`, `F3`, `F4`, and `FactsProvenance`).
  - `20` `*_task-spatialnback_channels.tsv`: `36` `NIRSCWAMPLITUDE` channels per run (`720` channel rows across all `20` runs: `18` source-detector pairs × `2` wavelengths `[760, 850]` nm; units `n/a` because upstream `nirs.core.Data` stores dimensionless raw intensity without physical unit labels).
  - `20` `*_task-spatialnback_events.tsv`: `57,945` total events across `17` task stimulus/response categories (`1back_block`: 500 [25/run], `3back_block`: 500 [25/run], `rest`: 120 [6/run], `fixation`: 11,540, `target1`..`target4`: 2,900 each, `response1`: 2,504, `response2`: 2,534, `response3`: 2,542, `response4`: 2,485, `middle_key_pressed_yes`: 10,679, `middle_key_pressed_no`: 1,361, `response_correct`: 9,351, `response_false`: 1,618, `response_none`: 611).
  - `20` `*_optodes.tsv` and `20` `*_coordsystem.json`: `16` optodes per run (`Source-0001`..`Source-0008`, `Detector-0001`..`Detector-0008`) in millimetres (`NIRSCoordinateSystem: "Other"`, `NIRSCoordinateUnits: "mm"`), carrying the template probe layout from `probe.optodes` (`29.8–41.9 mm` source-detector distances, median `35.8 mm`, identically stored in SNIRF `probe/sourcePos3D` and `probe/detectorPos3D`).
- **Root metadata and QC summary**: `dataset_description.json`, `README`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-spatialnback_events.json`, and dataset-level QC summary files under `derivatives/neuralreport/` (`dataset_description.json`, `README.md`, `report.html`, `summary.json`). Total tracked repository files: `138`.

## Materials not included in this BIDS release

- **`code/` and external processing/QC scripts**: This repository does **not** include a `code/` directory, runnable fNIRS processing pipeline, conversion scripts, or standalone paper-matching/QC report files (such as `MATCH.md`). Readers looking for the original authors' MATLAB NIRS Toolbox processing script (`RenameStims`, optical density, and modified Beer-Lambert pipeline), E-Prime task scripts, and SPSS syntax can access them at the separate public PsychArchives record https://doi.org/10.23668/psycharchives.3134.
- **`sourcedata/` and unlinked upstream tables**: Raw upstream MATLAB `.mat` files (`n-Back Task Neuro Data.mat`) and the standalone behavioural summary files (`Behavioral Data n-Back Task.csv` and `Behavioral Data of n-Back Task.txt`, which list `25` behavioural subjects `SubjN 1–25` without a linkage key to the `20` released fNIRS objects) are not bundled here and remain openly accessible at https://doi.org/10.23668/psycharchives.3133.
- **Full text of the journal article and individual demographics**: Per-participant age/sex values are not present in the upstream `.mat` objects (`participants.tsv` therefore lists `participant_id` only; the paper reports group demographics of `N = 20`, mean age `22.1 ± 2.02` years, range `19–27` years). No copy of the journal article PDF is redistributed.

## Conversion and checks performed on this release (version `1.0.2`)

- **Signal-preserving conversion**: Each `nirs.core.Data` object in upstream `n-Back Task Neuro Data.mat` was converted to SNIRF `1.1` without filtering, resampling, cropping, or rescaling; local file-path strings in object descriptions were omitted for privacy hygiene. Stimulus channel labels follow the authors' `RenameStims` convention in `10.23668/psycharchives.3134` (each stimulus group also retains the initial `0.01 s` pre-task dummy marker present in the upstream objects).
- **BIDS and gate validation**: Verified on this revision (`1.0.2`) with `nemar dataset validate` / BIDS Validator `v3.0.2` (`0` errors across all `20` subjects and `138` tracked files), `nemar-digest gate` (`PASS`), and `nemar dataset license-check` (`compatible_share_alike` for `CC-BY-SA-4.0`).
- **Header, channel, optode, and SNIRF container checks**:
  - All `20` `.snirf` recordings pass `nemar dataset screen --committed` (`clean`, `20/20` SNIRF files read completely, `0` identifier findings), open cleanly with `mne.io.read_raw_snirf` and `pysnirf2`, and match the upstream sample matrices, `0.128 s` (`7.8125 Hz`) time vectors, `36`-channel (`18` pairs × `760`/`850` nm) link tables, and `16`-optode `mm` coordinates identically across runs (`0` outlier layouts).
  - All `20` `*_nirs.json`, `*_channels.tsv`, `*_optodes.tsv`, `*_coordsystem.json`, and `*_events.tsv` sidecars were cross-checked against both the SNIRF headers (`47,352.41 s` = `13.15 h`, `720` total channel rows, `57,945` total event rows) and the published Methods of Geissler et al. (2020, `10.1016/j.neuropsychologia.2020.107570`: `NIRx NIRSport` `8×8` montage with `NIRScap`, `7.81 Hz`, `18` channels over middle frontal gyrus, `N = 20`, University of Trier ethics approval `72/2018`).
  - Dataset-level automated signal and metadata QC summary is committed under `derivatives/neuralreport/`.
