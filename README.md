# Big Bang Labs Studio — Official Releases

Native, 100% offline desktop suite combining:
- **LArTPC MeV Gamma-Ray Polarimetry Studio** (30×30×10 cm³ GRAMS-like Toy MC, 128 tunable parameters, 3D WebGL viewer, 7 KaTeX proofs, 5-format report exporter)
- **LArTPC DAQ & Sea-Level Muon Studio** (Local/NAS binary → HDF5 converter, pedestal QA, interactive rolling-window PSD workbench, event reconstruction & waveform viewer, Guan/Landau sea-level muon comparator)

> **Privacy & Offline Guarantee:** This repository hosts compiled installers and signed update manifests only. The application runs 100% locally on your machine with zero cloud uploads and works fully offline in lab environments.

---

## Download Latest Installer

👉 **[Go to Latest Release](https://github.com/Big-Bang-Labs/releases/releases/latest)**

### Windows (`.exe` Setup Wizard)
1. Download `Big Bang Labs Studio_*_x64-setup.exe`.
2. Double-click to run the install wizard (defaults to `C:\Users\<You>\AppData\Local\Programs\Big Bang Labs Studio` — no Admin password required, and you can choose any custom folder).
3. *First-time unsigned prompt (SmartScreen):* Click **More info → Run anyway**.

### macOS — Apple Silicon (`.dmg`)
1. Download `Big Bang Labs Studio_*_aarch64.dmg`.
2. Open the `.dmg` and drag **Big Bang Labs Studio** into **Applications**.
3. *First-time unsigned prompt (Gatekeeper):* Right-click **Big Bang Labs Studio** → **Open** (or go to **System Settings → Privacy & Security → Open Anyway**).

---

## Automatic Updates
Once installed, the app checks for new releases quietly in the background whenever you're online, verifies the cryptographic **Ed25519 signature**, and shows a **⬇ Restart to Update** button in the top bar. All saved runs, HDF5 files, and NAS paths are stored safely in your user data directory (`%LOCALAPPDATA%\BigBangLabs` on Windows / `~/Library/Application Support/BigBangLabs` on macOS) and are preserved across updates.
