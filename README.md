# Big Bang Labs Studio — Official Releases

Native, 100% offline desktop suite combining:
- **LArTPC MeV Gamma-Ray Polarimetry Studio** (30×30×10 cm³ GRAMS-like Toy MC, 128 tunable parameters, 3D WebGL viewer, 7 KaTeX proofs, 5-format report exporter)
- **LArTPC DAQ & Sea-Level Muon Studio** (Local/NAS binary → HDF5 converter, pedestal QA, interactive rolling-window PSD workbench, event reconstruction & waveform viewer, Guan/Landau sea-level muon comparator)

> **Privacy & Offline Guarantee:** This repository hosts compiled installers and signed update manifests only. The application runs 100% locally on your machine with zero cloud uploads and works fully offline in lab environments.

---

## Download Latest Installer

👉 **[Go to Latest Release](https://github.com/Big-Bang-Labs/releases/releases/latest)**

*(Ignore `.app.tar.gz`, `.sig`, and `latest.json` — those files are used automatically by the built-in in-app updater.)*

### Windows (`x64` Setup Wizard — ~81 MB)
1. Download **`Big.Bang.Labs.Studio_*_x64-setup.exe`** (note dots between words in GitHub asset names).
2. Double-click to run the install wizard (defaults to `C:\Users\<You>\AppData\Local\Programs\Big Bang Labs Studio` — no Admin password required, and you can choose any custom folder).
3. *First-time unsigned prompt (Windows SmartScreen):* Click **More info → Run anyway**. On some Windows machines, a second SmartScreen prompt or brief Windows Defender scan (~10–20 s) may appear on the very first launch of the installed app.
4. *Air-gapped Windows 10 prerequisite (one-time per PC):* Windows 11 and internet-updated Windows 10 PCs already include **Microsoft Edge WebView2 Runtime**. On permanently offline / LTSC Windows 10 lab machines without WebView2, bring the free [Microsoft Edge WebView2 Evergreen Standalone Installer (x64)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) on your USB stick and run it once before installing Big Bang Labs Studio.

### macOS — Apple Silicon (`M1`/`M2`/`M3`/`M4`, `.dmg` — ~98 MB)
*(Requires macOS 12.0+ on Apple Silicon; Intel `x86_64` Macs are not currently supported.)*
1. Download **`Big.Bang.Labs.Studio_*_aarch64.dmg`** (do **not** download `.app.tar.gz`).
2. Open the `.dmg` and drag **Big Bang Labs Studio** into **Applications**.
3. *First-time unsigned launch (macOS 15 Sequoia & newer):* Apple removed `Right-click → Open` for unsigned apps in macOS 15 Sequoia, and because this app includes a bundled local Python engine (`bbl-sidecar`), run this one-time Terminal command to clear the browser quarantine tag across the app bundle:
   ```bash
   xattr -cr "/Applications/Big Bang Labs Studio.app"
   ```
   Then double-click **Big Bang Labs Studio** in Applications. *(If prompted without Terminal, double-click once, click **Done**, then open **System Settings → Privacy & Security → Open Anyway** — note `xattr -cr` is still recommended so macOS does not quarantine the bundled Python engine.)*

---

## Manual SHA-256 Checksum Verification
Releases from `v0.3.1` onward include `SHA256SUMS.txt` alongside the installers (on `v0.3.0`, GitHub also displays SHA-256 digests directly in the Assets list):
- **Windows PowerShell:** `Get-FileHash .\Big.Bang.Labs.Studio_*_x64-setup.exe -Algorithm SHA256`
- **macOS Terminal:** `shasum -a 256 Big.Bang.Labs.Studio_*_aarch64.dmg`

---

## Automatic Updates
Once installed, the app checks for new releases quietly in the background whenever you're online, verifies the cryptographic **Ed25519 signature**, and shows a **⬇ Restart to Update** button in the top bar. All saved runs, HDF5 files, and NAS paths are stored safely in your user data directory (`%LOCALAPPDATA%\BigBangLabs` on Windows / `~/Library/Application Support/BigBangLabs` on macOS) and are preserved across updates.
