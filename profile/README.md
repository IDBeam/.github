

<div align="center">

<img src="https://www.idbeam.app/branding/logo.png" width="280" alt="IDBeam">
  

# IDBeam

**Your phone is your PC’s biometric key.**

Approve `sudo` prompts and unlock your desktop using your Android phone’s fingerprint or face sensor over Bluetooth—no passwords, no cables, no cloud.

[Website](https://www.idbeam.app/) · [PC Tool](https://github.com/IDBeam/idbeam) · [Core Protocol](https://github.com/IDBeam/idbeam/core) · [Android App](https://github.com/IDBeam/idbeam-android/) · [Support](mailto:support@idbeam.app)

</div>

---

## Overview

**IDBeam** bridges your Android device’s hardware-backed biometrics with your PC’s authentication stack. Whenever your computer requests authentication—such as running `sudo` in the terminal or unlocking your session—IDBeam sends a cryptographic challenge over local Bluetooth to your paired Android phone. Tap your fingerprint to approve, and you’re in.

<img src="https://www.idbeam.app/branding/desktop.png" width="640" alt="The IDBeam desktop app">

## Features

- **Biometric `sudo` & Desktop Unlock:** Authenticate terminal commands and system prompts with a single touch on your phone.
- **Local-First over Bluetooth:** Communication stays strictly between your phone and PC—zero cloud servers, zero internet dependency.
- **Hardware-Backed Security:** Challenges are signed on-device using Android’s `BiometricPrompt` and hardware-backed keystore.
- **Encrypted Pairing:** Mutually authenticated device binding prevents unauthorized devices from approving requests.
- **Lightweight PC Daemon:** Minimal background footprint designed to stay out of your way until needed.

---

## Project Ecosystem

IDBeam is split into three core components:

| Component | Description | Repository |
| :--- | :--- | :--- |
| **PC Tool** | Desktop daemon, CLI, and system authentication integration (PAM / OS bridge) | [IDBeam/idbeam](https://github.com/IDBeam/idbeam) |
| **Core Protocol** | Shared cryptographic handshake, framing, and challenge-response protocol | [IDBeam/idbeam/core](https://github.com/IDBeam/idbeam/core) |
| **Android App** | Mobile companion app handling Bluetooth pairing and `BiometricPrompt` approvals | [IDBeam/idbeam-android](https://github.com/IDBeam/idbeam-android/) |

---

## How It Works

1. **Request Triggered:** You run `sudo` or wake your PC’s lock screen.
2. **Challenge Sent:** The IDBeam PC service generates a one-time cryptographic challenge and sends it to your paired phone over Bluetooth.
3. **Biometric Verification:** The IDBeam Android app prompts you to verify your identity using your fingerprint or face sensor.
4. **Signed Approval:** Your phone signs the challenge and beams the verification back to your PC.
5. **Access Granted:** The PC verifies the signature against your paired public key and completes authentication.

---

## Getting Started

1. **Install the PC Tool:** Download the latest release or build from source in [IDBeam/idbeam](https://github.com/IDBeam/idbeam).
2. **Install the Android App:** Get the companion app from [IDBeam/idbeam-android](https://github.com/IDBeam/idbeam-android/) or via [idbeam.app](https://www.idbeam.app/).
3. **Pair Your Devices:** Run the IDBeam pairing command on your PC and pair your phone over Bluetooth.
4. **Enable Authentication:** Follow the platform setup guide on [idbeam.app](https://www.idbeam.app/) to hook IDBeam into PAM / desktop login.
5. **Test It:** Open a new terminal and run `sudo -v`—your phone will prompt for biometric approval.

> **Note:** Always keep a standard password fallback configured in your PAM stack so you never lock yourself out if your phone is unavailable or out of battery.

---

## Security & Privacy

- **No Cloud, No Telemetry:** IDBeam operates entirely over local Bluetooth between your devices.
- **No Biometrics Leave Your Phone:** Fingerprint and face verification happens exclusively inside Android’s secure hardware enclave; only a signed cryptographic response is sent to your PC.
- **Reporting Vulnerabilities:** If you discover a security issue, please email **support@idbeam.app** directly instead of opening a public issue.

---

## Support & Links

- **Website & Docs:** [https://www.idbeam.app/](https://www.idbeam.app/)
- **Support Email:** [support@idbeam.app](mailto:support@idbeam.app)
- **Bug Reports & Feature Requests:** Open an issue in the relevant repository ([PC Tool](https://github.com/IDBeam/idbeam/issues) | [Android App](https://github.com/IDBeam/idbeam-android/issues))

---

## License

See the `LICENSE` file in this repository for details.
