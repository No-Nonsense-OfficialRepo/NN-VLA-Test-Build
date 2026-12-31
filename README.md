# No-Nonsense Virtual LAN Adapter (NNVLA) — Test Builds

Portable Windows development test builds of No-Nonsense Virtual LAN Adapter.

## Download

1. Download and extract the full Windows x64 ZIP to your preferred folder, including Program Files. [Download NN VLA v1.0.17](https://github.com/No-Nonsense-OfficialRepo/NN-VLA-Test-Build/releases/download/v1.0.17/NNVLA-v1.0.17-Portable-Windows-x64.zip)
2. Open `NN VLA V1.0.17.exe` and select **Settings → Force Setup** on a new PC or after moving the app. Approve the Windows administrator prompt and review the results.
3. Choose **Host** or **Join**. Everyone in the room needs v1.0.17.

Keep `Prepare this PC` beside the app. In Program Files, NN VLA saves settings in `%LOCALAPPDATA%\NN VLA`. In writable folders, keep `NN VLA Data` beside the app when moving it. The bundled setup tool installs the service and signed driver offline and updates firewall rules for the current copy. [Release and standalone setup downloads](https://github.com/No-Nonsense-OfficialRepo/NN-VLA-Test-Build/releases/tag/v1.0.17)

## About this build

- The roster shows peer routes and latency from this PC. Direct connectivity depends on both networks. [Release notes](RELEASE_NOTES.md)
- Settings shows the active room's VLA adapter profile. Switch between Public and Private after hosting or joining. Private helps LAN game discovery.
- Automatic VLA removal is disabled because the preview shares its native service with NN LAN Launcher.
- Verification covers app startup, the bundled signed driver, and access to an existing VLA service. Profile switching was tested in simulation. Fresh-PC installation, live profile changes and two-PC gameplay remain unverified. The app and setup executable are unsigned.
- Integrity: compare the download with [SHA256SUMS.txt](SHA256SUMS.txt).
- Licensing: [GPL-3.0](LICENSE). The preview ZIP includes third-party notices and licence texts.

For source code, build instructions, or issues, visit [NN-VLA](https://github.com/No-Nonsense-OfficialRepo/NN-VLA).
