# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.6] - 2026-12-08

### Changed

- Cover: the official logo of EyezOn, maker of Envisalink (with its trademark notice)

## [0.1.5] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.4] - 2026-11-24

### Changed

- **Arming no longer has an option**: `allow_arm` is removed from the
  manifest, the configuration, the texts and the docs; a protective
  command is never blocked. Disarming and the panic alarms keep their
  options, off by default. If you had unticked "Allow arming", Gladys, its
  scenes and its app can arm the panel again after this update.
- Integration SDK 0.16.1 (no change for the devices); the test runner stops a
  hanging test after 60 s.

## [0.1.3] - 2026-10-23

## [0.1.2] - 2026-10-19

### Fixed

- Armed and disarmed scene triggers lost when a DSC user code is not digits:
  the user was sent as NaN, which the SDK refuses; it is now null, and every
  scene event turns an undefined, non-finite or non-primitive value into
  null.

## [0.1.1] - 2026-10-16

### Added

- DSC PowerSeries and Honeywell / Ademco Vista alarm panels through an
  Envisalink EVL-3 / EVL-4, locally over its TPI interface (TCP 4025): the
  panel family recognised by itself, or chosen by hand.
- One device per partition: mode (disarmed, armed away, stay, night), alarm in
  progress, ready to arm.
- One device per zone, configured (name and kind: opening, motion, smoke,
  leak) or added when the panel reports it: state (a feature per kind),
  alarm, tamper, fault. Honeywell: up to 128 zones from the zone bitfield,
  keypad values that expire when the keypad stops showing them.
- A panel device: Envisalink connected, mains power, low battery, tamper,
  system trouble, panic alarm.
- Arming from Gladys (allowed by default); disarming and panic alarms off by
  default, options of the configuration (Honeywell panic: experimental). The
  user code (DSC 4 or 6 digits, Honeywell 4) and the password are never
  logged; every command, sent or refused, is; a failed or refused command
  puts the real mode back on the dashboard.
- Scene triggers "Envisalink alarm triggered" (kind from the zone in alarm:
  intrusion, fire, leak, or cause unknown; medical, panic, duress),
  "Envisalink partition armed" and "Envisalink partition disarmed"
  (partition, mode, user, asked by Gladys); scene actions arm, disarm and
  panic; "Test the connection" button.
- Keep-alive every minute, watchdog after 3 minutes of silence, automatic
  reconnection with backoff; the logins stop after three refused passwords;
  a longer wait, and a message, when another TPI client seems to share the
  module. Lines prefixed with the time are understood.
- States and scene events kept under the Gladys limits per minute: only
  changed values, spread heartbeats, a share kept for the panel and the
  partitions; "alarm triggered" never dropped and retried on errors.
- Docs: "never tested on a real module" notice, false alarm warnings (night
  mode without entry delay, monitoring station).
- Device, feature and mode names in French or English.

[Unreleased]: https://github.com/LM1LC3N7/gladys-envisalink/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/LM1LC3N7/gladys-envisalink/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/LM1LC3N7/gladys-envisalink/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-envisalink/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-envisalink/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-envisalink/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-envisalink/releases/tag/v0.1.1
