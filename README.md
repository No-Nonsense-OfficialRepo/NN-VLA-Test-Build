# No-Nonsense Virtual LAN Adapter (NNVLA) — Test Builds

Portable Windows development test builds of No-Nonsense Virtual LAN Adapter.

## Download

1. Download and extract the full Windows x64 ZIP to a writable folder. [Download NN VLA v1.0.12](https://github.com/No-Nonsense-OfficialRepo/NN-VLA-Test-Build/releases/download/v1.0.12/NNVLA-v1.0.12-Portable-Windows-x64.zip)
2. Open `NN VLA V1.0.12.exe` and select **Options → Complete setup** on a new PC or after moving the app. Review the checks, choose **Apply** if prompted, and approve the Windows administrator prompt.
3. Choose **Host** or **Join**. Everyone in the room needs v1.0.12.

Keep the app, `NN VLA Data` and `Prepare this PC` together. The bundled setup tool installs the service and signed driver offline and updates firewall rules for the current copy. [Release and standalone setup downloads](https://github.com/No-Nonsense-OfficialRepo/NN-VLA-Test-Build/releases/tag/v1.0.12)

## About this build

- The roster shows peer routes and latency from this PC. Direct connectivity depends on both networks. [Release notes](RELEASE_NOTES.md)
- Automatic VLA removal is disabled because the preview shares its native service with NN LAN Launcher.
- Verification covers app startup, the bundled signed driver, and access to an existing VLA service. Fresh-PC installation and a two-PC Host/Join test remain unverified. The app and setup executable are unsigned.
- Integrity: compare the download with [SHA256SUMS.txt](SHA256SUMS.txt).
- Licensing: [GPL-3.0](LICENSE). The preview ZIP includes third-party notices and licence texts.

For source code, build instructions, or issues, visit [NN-VLA](https://github.com/No-Nonsense-OfficialRepo/NN-VLA).
