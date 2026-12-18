# signal-fft-matlab

## Goal

Simulate a **measurement chain** in MATLAB: a sensor produces a signal, and the chain applies a **distortion** to it (offset, gain, non-linearity). The goal is to **estimate** the distortion parameters, mainly through **FFT** analysis, then **correct** the signal to recover the original.

The reference signal lasts 1 s. It is made of a mean value plus a sum of harmonics:

s(t) = M + Σ Ai · sin(2π · Fi · t)

## Modelled distortions

| Choice | Distortion | Model (`deform_signal`) |
|---|---|---|
| 1 | Offset | `sd = s + P0` |
| 2 | Gain | `sd = P1 · s` |
| 3 | Gain then offset | `sd = P1 · s + P0` |
| 4 | Offset then gain | `sd = P1 · (s + P0)` |
| 5 | Exponential | `sd = P0 · exp(P1 · s)` |
| 6 | Logarithm | `sd = P0 + P1 · sign(s) · log(1 + \|s\|)` |

## Method

- **Offset**: the base signal is centred, so its 0 Hz bin is zero. After distortion, the real part of the 0 Hz bin (that is, the mean) gives P0 directly, sign included.
- **Gain**: +1 is added to the centred signal so that its DC component is known. The ratio of the 0 Hz bins (distorted / base) gives P1: its magnitude gives |P1| and its phase (0 or π) gives the sign.
- **Gain + offset, offset + gain**: the gain is measured on the dominant AC peak (f > 0 Hz), where the offset has no effect, using the same magnitude/phase rule. The offset is then derived from the DC component.
- **Exponential**: linearised with ln|sd| = ln|P0| + P1 · s.
  - Since the reference is centred, the mean gives ln|P0|.
  - The RMS value and the phase on the dominant harmonic, compared with the known reference (Ai, Fi), give P1.
- **Logarithm**: the logarithmic part is odd and the reference is antisymmetric over one second, so the mean of the distorted signal gives P0.
  - The sign of P1 is read from the phase of the dominant harmonic.
  - |P1| is the unique value for which the reconstructed signal matches the reference RMS. It is found with `fzero`.
- **Correction**: the inverse transform is applied with the estimated parameters.

The estimators never use the true parameters. For the exponential and logarithm cases, they do not use the base signal either, only its known characteristics (Ai, Fi). The estimators assume:
- integer, distinct frequencies Fi;
- frequencies strictly between 0 and fe/2;
- a duration of 1 s.

## Usage

Requires MATLAB **R2016b or later**. **No toolbox** is needed.

```matlab
demo
```

`demo.m` generates the signal and applies each of the 6 distortions, first with positive parameters, then with negative ones. For each case it estimates the parameters, corrects the signal and opens a three-part figure:
- base and distorted signals;
- spectra;
- correction.

A summary table of true and estimated parameters, with the reconstruction error, is printed in the console.

Each corrector can also be called on its own:

```matlab
[s_base, s_deforme, s_corrige, gain, offset] = correcteGAIN_OFFSET(2, [5 3 2], [4 6 7], 100, -4, -1.5);
```

| File | Role |
|---|---|
| `gene_signal.m` | Reference signal generation |
| `deform_signal.m` | The 6 distortions |
| `correcteOFFSET.m`, `correcteGAIN.m`, `correcteGAIN_OFFSET.m`, `correcteOFFSET_GAIN.m` | Estimation and correction of linear distortions |
| `correcteExponentielle.m`, `correcteLogarithmique.m` | Estimation and correction of non-linear distortions |
| `echelle_reference.m` | Signed scale factor relative to the reference (RMS and phase) |
| `trace_resultats.m` | Shared plots: spectra and correction |
| `demo.m` | Full demonstration without a GUI |
| `ihm_code.m` | App Designer interface (extracted code) |

## Images

These screenshots come from the original interface, before the fixes listed below.

- `images/spectre-fft.png`: FFT spectrum of the signal (dominant line at 4 Hz)
- `images/correction-gain.png`: gain correction, original signal (dashed blue) vs corrected signal (green)
- `images/rapport-analyse.png`: exported analysis report (original, distorted, spectrum, corrected)

## App Designer interface

`ihm_code.m` contains the code extracted from the App Designer application, aligned with the fixed functions. Run it with `ihm_code` (MATLAB R2019b or later for `tiledlayout` and `exportgraphics`, used by the PDF export). Decorative elements (images, sound) have been removed: only the plots, sliders, buttons and fields remain.

The .mlapp file is not published because it embeds copyrighted visuals; a cleaned-up version will be added.

The interface has 7 tabs:

| Tab | Content |
|---|---|
| **Accueil** (Home) | Project title and summary of the tabs |
| **Signal** | M, A1–A3, f1–f3 and fe sliders; plot of the reference signal |
| **Erreur** (Error) | Choice of distortion, linear (OFFSET, Gain, Gain + OFFSET, OFFSET + Gain) or non-linear (exponential, logarithmic), P0/P1 settings, plot of the original and distorted signals |
| **FFT** | Signal spectrum and fundamental frequency (dominant line above 0 Hz) |
| **Estimation** | Choice of corrector, spectra of the base and distorted signals, estimated P0 and P1 |
| **Correction** | Original and corrected signals |
| **Option** | Debug mode (extra figures: generated signal, distorted signal, f1, f2, f3 components), CSV export (time and distorted signal) and PDF export (A4 report with the four plots) |

**Differences between the original GUI and the fixed functions**, applied in `ihm_code.m`:

1. **Order of the non-linear parameters**: the Estimation tab called `correcteExponentielle(..., lambda, mu, ...)` and `correcteLogarithmique(..., lambda, mu, ...)`, while the Error tab passed `deform_signal(s, choix, mu, lambda)`. Both tabs now use `(P0, P1)` in the `deform_signal` order. The μ and λ sliders are renamed P0 and P1.
2. **Outputs of the non-linear correctors**: they return `[P0_estime, P1_estime]` instead of `[lambda, mu]`. The "OFFSET estimer" and "GAIN estimer" fields become "P0 estimé" and "P1 estimé" (for linear distortions, P0 is the offset and P1 the gain). The `double(real(lambda_m(1)))` workaround, which hid the complex values of the old logarithm, is removed.
3. **`spectre` function missing from the repository**: the FFT tab called `spectre(ax, s, fe)`. The computation is now built into `ihm_code.m`, with the spectrum normalised by N as in `trace_resultats.m`.
4. **Explicit errors**: the correctors now report a zero gain, a zero P0 (exponential) or a missing harmonic. The GUI catches these errors and shows them in a dialog box.
5. **Estimator assumptions**: the Fi frequencies are rounded to integers (sliders from 1 to 10 Hz); fe is rounded and limited to 25–200 Hz instead of 0–100 Hz (fe = 0 used to be replaced by 1). The default values are those of `demo.m` (M = 2, Ai = [5 3 2], Fi = [4 6 7], fe = 100) instead of zero.
6. **Labels**: "OSSFET" becomes "OFFSET" (buttons, slider and `switch` cases), and "Exporter un .cvs" becomes "Exporter un .csv".
7. **Miscellaneous**: the FFT was computed twice on every slider change; empty callbacks are removed; the class is renamed `ihm_code` to match the file name.

## Context

This project was carried out by a team of three as part of course unit ECUE 325 at EPISEN.

## Bugs fixed after submission

1. **Unsigned DC component**: `abs(fft(...))` lost the sign of the 0 Hz bin. An offset of −2 was measured as +2, and a gain of −3 as +3. The DC component is now read with `real(fft(...))`, that is, the mean.
2. **Gain sign**: now given by the phase of the bin ratio (0 or π).
3. **Exponential**:
   - the corrector assumed `exp(λ·s) + μ` while `deform_signal` applied `P0·exp(P1·s)`;
   - the estimation used the true value of λ.

   Both now share the same model, linearised through ln|sd|.
4. **Logarithm**:
   - `log(s)` of a centred signal produced complex values;
   - the corrector assumed a different model;
   - the correction used `sign(s_base)`, that is, the original signal.

   The model is replaced by an invertible symmetric logarithm shared by both functions, and the estimation no longer uses the base signal.
5. **"Original" plot**: it showed the uncentred signal, with mean M, instead of the base signal that was actually distorted and then corrected. The curves therefore looked offset even when the correction was perfect.
6. **Duplicated plotting code**: the plotting block, repeated in all six correctors, is now factored into `trace_resultats.m`.
7. **Robustness**:
   - a zero gain or a missing harmonic now raises an explicit error instead of producing `NaN`;
   - the non-linear distortion parameters are named P0/P1, as in `deform_signal`.
