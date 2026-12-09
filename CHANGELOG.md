# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Cover: the official logo of Wolf (with its trademark notice)

## [0.1.2] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-10-28

### Added

- First version: the Wolf heating system through an ISM8i (or ISM8) module,
  locally. The ISM8i connects to the `ism8-link` sub-container, whose port
  Gladys publishes once the address of the ISM8i is saved (nothing listens
  before), the sender checked by default.
- One device per Wolf element reported (boilers, heat pumps, circuits,
  cascade, mixer and solar modules, ventilation, BM-2): temperatures, power,
  states, programs and operating states as texts, the last fault code.
- Hot water setpoint (20 °C to a ceiling of 65 °C at most) and heating and
  hot water programs of the direct and mixer circuits, behind an option off
  by default; the standby program (the stop) is never blocked, kept in
  `/data` and sent at the next connection of the ISM8i.
- A button to read every value again.

[Unreleased]: https://github.com/LM1LC3N7/gladys-wolf-ism8/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-wolf-ism8/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-wolf-ism8/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-wolf-ism8/releases/tag/v0.1.1
