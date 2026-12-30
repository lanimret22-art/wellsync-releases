# WellSync Android Releases

Official public download repository for the **WellSync** Android companion app with automatic **Google Health Connect** sync.

- **Latest Signed APK:** [Download the latest release](https://github.com/lanimret22-art/wellsync-releases/releases/latest) *(no GitHub account required)*
- **Full Release History:** [CHANGELOG.md](./CHANGELOG.md)
- **Requirements:** Android 8.0+ (API 26) &middot; Universal ABI &middot; Google Health Connect *(built-in on Android 14+, or free from Google Play on Android 8–13)*

> **Temporary Beta Installation:** Direct APK sideloading is **temporary while WellSync is in beta**, until we publish the app to the **Google Play Store**. Once WellSync is live on Google Play, you will be able to install and update normally from the Play Store.
>
> **Privacy & Security:** This repository contains **only** signed Android APKs, `SHA256SUMS.txt` verification checksums, and public release notes — no source code, no server credentials, and no personal health data. All signed releases upgrade cleanly in place without losing your login or Health Connect permissions.

## What&rsquo;s Included in WellSync

- **Automatic Google Health Connect Sync:** Background sync (~every 2 hours + on app open) for Sleep &amp; Stages (with WellSync Composite Sleep Score), Blood Pressure, Heart Rate, Resting HR, HRV, SpO₂, Respiratory Rate, Steps, Active Calories, Distance, Hydration, Weight, Body Fat %, Blood Glucose, Temperature, and VO₂ Max.
- **Food Log, Zero-AI Barcode Scanner &amp; Diet Plans:** Log meals by typing, voice, camera photo, 1-tap favorites, or UPC/EAN barcode scan (OpenFoodFacts, cached locally with zero AI cost) with separate **Allergies &amp; Intolerances** and **Specific Diet Plans** (`Low-FODMAP`, `Paleo`, `Vegan`, `Vegetarian`, `Pescatarian`, `Keto`, `Mediterranean`, `DASH`, `Whole30`, `Halal`, `Kosher`).
- **Labs, Med Intel &amp; PHI Privacy Tools:** Interactive **Lab Biomarker Trend Graphs** with normal reference bands, touch-friendly **PHI Blackout Redactor** &amp; automatic EXIF/PDF stripping, live **openFDA** recalls &amp; peer-reviewed **NIH PubMed** screening, **100% Local AI Mode**, and **Download All My Data (ZIP)**.
- **Cross-Domain Correlations &amp; Doctor Visit Summary (PDF):** Correlates foods, synced biometrics, wellness check-ins, and optional silent local weather/humidity (gated by strict data-sufficiency thresholds), surfaced in **Recommendations** and a one-click printable **Doctor Visit Summary** (with native Android PDF/Print support &amp; optional **Biometric App Lock** starting in the next beta APK).

---

## Quick Overview: How Sideloading Works (Temporary During Beta)

While WellSync is in beta (prior to Google Play Store release), it is distributed directly as a signed APK. Because it is installed outside the Play Store for now, Android requires a quick one-time permission allowing your browser (or file manager) to install apps:

1. Open **[Releases → Latest](https://github.com/lanimret22-art/wellsync-releases/releases/latest)** on your Android phone.
2. Under **Assets**, tap **`WellSync-vX.Y.Z.apk`** to download it.
3. Tap the downloaded file (or open your **Files / My Files** app → **Downloads** → tap the APK).
4. If Android asks for permission to install unknown apps, follow the steps for your phone brand below, then tap **Install** (or **Update** if upgrading).

---

## Brand-Specific Sideloading Instructions

### Samsung Galaxy (One UI 5, 6, 7+)
Newer Samsung phones have **Auto Blocker** turned on by default, which blocks sideloading APKs even if Chrome has permission.

1. **Check Auto Blocker first (One UI 6.1 / 7+):**
   - Open **Settings → Security and privacy → Auto Blocker**.
   - Temporarily toggle **Auto Blocker** **Off** while installing WellSync *(you can turn it back On right after installation completes, though you will need to toggle it off again when updating manually)*.
2. **Allow your browser or My Files to install apps:**
   - Open **Settings → Apps**.
   - Tap the **three-dot menu (`⋮`)** in the top-right corner → **Special access** → **Install unknown apps**.
   - Enable **Chrome**, **Samsung Internet**, or **My Files** (whichever you use to open the APK).
3. Open **My Files → Downloads** and tap **`WellSync-vX.Y.Z.apk`** → **Install**.

---

### Google Pixel & Stock Android (Android 12–16)
1. Download **`WellSync-vX.Y.Z.apk`** in Chrome.
2. Tap the downloaded APK; if prompted with *"For your security, your phone currently isn't allowed to install unknown apps from this source"*, tap **Settings** and toggle **Allow from this source** **On**.
3. *(Manual path if you prefer to enable it ahead of time)*: Open **Settings → Apps → Special app access → Install unknown apps → Chrome** (or **Files by Google**) → toggle **Allow from this source** **On**.
4. Go back and tap **Install**.

---

### OnePlus (OxygenOS) / OPPO & Realme (ColorOS)
1. Open **Settings → Security & privacy → More security & privacy → Installation sources** *(on older OxygenOS: **Settings → Apps → Special app access → Install unknown apps**)*.
2. Toggle **On** for **Chrome** (or **My Files**).
3. Open your downloaded **`WellSync-vX.Y.Z.apk`** and tap **Install**.

---

### Motorola (My UX / Hello UI)
1. Open **Settings → Apps → Special app access → Install unknown apps**.
2. Select **Chrome** or **Files** and toggle **Allow from this source** **On**.
3. Open **Files → Downloads**, tap **`WellSync-vX.Y.Z.apk`**, and tap **Install**.

---

### Xiaomi / Redmi / POCO (HyperOS & MIUI)
1. Open **Settings → Privacy protection → Special permissions → Install unknown apps** *(or **Settings → Apps → Manage apps → Chrome → Install apps from unknown sources**)*.
2. Toggle **Allow from this source** **On**.
3. Xiaomi displays a **10-second security warning countdown** — check *"I'm aware of the possible risks"* and tap **OK** when the timer finishes.
4. Open **File Manager → Downloads** and tap **`WellSync-vX.Y.Z.apk`** → **Install**.

---

### Google Play Protect Prompt (All Android Devices)
When installing an app from outside the Google Play Store, Google Play Protect may display **"Unsafe app blocked"** or **"Unknown developer / Scan app"**:
- Tap **More details** → **Install anyway** (or **Scan app** → **Install**).
- This warning appears simply because WellSync is privately self-distributed rather than listed on Google Play. You can verify the APK's authenticity anytime using the SHA-256 checksum below.

---

## Automatic Updates with Obtainium (Optional, Recommended)

To get automatic update notifications and one-tap upgrades whenever a new WellSync APK is released:

1. Install **[Obtainium](https://obtainium.imranr.dev/)** on your Android phone (and allow Obtainium under **Install unknown apps**).
2. Open Obtainium → tap **Add App**.
3. Paste this URL as the App Source URL:
   ```text
   https://github.com/lanimret22-art/wellsync-releases
   ```
4. Tap **Add** → **Install**. Obtainium will automatically check for new signed releases and upgrade WellSync in place.

> **Built-in update alert:** Starting in `v0.9.0-beta`, WellSync also shows a top-of-screen **App Update** banner inside the app whenever a newer signed APK is published.

---

## First-Time Setup After Installing

1. Launch **WellSync** and sign in with your account credentials.
2. Tap **Connect HC** (or open **Settings ⚙ → Health Connect Sync…**) to grant **Google Health Connect** read permissions for Sleep, Blood Pressure, Heart Rate, Steps, Weight, SpO₂, and Glucose.
3. Once connected and paired, WellSync syncs automatically in the background roughly every 2 hours and whenever you open the app.
4. **Upgrading later:** Simply download and install the newer `WellSync-vX.Y.Z.apk` over your existing install — your login, server URL, and Health Connect permissions stay intact.

---

## Troubleshooting

| Issue | Fix |
|---|---|
| **"App not installed as package conflicts with an existing package"** | You have an older unsigned test build installed. Uninstall the old build once, then install the latest signed APK from this repo. All future signed releases will upgrade cleanly in place. |
| **"Blocked by Auto Blocker" (Samsung)** | Temporarily disable **Settings → Security and privacy → Auto Blocker**, install the APK, then re-enable Auto Blocker if desired. |
| **"Can't open file" when tapping from browser** | Open your phone's **Files** or **My Files** app, navigate to **Downloads**, and tap the `.apk` file from there. |
| **Health Connect button says unavailable** | On Android 8–13, install **Google Health Connect** from the Google Play Store first. On Android 14+, Health Connect is built into **Settings → Security & privacy → Privacy → Health Connect**. |

---

## Optional: Verify APK Integrity (SHA-256)

Every release includes a `SHA256SUMS.txt` file. To verify your downloaded APK matches the published hash:

- **Windows PowerShell:**
  ```powershell
  Get-FileHash .\WellSync-vX.Y.Z.apk -Algorithm SHA256
  ```
- **macOS / Linux:**
  ```bash
  sha256sum -c SHA256SUMS.txt
  ```
