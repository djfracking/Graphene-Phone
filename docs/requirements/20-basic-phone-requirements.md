# 20 - Basic Phone Requirements

Minimum functionality that makes GPDB-1 (and later the phone) behave as a basic
phone. Validated on the dev board before custom hardware is designed.

## Requirements

| ID | Pri | Requirement |
|----|-----|-------------|
| PH-01 | M | Voice calls over cellular (MO/MT) with audio path to earpiece and microphone. |
| PH-02 | M | SMS and MMS send/receive. |
| PH-03 | M | Mobile data (LTE/5G) connectivity. |
| PH-04 | M | Wi-Fi connectivity, including per-app network permission enforcement (SEC-07). |
| PH-05 | M | Bluetooth pairing and audio. |
| PH-06 | M | Display output and touch input functional. |
| PH-07 | M | Audio: earpiece, microphone, and speaker paths functional. |
| PH-08 | M | Front and rear cameras able to capture still images. |
| PH-09 | M | GNSS positioning fix obtainable. |
| PH-10 | M | USB data transfer and charging. |
| PH-11 | M | Core sensors available to the OS: accelerometer, gyroscope, proximity, ambient light. |
| PH-12 | M | Device unlock via PIN/password (and biometrics where hardware allows), with automatic reboot to Before-First-Unlock state (SEC-09). |
| PH-13 | M | OTA OS updates installable and signature-verified (SEC-10). |
| PH-14 | M | App sandboxing and runtime permission model enforced by the OS. |
| PH-15 | M | Full-disk encryption with hardware-backed key protection (SEC-04). |
| PH-16 | S | Vibrator/haptics functional. |
| PH-17 | S | Notification LEDs or equivalent status indication. |
| PH-18 | C | USB-C alternate modes (DisplayPort) functional. |
