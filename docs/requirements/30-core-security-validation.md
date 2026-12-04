# 30 - Core Security Validation Requirements

The point of GPDB-1 is to prove the OS works and that GrapheneOS's core security
properties hold on our hardware. Each item lists how it is validated on the dev
board.

## Requirements

| ID | Pri | Requirement | Validation on GPDB-1 |
|----|-----|-------------|----------------------|
| SEC-01 | M | Verified boot chain intact: device reaches the locked (green) boot state and detects tampering (modified boot image yields the unverified/orange state). | Flash stock, then tampered, images via fastboot; observe boot state. |
| SEC-02 | M | Bootloader can be unlocked for flashing and re-locked with user-settable keys after GrapheneOS install, preserving verified boot. | Unlock, install GrapheneOS, re-lock with custom keys, verify locked boot state. |
| SEC-03 | M | Hardware key attestation via the Titan M2 StrongBox keystore works. | Generate attested key, verify attestation chain and security level = StrongBox. |
| SEC-04 | M | Disk encryption key is bound to the secure element with hardware-throttled derivation (Weaver). | Verify wrong-PIN throttling delays and key derivation behavior. |
| SEC-05 | M | ARM hardware memory tagging (MTE) is enabled across the base OS, including hardened_malloc. | Check kernel/process MTE status; run MTE violation test. |
| SEC-06 | M | Hardened memory allocator (hardened_malloc) is in use for base OS processes. | Inspect process mappings / GrapheneOS settings. |
| SEC-07 | M | Per-app network permission toggle blocks connectivity as configured. | Toggle network off for a test app; verify no traffic (tcpdump on carrier). |
| SEC-08 | M | USB data can be blocked while charging (USB port control). | Set USB data off; verify no enumeration on host. |
| SEC-09 | M | Locked-device auto-reboot returns the device to Before-First-Unlock state after the configured timeout. | Set short timer, lock, wait, verify BFU state. |
| SEC-10 | M | OTA updates are signature-verified and apply atomically (A/B). | Inspect update payload signature; verify A/B slot behavior. |
| SEC-11 | M | Baseband and peripherals are isolated via IOMMU. | Check kernel IOMMU groups for modem/wifi/camera DMA isolation. |
| SEC-12 | M | No analytics/telemetry by default; OS update connections reveal only device model and OS version. | Network capture during update check. |
| SEC-13 | S | Rollback protection prevents flashing older vulnerable firmware. | Attempt flash of older bootloader; verify rejection. |
| SEC-14 | S | Sandboxed Google Play (optional profile) runs without system privileges. | Install, verify no privileged permissions granted. |
