# Nano-Optical Measurement Automation

Python instrumentation control connecting spectrometer acquisition with motion-stage positioning for spatial optical measurements.

The original project integrates a Thorlabs CCS spectrometer and Nanomax stage so acquisition can be coordinated with spatial scans. The repository also contains camera/toolkit examples and development scripts.

## Components and setup

| Area | Role |
|---|---|
| `Integrated/` | Combined scan/acquisition scripts |
| `Thorlabs CCS/` | Spectrometer examples and acquisition code |
| `ThorCam/` | Camera integration and vendor toolkit examples |

Use a lab-approved Python environment with the hardware’s matching drivers, SDK versions and device configuration. Review the selected script’s connection settings, output locations and stage-coordinate assumptions before running it against connected equipment. Vendor examples and wrappers are dependencies/reference material, not all original project code.

## Reproduction and attribution

A measurement record should include instrument/driver versions, wavelength/acquisition settings, stage coordinates and scan step, timestamps, calibration assumptions and saved-data format. Reproduction requires the physical instruments; this repository is not a hardware-independent benchmark.

Spandan Anaokar’s research project concerns acquisition/positioning integration. Preserve lab, collaborator and vendor attribution. The root MIT license is separate from the terms of bundled SDK/toolkit material. No acquisition-speed or measurement-accuracy improvement is claimed without recorded comparison data.
