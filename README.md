# No-Nonsense Virtual LAN Adapter (NNVLA) — Test Builds

Portable Windows development test builds of No-Nonsense Virtual LAN Adapter.

## Download

1. Download and fully extract `NNVLA-v1.0.11-Portable-Windows-x64.zip` to a writable folder. [NNVLA v1.0.11 Portable Test Build](https://github.com/No-Nonsense-OfficialRepo/NN-VLA-Test-Build/releases/tag/v1.0.11-portable)
2. On each new Windows PC, run `Prepare this PC\Prepare this PC.exe` and approve the administrator prompt if asked. Wait for **Ready**.
3. Open `NN VLA V1.0.11.exe` and choose Host or Join.

The setup tool installs the included native VLA service and signed driver offline. You can move the app and its `NN VLA Data` folder together. The service and driver are installed once per Windows PC. If you already have the app EXE, you can download the standalone **Prepare this PC** ZIP from the same release.

## About this build

- Version: 1.0.11, Windows x64 development test build.
- Features: compact Host and Join UI, room keys, password and block controls, roster, diagnostics, and profile editing. See [release notes](RELEASE_NOTES.md).
- Automatic VLA removal is disabled because the preview shares its native service with NN LAN Launcher.
- Verification covers app startup, the bundled signed driver, and access to an existing VLA service. Fresh-PC installation and a two-PC Host/Join test remain unverified. The app and setup executable are unsigned.
- Integrity: compare the download with [SHA256SUMS.txt](SHA256SUMS.txt).
- Licensing: [GPL-3.0](LICENSE). The preview ZIP includes third-party notices and licence texts.

For source code, build instructions, or issues, visit [NN-VLA](https://github.com/No-Nonsense-OfficialRepo/NN-VLA).
