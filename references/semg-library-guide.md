# sEMG Library Guide

Use this reference to choose a library without re-litigating the same tradeoffs.

## Default Selection

| Need | Prefer | Why |
| --- | --- | --- |
| Standard research preprocessing | `pyemgpipeline` concepts | It is organized around common EMG steps: DC removal, bandpass, rectification, smoothing/envelope, and normalization. |
| Batch folder processing and feature tables | `EMGFlow` | It targets sEMG cleaning, batch workflows, and time/frequency feature extraction. |
| Feature engineering, classification, real-time style pipelines | `LibEMG` | It has broad myoelectric-control tooling: windowing, feature groups, datasets, classifiers, and evaluation. |
| Quick baseline or activation analysis | `NeuroKit2` | It is widely used for physiological signals and has concise EMG functions. |

## Authority and Sources

- `pyemgpipeline`: GitHub `aalhossary/pyemgpipeline`; JOSS paper DOI `10.21105/joss.04156`.
- `EMGFlow`: GitHub `WiIIson/EMGFlow-Python-Package`; JOSS paper DOI `10.21105/joss.07696`.
- `LibEMG`: GitHub `LibEMG/libemg`; documentation at `https://libemg.github.io/libemg/`.
- `NeuroKit2`: GitHub `neuropsychology/NeuroKit`; EMG documentation at `https://neuropsychology.github.io/NeuroKit/functions/emg.html`.

## License Notes

- `pyemgpipeline` and `EMGFlow` are GPL-licensed at the time this skill was written. Use them as installed dependencies or conceptual references. Do not copy their implementation source into user projects unless the user explicitly accepts GPL obligations.
- `LibEMG` is MIT-licensed at the time this skill was written and is easier to reuse in mixed projects.
- Always re-check package metadata before redistributing code or creating a release.

## Practical Defaults

For ordinary offline sEMG, start with:

- Bandpass: commonly around `20-450 Hz`, adjusted to acquisition hardware and study protocol.
- Line notch: `50 Hz` or `60 Hz` only when line noise is visible or specified.
- Rectification: full-wave absolute value after bandpass.
- Linear envelope: low-pass rectified signal, commonly around `3-10 Hz`, chosen for movement/task dynamics.
- Windowed features: record exact window length and overlap; common classification windows are often `100-250 ms`, but study context wins.

These are not universal rules. Match published protocol, acquisition hardware, and research question when they are known.

## When to Escalate

- HD-sEMG and motor-unit decomposition: consider `openhdemg` or a specialized HD-sEMG workflow.
- Respiratory EMG: consider `ReSurfEMG`.
- Real-time prosthetic control: start with `LibEMG`, then document latency and causal filtering choices.
