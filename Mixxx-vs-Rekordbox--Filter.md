# Rekordbox-Style Filter Measurement

> Draft — measured on 2026-08-26. This document describes an empirical model of
> the rekordbox CFX Filter. It does not claim to describe Pioneer's proprietary
> implementation.

## Why this filter is different from the standard Mixxx Filter

The most audible difference is what happens at the end stops.

<img width="1600" height="1200" alt="mixxx-vs-rekordbox-filter" src="https://github.com/user-attachments/assets/997d1052-d538-4cd2-8e3a-54a189276e1a" />


The standard Mixxx Filter uses a one-biquad low-pass/high-pass pair with a
default Butterworth Q of approximately 0.707. Its parameter range is 13 Hz to
22.05 kHz. Consequently, turning the knob fully left or right removes almost
the entire audible spectrum.

The measured rekordbox-style response behaves differently:

| Property | Mixxx standard Filter | Measured model |
|---|---:|---:|
| Filter structure | One biquad | One biquad |
| Default Q | 0.707 | 2.0 |
| Maximum LPF position | 13 Hz | approximately 100 Hz |
| Maximum HPF position | 22.05 kHz | approximately 7 kHz |
| LPF center-side behavior | Continuous to 22.05 kHz | Bypass zone near center |

This leaves audible bass at the maximum LPF position and audible treble at the
maximum HPF position. Q=2 also produces an approximately 6 dB resonance near
the biquad natural frequency. These two properties explain why the measured
filter sounds more pronounced around its cutoff while never becoming the same
near-total kill effect as the standard Mixxx Filter.

## Measurement files

- Input: `filter_measurement_white_noise_48k_stereo.wav`
  - 48 kHz, stereo, 24-bit PCM
  - 60 seconds
  - Full-band white noise; the two channels are identical
- Output: `rekordbox-filter-detailed.wav`
  - 44.1 kHz, stereo, 16-bit PCM
  - 291.373 seconds
  - Peak level: -1.5 dBFS
- MIDI generator

The source was played in a 64-beat auto loop at 108 BPM. The loop prevents the
one-minute source file from ending during the approximately 4.5-minute test.

## MIDI sweep

The virtual CoreMIDI source sent 7-bit CC values at every integer position.
Each position was held for one second, including a 0.2-second settling period.
The complete sweep was repeated twice.

For each pass:

1. Start at center, MIDI 64.
2. Measure LPF positions 63 through 0.
3. Return to center for two seconds.
4. Measure HPF positions 65 through 127.
5. Return to center for two seconds.

Command:

```sh
swift tools/rekordbox_filter_midi.swift sweep \
  --step 1 \
  --hold 1.0 \
  --settle 0.2 \
  --passes 2 \
  --log ../rekordbox-filter-detailed.csv
```

The audio recording started 4.85 seconds before the CSV measurement timeline.
This offset was determined from the four filter-to-center transitions and then
used for all analysis windows.

## Frequency-response extraction

Each usable analysis window was 0.72 seconds long and started shortly after the
CSV timestamp. Spectra were calculated with:

- 8,192-sample Hann windows
- 50% overlap
- logarithmically spaced frequency bands
- analysis range of approximately 25 Hz to 19 kHz

Unfiltered center sections from the same recording were combined into the
reference spectrum. Each filtered spectrum was divided by that reference,
which removes the white-noise spectrum, recording-chain response, and the
48-to-44.1 kHz playback resampling response.

The two passes agreed within the uncertainty expected from short white-noise
windows:

| Side | Median absolute pass difference | 90th percentile |
|---|---:|---:|
| LPF | 0.97 dB | 3.20 dB |
| HPF | 0.72 dB | 2.69 dB |

The largest uncertainty occurs at very low frequencies, where a one-second
hold contains relatively few waveform cycles.

## Filter-structure identification

To determine whether the measured response could be reproduced with existing
Mixxx DSP, each averaged response was fitted to the biquad transfer function
implemented by `EngineFilterBiquad1Low` and `EngineFilterBiquad1High`. This is
a reproduction model: it does not imply that rekordbox uses the same biquad,
coefficient calculation, or implementation internally. Frequencies below the
recording noise floor were excluded from the objective, and a robust loss was
used so that individual noisy spectral bands did not dominate the fit.

Two simple candidates were compared:

1. One low-pass or high-pass biquad.
2. Two identical cascaded biquads.

| Candidate | LPF median RMSE | HPF median RMSE |
|---|---:|---:|
| One biquad, fitted frequency and Q | 1.22 dB | 1.10 dB |
| Two identical biquads | 3.28 dB | 3.50 dB |

The one-biquad model is both simpler and substantially more accurate. The
fitted Q values over the useful measurement range cluster around 2:

- LPF median fitted Q: approximately 1.95
- HPF median fitted Q: approximately 2.03

For this biquad model, the magnitude at its natural frequency `f0` is `Q`.
Consequently, `Q=2` corresponds to `20 log10(2) = 6.02 dB`, matching the
approximately 6 dB resonant lift observed around the measured cutoff region.

Fixing Q at exactly 2.0 barely changes the result:

| Fixed-Q model | LPF median RMSE | HPF median RMSE |
|---|---:|---:|
| One biquad, Q=2 | 1.23 dB | 1.13 dB |

This supports a conventional one-biquad DSP implementation rather than a
high-order or table-driven filter.

## Knob-to-frequency model

The frequency values in this section are the biquad natural frequency `f0`,
not merely a measured -3 dB crossing. For Q greater than 0.707 these are not
interchangeable.

### LPF side

For the left half of the 7-bit control:

```text
p = MIDI / 64
f0 = min(12000, 100 + (22050 - 100) * p^2.75)
```

MIDI positions 59 through 64 are treated as bypass. MIDI 58 is the first
clearly active center-side LPF position and is approximately 12 kHz. This
corresponds to a short center dead zone of about 5–6 MIDI steps, or roughly
10–13 degrees on a 270-degree physical knob.

### HPF side

For the right half:

```text
p = (MIDI - 64) / 63
f0 = 13 + (7000 - 13) * p^3
```

There is no explicit HPF bypass threshold beyond MIDI 64. However, the cubic
curve remains below approximately 40 Hz for the first several positions, so it
forms an effective acoustic dead zone near center.

Selected fixed-Q fits:

| MIDI | LPF fitted f0 | MIDI | HPF fitted f0 |
|---:|---:|---:|---:|
| 0 | 102 Hz | 80 | 130 Hz |
| 8 | 167 Hz | 88 | 388 Hz |
| 16 | 574 Hz | 96 | 957 Hz |
| 24 | 1,587 Hz | 104 | 1,848 Hz |
| 32 | 3,431 Hz | 112 | 3,271 Hz |
| 40 | 6,171 Hz | 120 | 5,049 Hz |
| 48 | 9,552 Hz | 127 | 7,001 Hz |
| 58 | 12,150 Hz | | |

The compact production model has median response RMSE values of 1.28 dB for
LPF and 1.18 dB for HPF. This is close to the observed pass-to-pass variation.

## Proposed Mixxx implementation

The proposed effect therefore uses:

- one `EngineFilterBiquad1Low` and one `EngineFilterBiquad1High`
- Q=2 by default
- the two knob-to-frequency equations above
- an LPF bypass threshold at `59 / 64`
- normal Mixxx filter ramping when entering or leaving bypass

No 33-point frequency lookup table or high-order polynomial is required. The
frequency equations are independent of sample rate within the normal 44.1 kHz
and higher Mixxx operating range; only the bypass corner is tied to the
Nyquist frequency used by the existing Mixxx filter implementation.

## Limitations

- This is an empirical equivalent model, not a reverse-engineering claim about
  the internal rekordbox or Pioneer DSP implementation.
- Frequencies below approximately 30–40 Hz have higher uncertainty because of
  the one-second hold time.
- The LPF transition immediately next to center is best described as a bypass
  transition; fitting a resonant biquad there is poorly conditioned.
- Response above approximately 19–20 kHz is limited by the 44.1 kHz recording
  sample rate.
- Results should be checked against another rekordbox version or supported
  Pioneer controller before treating the numeric constants as universal.

## Reproduction checklist

1. Use the supplied full-band white-noise file.
2. Record at least 3 dB below clipping.
3. Run two complete 7-bit sweeps.
4. Preserve the CSV generated during the recording.
5. Determine the recording-to-CSV offset from center transitions.
6. Divide each measurement spectrum by unfiltered center spectra.
7. Fit the full response, not only a single cutoff crossing.
8. Report pass-to-pass error alongside model error.
