# N2 CARS Spectrum Simulator

N2 CARS Spectrum Simulator is a small offline Windows application for calculating normalized theoretical vibrational CARS spectra of nitrogen. It is intended for forward simulation and teaching, not for fitting experimental spectra.

Author: **Jun-Jie Qiao** ([ORCID 0000-0001-8127-6452](https://orcid.org/0000-0001-8127-6452))

![N2 CARS Spectrum Simulator interface](native-app-preview.png)

The application accepts:

- rotational temperature, `Trot`;
- first-level vibrational temperature, `Tv01`;
- higher-level vibrational temperature, `Tv1v`;
- gas pressure;
- instrument resolution (FWHM);
- Raman-shift range and sampling interval.

The graphical version plots the calculated spectrum, and both the graphical and command-line versions export the numerical result as CSV or MAT.

The built-in starting values are `Trot = 300 K`, `Tv01 = 3000 K`, `Tv1v = 3000 K`, pressure `1 bar`, resolution FWHM `1 cm^-1`, Raman shift `2000–2500 cm^-1`, and sampling step `0.1 cm^-1`.

To inspect spectral details, drag a rectangle over the plot to zoom both axes. The mouse wheel zooms the horizontal Raman-shift axis around the pointer. Right-click, double-click, or press **Reset zoom** to restore the full view. Zooming changes only the display; CSV and MAT exports always contain the complete calculated range.

## Important distribution note

This repository distributes compiled applications, not source code. The software is **free of charge for non-commercial use only** and is source-unavailable; it is not open-source software. Commercial use requires prior written permission from the copyright holder. The compiled form is intentional because the numerical implementation is not part of the publication. See `LICENSE.txt` for the complete terms.

## Run on Windows

1. Download `N2-CARS-Spectrum-Simulator-win-x64.zip` from the [latest GitHub Release](https://github.com/qjunjie-spectra/n2-cars-spectrum-simulator/releases/latest) and extract it.
2. Verify it against `SHA256SUMS.txt`.
3. Double-click `N2-CARS-Spectrum-Simulator-Portable.exe`. No installation is required.

The GUI and CLI builds are native 64-bit Windows applications for Windows 10/11 and are approximately 50 KB each. They do not require MATLAB, MATLAB Runtime, Python, .NET 8, an administrator account, or a network connection. Their only dynamic dependencies are standard Windows system libraries.

The release is not code-signed, so Windows may display an **Unknown publisher** or SmartScreen warning. The SHA-256 checksum authenticates file integrity but does not replace a trusted digital signature.

## Command-line use

Run `N2-CARS-Spectrum-Simulator-CLI.exe --help` in Command Prompt or PowerShell to see all options. With no parameter options, the CLI uses the same defaults as the GUI and writes `n2_cars_spectrum.csv` in the current directory.

```powershell
.\N2-CARS-Spectrum-Simulator-CLI.exe `
  --trot 500 --tv01 4000 --tv1v 3500 `
  --pressure 1 --resolution 0.5 `
  --min-shift 2200 --max-shift 2400 --step 0.01 `
  --output spectrum.csv
```

Use a `.csv` or `.mat` output filename to select the export format. The CLI validates the same ranges and point-count limit as the GUI, prints a calculation summary, and returns a nonzero exit code if validation, calculation, or export fails.

## Output and scope

The displayed result is a normalized relative spectrum. It must not be interpreted as an absolute CARS intensity or an absolute number-density measurement. The model assumes isolated Raman resonances, a three-temperature rovibrational population model, a 532 nm pump/probe wavelength, and a pseudo-Voigt instrument response.

The full plot view uses a normalized Y-axis range of `0–1.1`, leaving visible headroom above a normalized peak of 1. **Reset zoom** restores this range.

The exported Raman-shift grid is recalculated from the requested minimum, maximum, and sampling step every time **Calculate spectrum** is pressed. Editing a field deliberately leaves the previous plot unchanged and marks it as stale until a new calculation is requested.

The minimum sampling step is `1e-5 cm^-1`. A maximum of 5,000,001 output points prevents accidental multi-gigabyte exports. When the requested step is far smaller than the instrument FWHM, the susceptibility and instrument convolution are evaluated on a resolution-aware internal grid and interpolated onto the exact requested output grid. The status line reports both the output range and internal step.

Pressure affects the pressure-broadened theoretical response. At approximately atmospheric pressure or when individual rotational lines strongly overlap, isolated-line calculations can deviate from more complete line-mixing models.

## Scientific basis

The simulator follows standard vibrational CARS theory for diatomic nitrogen, including Dunham rovibrational energies, nuclear-spin statistical weights, Placzek-Teller branch factors, resonant third-order susceptibility, pressure broadening, and instrument-function convolution. The native implementation was compared point-by-point with the validated MATLAB implementation before release; source formulas and code are intentionally not included in this distribution.

## Citation requirement for publications

If results generated with this software are used in a scholarly publication, please cite the exact software release used and all three publications listed in [`PUBLICATION_CITATIONS.md`](PUBLICATION_CITATIONS.md). These papers document the associated vibrational CARS methodology and its application to nitrogen-containing plasmas.

## Privacy

The programs process only values supplied by the user. They do not read experimental spectra, contact a server, collect analytics, or embed author identity in exported files. See `PRIVACY.md`.

## Support

Reproducible bug reports may be submitted through the repository issue tracker without including confidential experimental data.
