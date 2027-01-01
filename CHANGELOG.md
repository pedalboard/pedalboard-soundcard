# Change Log

## TODO

- Mic bias support
- Too much solder paste on small pads

## Unreleased

- License changed from CERN-OHL-P-2.0 to CC BY-SA 4.0, as required by ZynADAC, which the schematics are based on
- X1, X2: footprint for the Kyocera KC2016Z oscillators (2.0 x 1.6 mm)
- U1: larger EEPROM (AT24CS32, 4 KB), so that the device tree overlay fits
- Every part has its InvenTree part number (IPN), manufacturer and supplier are listed in parts.csv
- J1, J2, J3: pin headers instead of sockets, soldered to both boards
- The build generates the files for assembly quotes (positions, parts list, assembly drawings)
- Solder paste layers are in the zip files for the board makers
- 3D models come from the KiCad 10 library, missing models are fixed
- J1, J2, J3: 3D models show pin headers instead of sockets
- Fiducials updated from the KiCad 10 library, 0.475 mm clearance to copper

## 1.0.2 - KiCad 10 migration - 2026/04/22

- Migrate to KiCad 10 file format
- Update footprints from library
- Fix solder jumper symbol and footprint references
- Add KiKit library setup via mise environment variable
- Remove HPGL outputs (discontinued in KiCad 10)

## 1.0.1 - upgrades - 2025/10/16

- Upgrade to kicad 9.0

## [1.0.0 - First release - 2024/10/16

### Added

## Changed

### Fixed
