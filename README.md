# Voice Analysis — Age Group and Dataset Label Classification

An original audio ML experiment using Librosa log-Mel features, logistic regression and TensorFlow/Keras classifiers. The notebook explores seven age bins and a three-bin age model, along with a binary dataset label baseline and a Gradio inference UI.

## Setup
Original dataset layout: `audio pro/recordings/` and `speakers_all.csv`. Configure the data directory for your own lawfully obtained dataset. Audio clips and labels, generated cached features, `age3_model.keras` and `gender_baseline.pkl` are unavailable in this upload. Train only in an isolated environment and load only trusted model/pickle files.

The original split is row-based and stratifies on label; it is not a verified speaker-independent evaluation, so generalization and reported scores may be inflated. Predictions are experimental dataset-label estimates, not proof of a person's actual age or gender identity. Do not use for hiring, access decisions, profiling or other consequential purposes. Only process consenting recordings.

## Recovered source
- `audio.ipynb`: recovered from `audio.ipynb`; 29 original cells, 44 output objects removed; 0 safety stops inserted.

## Provenance and verification
Source supplied by Ahmad Atef Hasan Alomari as a historical Colab notebook. This archive contains the recovered source, not a reimplementation. Notebook output objects (including images, names, voice/audio payloads, HTML and session metadata) were removed for privacy. Any public Gradio sharing option was changed to `share=False`. Original files remain unchanged in the private Library.

Historical code may contain exploratory cells, old package versions, hard-coded Colab paths and dependency assumptions. This is a source archive, not a verified turnkey application. No original dataset/checkpoints are bundled. Source and archive integrity were checked; full training and inference were not rerun. Review every cell before running; do not run all cells blindly. Only publish code and assets for which you have the required rights.
