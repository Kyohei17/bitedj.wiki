# DJ Filter Measurement: rekordbox, Traktor, and Mixxx

This draft summarizes filter measurements made on 2026-08-26 and 2026-08-27. It describes observable audio behavior and fitted models; it does not claim to identify the proprietary internal implementations of rekordbox or Traktor.

## 1. Scope

The comparison covers five filters:

- Mixxx standard `Filter`
- rekordbox channel CFX `Filter`
- Traktor `Z` Mixer FX
- Traktor `Ladder` Mixer FX
- Mixxx `Moog Ladder 4 Filter` at its default resonance (`Resonance = 1`)

The rekordbox and Traktor curves were extracted from recordings of a common white-noise source while a virtual MIDI control swept through the filter range. Mixxx standard and Mixxx Moog curves were calculated from their source-code implementations.

## 2. Main frequency-response comparison

![Measured and modeled frequency-response comparison](https://github.com/user-attachments/assets/41bf1d1c-e259-4bda-b63d-bddeeb377df8)

| Filter | Approximate behavior | Resonance | Endpoint behavior |
|---|---|---:|---|
| Mixxx standard | One RBJ/fidlib-style biquad | Q = 0.707 | Approaches a near kill at the extremes |
| rekordbox | One resonant biquad is a good equivalent model | Q ≈ 2 | Leaves more bass at maximum LPF and more treble at maximum HPF |
| Traktor Z | Two low-resonance biquads / approximately four-pole response | Per-stage Q ≈ 0.57 | Retains a limited band at both extremes |
| Traktor Ladder | Ladder-like multi-pole response | Roughly +4 to +6 dB in measured LPF positions | Stronger and less biquad-like endpoint shaping |
| Mixxx Moog Ladder 4 | Nonlinear four-stage ladder model | Adjustable; shown at default 1 | Depends strongly on cutoff mapping and resonance |

The important result is that these are not merely different cutoff-frequency ranges. Their slopes, resonance, and MIDI-to-frequency mappings also differ.


## 3. Measurement overview

A common 48 kHz stereo white-noise signal was played through each application while a virtual MIDI control moved the filter through repeatable stepped positions. Each stable interval was compared with the matching unfiltered source spectrum.

The analysis used windowed FFT measurements from 40 Hz to 19 kHz. Results from repeated passes and both channels were combined using robust averages to reduce the variance inherent in white-noise measurements. The Mixxx curves were calculated from the corresponding source-code implementations instead of being recorded through the application.

## 4. rekordbox Filter

### Fitted response model

The averaged spectra were compared with digital biquad transfer functions. This is an equivalent-output model fitted to the measurements, not evidence that rekordbox uses Mixxx code or the same internal algorithm.

| Candidate model | LPF RMSE | HPF RMSE |
|---|---:|---:|
| One biquad, fitted Q per position | 1.22 dB | 1.10 dB |
| Two identical biquads | 3.28 dB | 3.50 dB |
| One biquad, fixed Q = 2 | 1.23 dB | 1.13 dB |

The fitted median Q values were approximately 1.95 for LPF and 2.03 for HPF. A fixed Q of 2 therefore gives a compact model with almost no loss of fit quality. Its resonance peak is approximately:

```text
20 log10(Q) = 20 log10(2) = +6.02 dB
```

### Cutoff movement model

For MIDI values below the center:

```text
p = MIDI / 64
f0 = min(12000, 100 + (22050 - 100) * p^2.75)
```

MIDI positions 59 through 64 are treated as the LPF bypass zone in the current BiteDJ model.

For MIDI values above the center:

```text
p = (MIDI - 64) / 63
f0 = 13 + (7000 - 13) * p^3
```

This gives an LPF endpoint near 100 Hz and an HPF endpoint near 7 kHz. The remaining audio at the endpoints is therefore expected and differs from the near-kill behavior of the Mixxx standard filter.

### BiteDJ implementation choice

The BiteDJ implementation uses one low-pass or high-pass biquad with Q = 2 and the fitted control curves above. This reproduces the primary measured characteristics with a small, sample-rate-independent parameterization rather than a table of measured coefficients.

## 5. Traktor Z

Traktor Z is substantially steeper and less resonant than the rekordbox Filter.

| Candidate model | LPF RMSE | HPF RMSE |
|---|---:|---:|
| One biquad | 3.20 dB | 2.96 dB |
| Two identical biquads | 1.07 dB | 0.75 dB |

The two-stage equivalent fit gives a per-stage Q near 0.57. This describes a smooth, approximately four-pole response without the +6 dB rekordbox-style peak.

Representative fitted cutoff points are:

| MIDI | LPF cutoff |
|---:|---:|
| 0 | 103 Hz |
| 8 | 195 Hz |
| 16 | 388 Hz |
| 24 | 743 Hz |
| 32 | 1.46 kHz |
| 40 | 2.83 kHz |
| 48 | 5.49 kHz |
| 56 | 10.48 kHz |
| 60–64 | bypass |

| MIDI | HPF cutoff |
|---:|---:|
| 64 | bypass |
| 68 | 22 Hz |
| 72 | 72 Hz |
| 80 | 133 Hz |
| 88 | 249 Hz |
| 96 | 472 Hz |
| 104 | 847 Hz |
| 112 | 1.61 kHz |
| 120 | 2.95 kHz |
| 127 | 4.99 kHz |

These values are representative fitted nodes used for visualization, not proof of Traktor's internal lookup table.

## 6. Traktor Ladder

Traktor Ladder has a pronounced LPF resonance and a response shape that is not represented well by one or two identical RBJ biquads.

Measured LPF peak gain at selected positions:

| MIDI | Peak gain |
|---:|---:|
| 16 | +6.0 dB |
| 24 | +4.6 dB |
| 32 | +4.4 dB |
| 40 | +4.3 dB |

| Candidate model | LPF RMSE | HPF RMSE |
|---|---:|---:|
| One biquad | 3.72 dB | 2.47 dB |
| Two identical biquads | 3.27 dB | 2.71 dB |

The persistent error and the resonant multi-pole shape are consistent with a ladder-family design. They are not sufficient to identify the exact internal algorithm.

Representative cutoff estimates used for the MIDI plot are:

- LPF, MIDI 0–64: 42, 96, 204, 901, 3374, 6388, 11261, 21000, and 22050 Hz at the plotted nodes.
- HPF, MIDI 64–127: 13, 33, 35, 53, 119, 253, 1076, 4500, 8384, and 13748 Hz at the plotted nodes.

Near an endpoint, estimating a single “cutoff” becomes ambiguous when resonance, high filter order, and the finite 40 Hz–19 kHz analysis range interact. The full response curves should be preferred over a cutoff number alone.

## 7. Mixxx Moog Ladder 4

Mixxx already includes `Moog Ladder 4 Filter`. Source inspection shows that it is:

- an Antti Huovilainen-style digital Moog ladder model;
- built from four nonlinear first-order stages;
- using a tanh approximation and feedback resonance;
- processed with 2× oversampling;
- adjustable from resonance 0 to 4, with 4 near self-oscillation.

The red response in the main graph is calculated directly from the Mixxx engine equations at 44.1 kHz with the default resonance value of 1. It is therefore a code-derived model, not a recording.

Mixxx standard Filter and Mixxx Moog use the same linked logarithmic cutoff mapping from 13 Hz to 22.05 kHz. This is why their MIDI-to-cutoff traces overlap even though their frequency-response slopes and resonance differ.

At its default settings, Mixxx Moog does not reproduce the measured Traktor Ladder behavior:

- At the halfway point on the LPF side, Mixxx maps the cutoff to roughly 540 Hz, while the Traktor Ladder measurement places the transition several kilohertz higher.
- HPF movement and endpoint ranges also differ.
- The resonance profile is not the same across the sweep.

The existing Mixxx ladder engine is nevertheless the most relevant structural starting point for a Traktor-Ladder-like filter. Reproduction would require a custom cutoff mapping and a resonance curve fitted against the measurements, followed by a new audio comparison.

## 8. Conclusions

- rekordbox is represented well by a single Q = 2 biquad plus asymmetric LPF/HPF cutoff mappings. This supports the compact BiteDJ implementation.
- Traktor Z behaves more like a steep, low-resonance, two-stage filter than the rekordbox filter.
- Traktor Ladder shows a resonant multi-pole response and cannot be reduced cleanly to the rekordbox biquad model.
- Mixxx Moog Ladder 4 is algorithmically relevant to Traktor Ladder, but its default MIDI mapping and resonance do not match the measurement.
- The Traktor results broaden the comparison but do not invalidate the current rekordbox-style DSP choice in BiteDJ.



## 9. Limitations

- rekordbox and Traktor are treated as black boxes; fitted models describe output, not implementation.
- White-noise analysis has statistical variance, especially near deep attenuation and the measurement-band edges.
- MIDI/audio alignment error and smoothing can affect cutoff estimates close to a transition.
- The Mixxx curves are modeled from source code rather than recorded through the same audio path.
- Sample-rate-specific upper limits must be handled when converting the models to another runtime sample rate.
- Listening and null-style comparisons on the target BiteDJ hardware are still required.
