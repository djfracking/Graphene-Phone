# 00 - Overview and Scope

## Goal

Design and build an open-source phone capable of running GrapheneOS. The first
milestone is a development board (GPDB-1) whose purpose is to prove that GrapheneOS
boots and runs on our hardware and that the core security requirements of the OS can
be validated. Power management, refined peripherals, and industrial design are later
milestones and explicitly out of scope for GPDB-1.

## Why a Pixel-class compute module

GrapheneOS officially supports only Google Pixel devices (Pixel 6 through Pixel 10a
plus Fold/Tablet as of late 2026) because they are the only devices meeting the
project's hardware security requirements:

- Titan M / Titan M2 secure element providing StrongBox keystore, hardware key
  attestation, and throttled disk-encryption key derivation (Weaver).
- Unlockable bootloader with user-settable signing keys that can be re-locked after
  installing GrapheneOS, preserving verified boot.
- Rollback protection and A/B firmware updates.
- ARM hardware memory tagging (MTE) from the Pixel 8 generation (Tensor G2) onward.
  Note: the Pixel 11 / Tensor G6 removed MTE in silicon, so it does not meet
  GrapheneOS requirements; Pixel 8/9/10-series hardware is the target class.
- IOMMU-based isolation of the baseband and peripherals, timely firmware updates
  (7-year minimum guarantee on Pixel 8 and later), and hardware USB controls.

A Motorola partnership was announced at MWC 2026, but no Motorola hardware meeting
the requirements ships before 2027. Therefore GPDB-1 is built around a supported
Pixel mainboard used as a trusted compute module on an open carrier board.

## Milestones

1. GPDB-1 dev board: boot GrapheneOS, validate core security requirements (SEC-xx).
2. Basic phone functionality on GPDB-1 (PH-xx).
3. Custom phone hardware, power management, and refined peripherals (future docs).
