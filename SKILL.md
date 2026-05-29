---
name: semg-processing
description: Use when working with surface EMG, sEMG, electromyography, EMG preprocessing, batch CSV or Excel EMG analysis, MVC/MVIC normalization, linear envelopes, EMG feature extraction, EMG classification, beginner EMG workflows, 小白流程, 第一次处理肌电, or Python libraries such as pyemgpipeline, EMGFlow, LibEMG, or NeuroKit2.
---

# sEMG Processing

## Overview

Use this skill to plan, implement, or review reproducible surface EMG processing for research-style batch datasets. Prefer documented library calls and small original glue code; do not copy third-party GPL source into the user's files or this skill.

For beginner requests such as "小白流程", "第一次处理 sEMG", or "不知道从哪开始", read [references/beginner-workflow.md](references/beginner-workflow.md) first and explain the workflow in plain language before choosing code or libraries.

## Intake

Before processing, establish these facts from files or ask the user if missing:

- `sampling_rate` in Hz.
- EMG channel columns and any non-EMG metadata columns.
- Signal unit (`V`, `mV`, `uV`, or ADC counts) and whether conversion is needed.
- Trial/task event columns or separate annotation files.
- Whether MVC/MVIC trials exist, and how they map to muscles/channels.
- Target output: cleaned signal, envelope, feature table, classification dataset, or all of them.

If sampling rate or channel mapping cannot be inferred, stop and ask. Do not invent filter cutoffs or units.

## Default Workflow

Use this sequence for generic CSV/Excel multi-channel sEMG:

1. Preserve raw data and record parameters in `processing_params.json`.
2. Run raw QC: missing values, saturated samples, flat channels, obvious drift, line noise, and channel outliers.
3. Preprocess: remove DC, bandpass EMG, optionally notch line noise, full-wave rectify, low-pass for linear envelope.
4. Normalize only when a valid MVC/MVIC denominator is available; otherwise label outputs as unnormalized.
5. Extract windowed features when needed, recording window length, overlap, feature set, and label source.
6. Export `processed_signals.csv`, `emg_envelope.csv`, `emg_features.csv`, `qc_summary.csv`, and `processing_params.json` when those artifacts are requested.

Use [references/semg-qc-checklist.md](references/semg-qc-checklist.md) before trusting outputs.

## Library Choice

- Use `pyemgpipeline` as the conceptual reference for standard offline preprocessing: DC removal, filtering, rectification, linear envelope, and normalization.
- Use `EMGFlow` when the task is batch cleaning and feature extraction across folders or many CSV files.
- Use `LibEMG` when the task involves feature engineering, windows, labels, classifiers, offline evaluation, or real-time myoelectric-control style workflows.
- Use `NeuroKit2` for quick baseline cleaning, amplitude, activation, and event/interval analysis when a lightweight general physiology toolkit is enough.

Read [references/semg-library-guide.md](references/semg-library-guide.md) before choosing a library for a new workflow.

## Implementation Templates

Use [references/semg-processing-recipes.md](references/semg-processing-recipes.md) for original lightweight Python patterns:

- CSV intake and channel selection.
- SciPy bandpass, optional notch, rectification, and envelope extraction.
- MVC/MVIC normalization.
- EMGFlow and LibEMG calling skeletons.

Adapt templates to the user's file layout instead of forcing a fixed schema.

## Guardrails

- Keep raw and processed data separate.
- Prefer zero-phase filtering (`sosfiltfilt` or equivalent) for offline analysis; document if causal filtering is required.
- Set line-noise notch to the local acquisition context (`50 Hz` or `60 Hz`) and avoid notch filtering unless inspection supports it.
- Avoid comparing amplitudes across subjects without normalization or a stated reason.
- Report all filter cutoffs, order, window size, overlap, normalization denominator, and excluded channels/trials.
- For HD-sEMG, respiratory EMG, or invasive EMG, treat this skill as a starting point only and switch to domain-specific tools when available.
