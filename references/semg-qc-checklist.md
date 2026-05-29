# sEMG QC Checklist

Use this checklist before accepting processed sEMG outputs.

## Before Processing

- Confirm sampling rate from metadata, acquisition software, or user statement.
- Confirm each EMG channel column and exclude metadata/event columns.
- Confirm units and whether ADC counts require conversion.
- Plot a short raw segment per channel.
- Check missing values and duplicated timestamps.
- Check flat channels, saturated samples, clipping, and abrupt dropouts.
- Inspect spectrum for line noise and unexpected high-frequency limits.
- Confirm trial boundaries, event labels, and subject/task IDs.

## Parameter Checks

- Bandpass high cutoff must be below Nyquist.
- Notch frequency must match acquisition region and be below Nyquist.
- Low-pass envelope cutoff must fit movement/task dynamics.
- Filter order and zero-phase/causal choice must be recorded.
- Edge handling must be considered for short trials.
- MVC/MVIC denominator must be positive, non-missing, and channel-matched.
- Window length and overlap must be explicit for all feature tables.

## After Processing

- Plot raw, filtered, rectified, and envelope signals for representative trials.
- Confirm filtering did not create obvious edge artifacts that dominate short trials.
- Confirm envelope timing aligns with task events.
- Verify normalized values are plausible; investigate extreme percent-MVC values.
- Confirm excluded channels/trials are listed in `qc_summary.csv`.
- Confirm `processing_params.json` contains all choices needed to reproduce the output.

## Minimum QC Summary Columns

Use or adapt these columns:

```text
file, subject_id, trial_id, channel, n_samples, missing_count,
flat_fraction, saturated_fraction, rms_raw, rms_filtered,
excluded, exclusion_reason
```

## Red Flags

- Unknown sampling rate.
- EMG columns inferred only from position without confirmation.
- Applying a `60 Hz` notch to data acquired in a `50 Hz` mains region, or the reverse.
- Comparing amplitudes across subjects without MVC/MVIC normalization or a clear caveat.
- Features exported without labels, window size, overlap, or split strategy.
