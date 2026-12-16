# NovaGate Releases

Official binary releases, installers, and SHA-256 verification checksums for the **NovaGate Endpoint Agent** by [NovaSoft](https://novasoft-solutions.de).

## Latest Release

Download the latest version directly from the [Releases](https://github.com/NovaSofthq/novagate-releases/releases/latest) page:

- **Windows (x64):** `NovaGate-Setup-<version>.exe` (NSIS Installer with system service registration)
- **macOS (Apple Silicon / ARM64):** `novagate-agent-macos-arm64`
- **Integrity Check:** `SHA256SUMS.txt`

## Verify Checksum (Windows PowerShell)

```powershell
Get-FileHash .\NovaGate-Setup-0.1.0.exe -Algorithm SHA256
