[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001350-blue)](https://doi.org/10.82901/nemar.nm001350)

# Finger Movement Recognition via High-Density Electromyography of Intrinsic and Extrinsic Hand Muscles

## Dataset overview

Synchronized high-density surface electromyography (`HD-sEMG`), forearm `MYO` armband sEMG, and `CyberGlove II` finger-joint kinematic recordings (`DatasetType: "derivative"`, 24-bit BDF `*_emg.bdf` at `2048.0 Hz`, `91` channels = `73` `EMG` in `uV` + `18` `MISC` in `deg`) from all `20` able-bodied participants (`sub-01..sub-20`, `240` recordings) performing `12` single- and multi-finger movements (`acq-g01..acq-g12` under `task-fingermovements`) across `3` arm postures (`P01..P03`) and `2` tracking paces (`slow`, `fast`) at Southeast University:

- Upstream Figshare deposit creators (`dataset_description.json` `Authors`): Xuhui Hu and Jianzhi Wang, https://doi.org/10.6084/m9.figshare.c.5670433.v1 (`CC-BY-4.0`, `Version: "1"`, full 20-subject Figshare Collection `5670433`)
- Companion *Scientific Data* article authors: Xuhui Hu, Aiguo Song, Jianzhi Wang, Hong Zeng, & Wentao Wei (2022), *Scientific Data* 9:373, https://doi.org/10.1038/s41597-022-01484-2

Total duration across all 240 BDF recordings is `12.00 hours` (`12.000000 h`, `180.0 s` per recording) measured from the headers.

## Channel groups and unit calibration (Table 1 of Hu et al., 2022)

Each `368,640 x 91` upstream `Data` matrix (`3` posture sessions x `6` 10-second trials at `2048 Hz`) contains four synchronized streams:

1. `HDEMG01..HDEMG65` (`EMG`, `uV`): 64-channel `5 x 13` dorsal-hand `OT Bioelettronica Sessantaquattro` monopolar HD-sEMG grid (plus 1 interpolated corner spot), filtered `10–500 Hz` (zero-phase 3rd-order Butterworth) and stored in `mV` (`Data_1 x 0.000286 mV`), converted `x 1000` to `uV`.
2. `GLOVE01..GLOVE15` (`MISC`, `deg`): 15 `CyberGlove II` finger joint angles in degrees.
3. `MYOEMG01..MYOEMG08` (`EMG`, `uV`): 8-channel `Thalmic Labs MYO` right-forearm dry-electrode sEMG armband, calibrated from signed 8-bit counts via `Data_2 x 0.04 mV = Data_2 x 40.0 uV` per Table 1 Step 3.
4. `EULER01..EULER03` (`MISC`, `deg`): 3 forearm IMU posture Euler angles in degrees.

## Participant count and omitted files (`sourcedata/README`)

All 20 able-bodied adult participants (S01..S20) enrolled under Ethics Committee of Jiangsu Province Hospital approval 2020-SR-362 in Hu et al. (2022, Scientific Data 10.1038/s41597-022-01484-2) and distributed in Figshare Collection 5670433 are included one-to-one as sub-01..sub-20 (12 gesture recordings G01..G12 per subject = 240 BDF files). Setup photographs (`S01.png..S20.png`), glove `.cal` files, `Info.xls`, and `Code` scripts are omitted.

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data.

## Licence and ethics approvals

- Licence: `CC-BY-4.0` (matching DataCite `10.6084/m9.figshare.c.5670433.v1`).
- Ethics approval (from Hu et al., 2022, https://doi.org/10.1038/s41597-022-01484-2, Methods -> Participants, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "Each participant read and signed an informed consent form before proceeding with the experiments. The experimental protocol was approved by the Ethics Committee of Jiangsu Province Hospital (2020-SR-362)."
