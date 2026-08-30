# Security and reproducibility

The application is designed to run fully offline and does not accept executable scripts, plugins, or remote content.

Before a release is uploaded:

1. run the numerical smoke tests;
2. build into a clean staging directory;
3. run `tools/check-release.ps1`;
4. verify the SHA-256 checksum;
5. test both the GUI and CLI executables on clean Windows 10 and Windows 11 systems;
6. confirm that no source, paper, experimental data, build tool, build log, private contact information, or local user path is present in the archive.

Do not attach confidential experimental files to public bug reports.
