# sEMG Processing Recipes

These are original lightweight templates. Adapt paths, channel names, and parameters to the dataset. Do not treat defaults as study-specific decisions.

## CSV Intake

```python
from pathlib import Path

import pandas as pd

path = Path("raw_emg.csv")
df = pd.read_csv(path)

sampling_rate = 1000  # Hz: replace with metadata or user-provided value
time_col = "time" if "time" in df.columns else None
emg_cols = [c for c in df.columns if c.startswith("emg_")]

if not emg_cols:
    raise ValueError("No EMG channels found. Set emg_cols explicitly.")

emg = df[emg_cols].astype(float)
```

## SciPy Offline Preprocessing

Use this when a project needs a transparent baseline without depending on a specialized EMG package.

```python
import json
from pathlib import Path

import numpy as np
import pandas as pd
from scipy.signal import butter, iirnotch, sosfiltfilt, tf2sos


def bandpass_emg(data, fs, low_hz=20.0, high_hz=450.0, order=4):
    nyq = fs / 2.0
    if not 0 < low_hz < high_hz < nyq:
        raise ValueError(f"Invalid bandpass for fs={fs}: {low_hz}-{high_hz} Hz")
    sos = butter(order, [low_hz / nyq, high_hz / nyq], btype="bandpass", output="sos")
    return pd.DataFrame(sosfiltfilt(sos, data, axis=0), index=data.index, columns=data.columns)


def notch(data, fs, line_hz=50.0, q=30.0):
    nyq = fs / 2.0
    if not 0 < line_hz < nyq:
        raise ValueError(f"Invalid notch frequency for fs={fs}: {line_hz} Hz")
    b, a = iirnotch(line_hz / nyq, q)
    sos = tf2sos(b, a)
    return pd.DataFrame(sosfiltfilt(sos, data, axis=0), index=data.index, columns=data.columns)


def linear_envelope(rectified, fs, cutoff_hz=6.0, order=4):
    nyq = fs / 2.0
    if not 0 < cutoff_hz < nyq:
        raise ValueError(f"Invalid envelope low-pass for fs={fs}: {cutoff_hz} Hz")
    sos = butter(order, cutoff_hz / nyq, btype="lowpass", output="sos")
    return pd.DataFrame(sosfiltfilt(sos, rectified, axis=0), index=rectified.index, columns=rectified.columns)


sampling_rate = 1000
emg_cols = ["emg_ta", "emg_gm"]
raw = pd.read_csv("raw_emg.csv")
emg = raw[emg_cols].astype(float)

dc_removed = emg - emg.mean(axis=0)
filtered = bandpass_emg(dc_removed, sampling_rate, low_hz=20, high_hz=450)
# filtered = notch(filtered, sampling_rate, line_hz=50)  # Enable only when justified.
rectified = filtered.abs()
envelope = linear_envelope(rectified, sampling_rate, cutoff_hz=6)

filtered.to_csv("processed_signals.csv", index=False)
envelope.to_csv("emg_envelope.csv", index=False)

params = {
    "sampling_rate_hz": sampling_rate,
    "emg_columns": emg_cols,
    "dc_removed": True,
    "bandpass_hz": [20, 450],
    "bandpass_order": 4,
    "notch_hz": None,
    "rectification": "full_wave_abs",
    "envelope_lowpass_hz": 6,
    "envelope_lowpass_order": 4,
}
Path("processing_params.json").write_text(json.dumps(params, indent=2), encoding="utf-8")
```

## MVC or MVIC Normalization

Normalize only when the denominator is valid for the same muscle/channel and acquisition setup.

```python
import pandas as pd

envelope = pd.read_csv("emg_envelope.csv")
mvc = pd.read_csv("mvc_envelope.csv")

emg_cols = list(envelope.columns)
denominator = mvc[emg_cols].quantile(0.95)

if (denominator <= 0).any() or denominator.isna().any():
    bad = denominator[denominator <= 0].index.tolist()
    raise ValueError(f"Invalid MVC denominator for channels: {bad}")

normalized_percent_mvc = envelope[emg_cols].divide(denominator, axis=1) * 100.0
normalized_percent_mvc.to_csv("emg_envelope_percent_mvc.csv", index=False)
```

## Simple Window Features

Use this for a transparent feature baseline before switching to EMGFlow or LibEMG.

```python
import numpy as np
import pandas as pd


def window_features(signal, fs, window_ms=200, overlap=0.5):
    n = int(round(fs * window_ms / 1000))
    step = max(1, int(round(n * (1 - overlap))))
    rows = []
    for start in range(0, len(signal) - n + 1, step):
        window = signal.iloc[start:start + n]
        row = {"start_sample": start, "end_sample": start + n}
        for col in signal.columns:
            x = window[col].to_numpy()
            row[f"{col}_mav"] = float(np.mean(np.abs(x)))
            row[f"{col}_rms"] = float(np.sqrt(np.mean(x ** 2)))
            row[f"{col}_wl"] = float(np.sum(np.abs(np.diff(x))))
        rows.append(row)
    return pd.DataFrame(rows)


filtered = pd.read_csv("processed_signals.csv")
features = window_features(filtered, fs=1000, window_ms=200, overlap=0.5)
features.to_csv("emg_features.csv", index=False)
```

## EMGFlow Skeleton

Use EMGFlow when the user has many files and wants package-supported cleaning/features. Check the current EMGFlow docs before finalizing exact function names.

```python
# Pseudocode skeleton: adapt to installed EMGFlow version and project layout.
# import EMGFlow

input_dir = "raw_emg_folder"
output_dir = "outputs/emgflow"
sampling_rate = 1000

# Typical shape:
# 1. Point EMGFlow at an input folder.
# 2. Configure cleaning/filtering parameters.
# 3. Export cleaned files and feature tables.
# 4. Store the exact EMGFlow version and parameter dictionary.
```

## LibEMG Skeleton

Use LibEMG when the output is a feature/classification pipeline rather than only envelopes.

```python
# Pseudocode skeleton: adapt to installed LibEMG version and data format.
# from libemg.feature_extractor import FeatureExtractor
# from libemg.data_handler import OfflineDataHandler

features = ["MAV", "RMS", "WL", "ZC", "SSC"]
window_ms = 200
overlap = 0.5

# Typical shape:
# 1. Load labeled EMG with OfflineDataHandler or a project-specific adapter.
# 2. Window the data with a documented window size and overlap.
# 3. Extract a named feature set.
# 4. Train/evaluate classifiers only after subject/trial splits are explicit.
```

## NeuroKit2 Baseline

Use NeuroKit2 for quick exploration or activation events.

```python
# import neurokit2 as nk
#
# signal = df["emg_ta"].to_numpy()
# cleaned = nk.emg_clean(signal, sampling_rate=1000)
# amplitude = nk.emg_amplitude(cleaned)
# onsets = nk.emg_activation(emg_amplitude=amplitude, sampling_rate=1000)
```
