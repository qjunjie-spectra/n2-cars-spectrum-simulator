# N2 CARS Spectrum Simulator v1.0.0

First public binary release by Jun-Jie Qiao ([ORCID 0000-0001-8127-6452](https://orcid.org/0000-0001-8127-6452)).

## Included applications

- `N2-CARS-Spectrum-Simulator-Portable.exe`: native Windows graphical application with interactive plot zoom and CSV/MAT export.
- `N2-CARS-Spectrum-Simulator-CLI.exe`: native command-line application with the same calculation parameters and CSV/MAT export.

Both applications run on 64-bit Windows 10/11 without MATLAB Runtime, Python, .NET, installation, administrator permission, telemetry, or a network connection.

The default calculation uses `Trot = 300 K`, `Tv01 = 3000 K`, `Tv1v = 3000 K`, pressure `1 bar`, resolution FWHM `1 cm^-1`, Raman shift `2000–2500 cm^-1`, and sampling step `0.1 cm^-1`. The minimum supported sampling step is `1e-5 cm^-1` subject to the output-point limit.

## License

Free of charge for non-commercial use only. Commercial use requires prior written permission from the copyright holder. This is a source-unavailable binary release, not open-source software. See `LICENSE.txt` for the complete terms.

The executables are unsigned. Verify downloads against `SHA256SUMS.txt`.
