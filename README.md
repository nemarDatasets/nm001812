[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001812-blue)](https://doi.org/10.82901/nemar.nm001812)

# EEG data recorded during spoken and imagined speech interaction with a simulated robot

This BIDS dataset contains continuous scalp EEG recordings from **15 healthy adult participants** (`sub-01` through `sub-15`, **15 recordings**, **21.06 hours** total) recorded during spoken (overt) and imagined (silent) speech interaction with a simulated robot navigating a maze.

## Source and Associated Publication

- **Upstream Record**: Rekrut, M., & Mohamed Selim, A. *EEG data recorded during spoken and imagined speech interaction with a simulated robot*, Zenodo (`https://zenodo.org/records/15516012`, DOI: `10.5281/zenodo.15516012`, version `1`, `CC-BY-4.0`).
- **Associated Paper**: Rekrut, M., Selim, A. M., & Krüger, A. (2022). Improving Silent Speech BCI Training Procedures Through Transfer from Overt to Silent Speech. *2022 IEEE International Conference on Systems, Man, and Cybernetics (SMC)*, 2650–2656.
- **Included**: All 15 upstream `participant_*.fif` recordings converted to BrainVision BIDS (`sub-01`..`sub-15`, `task-spokenimaginedspeech`).
- **Omitted**: `all_participants.zip` (duplicate archive of `participant_1..15.fif`).

## Participants, Paradigm, and Event Coding

- **Participants**: 15 de-identified healthy adult volunteers (`sub-01` through `sub-15`); no personally identifying information is stored in `participants.tsv` or recording headers.
- **Task and Trials**: Participants controlled a simulated robot navigating a maze on a screen using five spoken (overt) and imagined (silent) speech commands: movement directions (`"left"`, `"right"`, `"up"`) and manipulation actions (`"pick"` for picking up screws, `"push"` for pushing boxes).
- **Event Codes**: No `*_events.tsv` tables are present in this BIDS release; the converted BrainVision `.vmrk` files contain header/segment markers only and do not carry per-trial stimulus/command event annotations. Researchers requiring event timestamps should consult the upstream Zenodo `.fif` annotations (`10.5281/zenodo.15516012`).

## EEG Equipment and Recording Parameters

- **Channels**: **67 channels** per recording (**64 EEG** channels arranged according to the extended 10/20 system plus **3 MISC** auxiliary channels), documented in `*_channels.tsv` and `*_eeg.json`.
- **Sampling Rate and Format**: Continuous EEG sampled at **500.0 Hz**, stored in BrainVision format (`.vhdr`, `.vmrk`, `.eeg`), totaling **21.06 hours** across the 15 participants.

## Ethics Approval

The study was approved by the ethical review board of the Faculty of Mathematics and Computer Science at Saarland University (Source: `https://doi.org/10.5281/zenodo.15516012`).

## License

Released under **CC-BY-4.0** (see `LICENSE` and `dataset_description.json`), matching the upstream Zenodo record.

## File Layout

- `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `README.md`, `LICENSE`: BIDS root metadata and official CC-BY-4.0 license text.
- `sub-01/`..`sub-15/`: Per-subject `sub-*_scans.tsv` (acquisition dates scrubbed to `n/a`) and `eeg/` subdirectories containing `*_task-spokenimaginedspeech_eeg.{vhdr,vmrk,eeg,json}` and `*_channels.tsv`.
- `derivatives/neuralreport/`: Quality-control report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
