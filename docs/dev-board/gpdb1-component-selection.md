# GPDB-1 Component Selection

Explainer for [gpdb1-block-diagram.drawio](gpdb1-block-diagram.drawio). Maps each block
to the requirements in [10-dev-board-v1.md](10-dev-board-v1.md) and explains why it was
chosen.

## Main processor: Pixel 9-class mainboard as a compute module (Tensor G4 + Titan M2)

This is the one non-negotiable decision, and it drives everything else.

GrapheneOS only runs on hardware that meets its published security requirements
(see `docs/requirements/00-overview.md`): a Titan M2-class secure element, verified
boot with an unlockable and **re-lockable** bootloader with user-settable signing keys,
rollback protection, A/B updates, ARM hardware memory tagging (MTE), IOMMU isolation
of the baseband, and a long firmware update commitment. As of late 2026 the only
devices meeting all of these are Pixel 8/9/10-series phones. The Pixel 11 (Tensor G6)
removed MTE in silicon and does not qualify.

So GPDB-1 uses a **Pixel 9-series mainboard (Tensor G4, Titan M2) as a trusted compute
module** soldered or socketed onto our carrier board. This satisfies DB-01 (boots
unmodified GrapheneOS) and DB-02, and inherits the module's RAM (LPDDR5x), UFS
storage, PMIC, 5G modem, and Wi-Fi/Bluetooth — no need to re-select those. Pixel 8
(Tensor G3) or Pixel 10 (Tensor G5) modules are drop-in alternatives; all three have
MTE, Titan M2, and 7-year support.

The Titan M2 is not optional and not replaceable: it provides the StrongBox keystore,
hardware key attestation (SEC-03), verified boot root of trust (SEC-01/02), and the
Weaver-throttled disk-encryption key derivation (SEC-04).

## Carrier board components (the open part we design in KiCad)

| Block | Part (example) | Why |
|-------|----------------|-----|
| USB-C connector + PD controller | USB-C receptacle + TI TPS25750 | DB-03: dual-role port with explicit host/device/off data control; PD controller manages VBUS and alternate modes (DisplayPort) without touching the module. |
| VBUS monitoring | TI INA226 | DB-03: voltage + current on VBUS for power observation and validation scripts. |
| Debug console | Silicon Labs CP2102N USB-UART bridge + 2x5 header | DB-04/DB-05: reliable UART bring-up and fastboot/ADB over the same USB-C link; production Pixels lock JTAG/SWD (DB-11), so UART + USB is the primary debug path. |
| Bench power input | XT60 + TI TPS25983 eFuse | DB-12: run the board from a bench supply with overcurrent protection, no battery needed in the lab. |
| Per-rail power measurement | 4x TI INA219 on I2C | DB-08: current-sense the module's main rails now so power-management work later has a baseline. |
| Display breakout | MIPI DSI connector (0.5 mm FPC) | DB-06: validate display panels independently of the phone enclosure. |
| Camera breakout | MIPI CSI connector | DB-06: validate camera modules (PH-08). |
| Touch / sensors | I2C header + 1.8 V level shifters | DB-06: Pixel I/O is 1.8 V; shifters protect the module when probing. |
| Modem diag | USB/SDIO header to baseband | DB-07: cellular bring-up and validation (PH-01..PH-03). |
| Status LED + reset | GPIO LED, tactile reset | DB-13: lab ergonomics; also visual boot-state indication during SEC-01 tests. |

## Sourcing and availability (open-source constraint)

This project is open source: everything on the carrier board must be buyable by
anyone from publicly listed suppliers, no NDAs, no vendor lock-in (see
`docs/requirements/40-manufacturing-sourcing.md`, MFG-01..MFG-06). All parts above
are active-lifecycle jellybean components available from at least two of
Digi-Key / Mouser / LCSC in single quantities; alternates are noted inline
(e.g. CYPD3177 for the PD controller, FT232R for the USB-UART bridge).

The one deliberate exception is the compute module (MFG-07): Google does not sell
Pixel mainboards as components, so GPDB-1 sources a retail, factory-unlocked,
non-carrier Pixel 9 (8/8a/10 as drop-in alternates) and repurposes its mainboard.
Carrier-locked SKUs are unusable because OEM unlocking is disabled.

## What we deliberately did not select

- No custom SoC, no third-party Android SoC: none meet the GrapheneOS hardware bar
  today, and porting GrapheneOS to new silicon is a project of its own.
- No battery charger / PMIC redesign on v1: power management is a later milestone
  (out of scope per `10-dev-board-v1.md`); the module's own PMIC is used as-is.
- No JTAG/SWD header on the module: locked on production Pixels; documented as a
  limitation (DB-11).
