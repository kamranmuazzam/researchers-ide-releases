# Researchers IDE · 17.0.0

An AI-assisted research workspace from NATDS for writing, analysis, literature review and manuscript preparation.

**[Download the latest release](https://github.com/kamranmuazzam/researchers-ide-releases/releases/latest)**

This public repository contains official installers, release notes and the automatic-update feed. Application development and source history are maintained privately. GitHub's source-code ZIP/TAR downloads contain only this public documentation, not the application source.

## Choose your installer

- **Mac with Apple Silicon (M1 or newer):** `darwin-aarch64.dmg`
- **Mac with an Intel processor:** `darwin-x86_64.dmg`
- **Windows 64-bit:** `windows-x86_64-setup.exe`

Install the application normally. The `.app.tar.gz`, `.sig`, and `latest.json` files support automatic updates; they are not the normal first-install downloads. Checksums are provided in `SHA256SUMS.txt`.

Version 17.0.0 introduces automatic updates. Install it once manually if you use 0.1.x. Thereafter the app checks periodically and downloads signed updates in the background. Choose **Restart to update** when ready. Save your files and transcript text, finish active tasks, and close terminal tabs in every open window first. Updates do not alter your research folders.

## Platform signing status

Updater packages carry a cryptographic signature checked by the application. This is separate from Apple notarization and Windows publisher trust. Those platform credentials are not yet configured: macOS builds are ad-hoc signed and Windows may show an unrecognized publisher warning. See each release's signing status. Do not disable system security globally.

## Research access

Sign in with an authorized NATDS account for advanced AI research features. Access costs **US$200 per year**; contact NATDS to purchase and activate your account. This application is for researchers only; unauthorized or unethical use is not permitted. Local editing and local transcription do not consume AI allowance.

Includes research skills, Typst/PDF workflows, syntax highlighting, multi-window workspaces and local audio transcription. Transcription requires Python 3.9–3.13 and a one-time speech-engine/model download; recordings stay on your computer. Review transcriptions and AI-generated research carefully.

Hydrogen, Neon and Carbon are research profiles. The managed model gateway can update its underlying models without requiring you to select provider model IDs. Application changes arrive through app updates; local speech models are managed separately.

Please report reproducible application problems in Issues without uploading confidential research, recordings, account credentials or personal data.
