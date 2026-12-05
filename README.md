# Electron Spin Resonance: Landé g-factor of DPPH

Determination of the Landé g-factor of an unpaired electron in diphenyl picryl hydrazyl (DPPH) using an ESR spectrometer, with the data analysis in Python.

## Theory

A magnetic field splits the electron spin energy levels. Resonance occurs when the radio-frequency photon energy matches the splitting:

$$h\nu = g\mu_B H_0$$

The field at the centre of the Helmholtz coils (in gauss, with I in amperes and a in cm) is

$$H = \frac{32\pi n}{10\sqrt{125}\,a}I$$

and the resonance field is

$$H_0 = \frac{2\sqrt{2}\,H}{P}Q$$

where Q is half the separation between the resonance peaks and P is the maximum X deflection.

## Apparatus

ESR spectrometer (RF oscillator and sample probe), Helmholtz coils, power supply, oscilloscope and DPPH sample.

## Experimental parameters

| Parameter | Value |
|---|---|
| Oscillator frequency, ν | 13 MHz |
| Maximum X deflection, P | 7.6 cm |
| Coil radius, a | 7.7 cm |
| Turns per coil, n | 500 |
| Coil current, I | 100 to 306 mA |

## Results

![Graph of Q against 1/I](q_vs_inverse_current.png)

| Method | g-factor | Error from accepted value (2.0036) |
|---|---|---|
| Mean of nine readings | 1.78 | 11.2 % |
| Slope of Q against 1/I | 1.76 | 12.2 % |

The individual values range from 1.59 to 2.00 and vary systematically with current, instead of scattering randomly about the mean.

Possible sources of error are reading the peak positions and P on the oscilloscope screen, incomplete merging of the peaks with the phase shifter, and the accuracy of the current reading.

## Files

| File | Contents |
|---|---|
| `esr_data.csv` | Current and peak separation readings |
| `esr_analysis.py` | Calculation, line fit and graph |
| `esr_analysis.ipynb` | The same analysis as a notebook |
| `q_vs_inverse_current.png` | Graph produced by the analysis |
| `requirements.txt` | Python packages needed |

## Usage

```bash
pip install -r requirements.txt
python esr_analysis.py
```

Run it from the repository folder so that `esr_data.csv` is found.

## Author

**Shaun Shoby**
