# 10 - Dev Board v1 (GPDB-1)

GPDB-1 is a development board whose single goal is to run GrapheneOS and validate
basic phone behavior plus the core security requirements (SEC-xx). It is not a
product; power management and polished peripherals come later.

## Concept

A GrapheneOS-supported Pixel mainboard (Pixel 8/9/10 series, Titan M2 + MTE) acts as
the trusted compute module, mounted on an open carrier board that exposes debug,
test, and peripheral interfaces for validation.

## Requirements

| ID | Pri | Requirement |
|----|-----|-------------|
| DB-01 | M | GPDB-1 SHALL boot unmodified official GrapheneOS production images. |
| DB-02 | M | The compute module SHALL be a GrapheneOS-supported Pixel mainboard (Pixel 8/9/10 series) providing Titan M2 secure element, hardware MTE, and an unlockable, relockable bootloader. Pixel 11-series SHALL NOT be used (no silicon MTE). |
| DB-03 | M | The carrier board SHALL expose a USB-C port with controllable data role (host/device/off) and VBUS voltage/current monitoring. |
| DB-04 | M | The carrier board SHALL expose a UART debug console from the compute module. |
| DB-05 | M | The carrier board SHALL provide fastboot/ADB access for flashing and automated validation. |
| DB-06 | M | The carrier board SHALL break out the display (MIPI DSI), touch (I2C), and camera (MIPI CSI) interfaces so peripherals can be validated independently. |
| DB-07 | M | The carrier board SHALL break out the modem/baseband diagnostic interface for cellular validation. |
| DB-08 | M | The carrier board SHALL provide per-rail power input with current sensing headers so power behavior can be measured (needed later for power management). |
| DB-09 | M | Bootloader unlock and re-lock SHALL be possible on GPDB-1 to validate verified-boot states (SEC-01, SEC-02). |
| DB-10 | M | All schematics and PCB layouts SHALL be open and maintained in KiCad in this repository. |
| DB-11 | S | JTAG/SWD debug access SHOULD be documented; production Pixels lock these interfaces, so UART + fastboot + ADB are the primary debug path. |
| DB-12 | S | The carrier board SHOULD accept power from a bench supply as well as USB-C, without a battery, for lab use. |
| DB-13 | C | The carrier board COULD include a simple status LED and reset button for lab ergonomics. |

All GPDB-1 hardware SHALL meet the open-source manufacturing and sourcing requirements in `docs/requirements/40-manufacturing-sourcing.md` (MFG-01..MFG-09): parts from publicly available suppliers, no vendor lock-in, no NDAs.

## Explicitly out of scope for GPDB-1

- Battery charging / PMIC optimization and power management (later milestone).
- Refined peripherals: earpiece, speaker, haptics, fingerprint sensor housing.
- RF certification, antenna design, enclosure/industrial design.
- Custom SoC or non-Pixel silicon.
