# WellSync Changelog

All notable changes to the **WellSync** Android companion app and web dashboard are documented here.

> **Security & Privacy Note:** Public releases contain signed Android APKs, SHA-256 checksums, and user-facing release notes only — no source code, credentials, or personal health data.

---

## [Dashboard & Web Updates — Jan 02, 2027]
*(Delivered automatically to all web & Android app users)*

### Added
- **Unified Journal Manual Entry Hub & Reordered Navigation:** Moved **Journal** 2nd (after Overview) and **Recommendations** 3rd, consolidated all manual entry widgets (Check-In, Feelings Diary, On-Demand Dose, Incident, Food, Meds/Protocol, Labs, Photos) onto **Journal** with a quick-jump bar and collapsible drawers, and refocused **Sleep**, **Vitals & Activity**, **Food & Diet**, **Meds & Supps**, and **Labs & Tests** on graphs, trends, and topic-specific observations & recommendations.
- **On-Demand / Extra-Dose Medicine (`+ Dose`) & Compact Mobile Top Bar:** Added 2-tap rescue/extra-dose logging (`+ Dose` modal in the top bar, Journal card, Meds & Supps usage summary, Doctor Visit Summary, and ZIP export) and converted mobile top-bar quick-log shortcuts (`+ Food`, `+ Check-In`, `+ Dose`, `+ Incident`) to compact icons so all actions fit cleanly on small screens.
- **Mental Health & Feelings Diary:** Added a low-friction diary on **Journal** with 1-tap mood, stressor, and coping tags, optional mental load slider, and optional private reflection notes (raw diary text stays private and is stripped from outbound cloud AI by default while structured tags tailor correlations and recommendations).
- **Personalized FODMAP Trigger Breakdown, Avoidances & Minimizable Diet Sections:** Added individualized FODMAP subgroup & specific ingredient tolerance analysis (Fructans, Lactose, Excess Fructose, GOS, Polyols), a dedicated non-allergy **Avoidances** section (Alcohol, Caffeine, Added Sugar, Artificial Sweeteners, Spicy, Histamine, etc.), and collapsible diet profile cards (auto-minimized on mobile).
- **Trigger Rule-Out Experiments & Mental Health Recommendations:** Expanded **Recommendations** with **How to Improve Results & Rule Out Triggers** (near-threshold exposure counts, overlapping FODMAP isolation steps, data gaps) and supportive, non-diagnostic **Mental Health & Stress Resilience** guidance.

---

## [Dashboard & Web Updates — Dec 31, 2026]
*(Delivered automatically to all web & Android app users)*

### Added
- **Centralized Outbound LLM Egress Boundary:** Routed all Gemini API callers through a single centralized de-identification wrapper (`llm_egress`) that scrubs PII/dates across every text prompt part while preserving binary image/audio media attachments.
- **Versioned Report & Correlation Contracts:** Stamped internal `report_schema_version` and `correlation_engine_version` identifiers on printable **Doctor Visit Summary PDFs**, clinician summary responses, and account ZIP exports (`summary.json`).
- **Canonical Health Privacy & Account Deletion Routes + Store Build Flag:** Added public `/health-privacy` and `/delete-account` pages linked from Sign-In and Help, plus an Android store-build flag (`IS_STORE_BUILD`) that automatically hides sideload/GitHub APK updater prompts in store releases.
- **Zero-PHI Workflow Friction Counters:** Added coarse, daily aggregated counters (no user ID, profile ID, or IP) with strict allowlist validation to track `<15s` check-in completion, **"Help me do this"** guide opens/skips, and Doctor PDF exports.
- **Plain-Language Confidence & Confounder Notes:** Added clinician-friendly data-quality caveats (sample size, missing CPAP, partial sync gaps, overlapping sleep trackers, and recent protocol/dose changes) alongside correlation results and inside the **Doctor Visit Summary PDF**.
- **Local-Only Encrypted Symptom Photos:** Added an on-device AES-256-GCM encrypted symptom photo vault (`IndexedDB` + non-extractable Web Crypto key) under **Journal & Effects** that strips EXIF/GPS metadata, opens the built-in PHI blackout redactor before saving, never uploads photos to servers or cloud AI, and supports opt-in attachment to the printable **Doctor Visit Summary PDF** plus local HTML export.
- **Printable PDF Privacy & Redaction Summary:** Added a dedicated **Privacy & Redaction Summary** block to the **Doctor Visit Summary PDF** detailing active AI mode (100% Local vs. Anonymized Cloud AI), stripped free-text/ZIP fields, relative date-shifting, 30-day raw upload cleanup, and local-only photo handling.
- **Clickable "Help me do this" Guides:** Added step-by-step guided modals across Health Connect sync, Sleeptracker-AI & CPAP/myAir imports, lab uploads, and manual check-ins/incidents with **"Skip for now (mark as missing)"** toggles and clear reminders never to paste passwords, tokens, or unredacted PHI into bug reports.
- **Account Security, Session Revocation & Permanent Deletion:** Added active session management (per-device revocation, **Sign Out Other Devices**, and automatic other-session revocation on password change), a per-user **Security Audit Log**, and a **Delete Account Permanently** workflow (with pre-delete ZIP export shortcut, password confirmation, and complete data/raw-file cleanup) under **Settings (⚙) → Customize & Account…**.
- **Cloud & SSO Readiness (PostgreSQL RLS, `user_identities` & 30-Day Raw Payload TTL):** Added the `user_identities` table prepped for Google & Apple Sign-In, enabled PostgreSQL Row-Level Security (`wellsync_tenant_isolation`) across all user-scoped tables, and added automated 30-day rolling cleanup for processed `/data/raw` payloads plus expired session/audit log pruning in the background worker.
- **Condition-Based Incident Quick Links:** Added an optional **Medical Conditions** selector under **Settings (⚙) → Customize…** and a dynamic **"Quick-Log for Your Conditions"** chip bar at the top of the Incident Tracker (with automatic fallback suggestions from active check-in metrics, medication purposes, and allergies) so common attacks, flares, and outbreaks can be pre-selected in one tap.
- **Incident, Outbreak & Attack Tracker:** Users can now log specific health incidents (migraine attacks, skin outbreaks/hives, GI/IBS flares, asthma attacks, joint flares, panic attacks, allergy flares, reflux, palpitations, cold sores, or custom incidents) in real time or retroactively via the new top-bar **`+ Incident`** button or **Journal & Effects** tab, with 1–10 severity, optional duration, suspected triggers, and notes.
- **Incident Correlations, Doctor Brief & Export:** Extended the cross-domain correlation engine to analyze incident types against same-day and prior-day foods, biometrics, sleep, check-ins, and silent local weather (behind strict minimum-sample gates), and added logged incidents to **Doctor Visit Summary**, sample Demo data, and ZIP exports (`incidents.csv`).
- **Read-Only Demo Profile for Testers:** Signed-in non-admin testers can now switch to the sample **Alex (Demo)** profile via the top-bar profile switcher to explore populated dashboards, charts, labs, medications, food logs, and the Doctor Visit Summary in a safe, read-only environment without affecting their own data.
- **Server-Enforced Read-Only Protection:** Blocks edits, deletions, exports, and AI force-refreshes while exploring Demo mode, displays a clear **Read-Only Demo** banner with a one-click return button, and preserves full Demo management/reset controls for admins.

### Improved
- **Vendor-Agnostic Device UI & Source Aliases:** Replaced single-brand UI labels, source dropdowns, Help-Me guides, empty states, guided tour copy, and privacy notice text with vendor-agnostic **Sleep / Bed Sensor** and **CPAP / Sleep Apnea** terminology while keeping full backwards compatibility for existing ingested records and adding `sleep_sensor` / `cpap` backend aliases.
- **Multi-Vendor Device Setup Guides in FAQ:** Expanded **Apps, Devices & Syncing** in the in-app FAQ with setup and export instructions across wearables & smart rings (Samsung, Fitbit/Pixel Watch, Oura, Garmin, WHOOP, Ultrahuman, Apple Watch), smart beds & sleep sensors (Eight Sleep, Sleep Number, Withings, Sleeptracker-AI), CPAP platforms (ResMed myAir, Philips DreamMapper, Fisher & Paykel SleepStyle, OSCAR), and BP monitors, smart scales, and CGMs.
- **Plain-Language Privacy & Security FAQ:** Rewrote the in-app **Privacy & Security** FAQ in everyday language covering strict cross-user/admin isolation, AI note-stripping & date-shifting, 30-day raw file cleanup, Active Sessions & Security Log, Android Biometric App Lock, ZIP export, and Permanent Account Deletion.

### Fixed
- **Stronger AI Payload De-Identification (Note Stripping & Relative Date-Shifting):** Updated the outgoing AI anonymizer to exclude user-authored free-text `notes` and location/ZIP fields by default and shift exact calendar dates into relative offsets (`Today`, `Day -1`, `Day -14`, redacting DOB-era dates) before any prompt leaves the server — preserving full trend/interval accuracy while breaking timeline-linkage re-identification.
- **Compact Mobile Top Bar (Moved Help into Gear Menu):** Moved the **Help & Guides** menu (**Getting Started**, **FAQ**, **Take Guided Tour**, **Privacy/Terms**) into a collapsible submenu inside the Settings (`⚙`) gear menu so `+ Food`, `+ Check-In`, `+ Incident`, Profile, Refresh, and Settings fit comfortably on small mobile screens.
- **Uniform Check-In Slider Alignment & Color:** Unified all Symptom & Wellness Check-In sliders to the same primary teal accent color (fixing the dark/black Bloating slider in light mode) and bottom-aligned range bars inside equal-height cards so every slider sits on the exact same horizontal level regardless of title wrapping.
- **Demo Read-Only Preview for `+ Food` & `+ Check-In` + Check-In Modal Polish:** Kept `+ Food` and `+ Check-In` visible in read-only Demo mode so testers can preview the logging screens (with disabled save buttons and a read-only preview banner), removed the out-of-place Diet & Trigger tags from the Quick Check-In popup modal, and raised info-popover `z-index` (`1750`) so `i` help popovers always appear above modal dialogs.
- **ZIP-Code-Only Background Weather Setup:** Simplified the Customize background weather field to accept just a 5-digit ZIP / postal code (no city required) with dedicated US ZIP lookup (`zippopotam.us`) and US-preferred Open-Meteo fallback so every ZIP resolves reliably.
- **Strict Cross-User Privacy Isolation (Including Admin):** Removed admin ability to list or switch into other real users' profiles — both admins and standard users can now only view their own dataset and the sample **Alex (Demo)** profile (read-only for testers, editable/resettable for admins).
- **Clearer Sign-In & Invite-Only Registration Flow:** Opening an `?invite=` link now shows only the dedicated **Create Account** form with an invitation banner (and a quiet *Already have an account?* link), while the standard sign-in page separates **Sign In**, **Create Account**, and **Reset Password** into three distinctly bordered tabs and framed form panels with crisp contrast in both light and dark themes.
- **Canonical Public URL for Invite & Sync Links:** Added an optional `PUBLIC_BASE_URL` server setting so copied invite links and ingest endpoints always use the public HTTPS address rather than a local LAN or tailnet IP when the admin is connected locally.

---

## [v0.9.1-beta] — 2026-12-31
*(Signed Android Companion Beta APK · `versionCode 20901` — upgrades cleanly in place over `v0.9.0-beta`)*

### Added
- **Optional Android Biometric App Lock:** Added native `BiometricPrompt` lock gating (Fingerprint, Face Unlock, or device PIN) on app launch and after returning from >60s in the background, toggleable under **Settings (⚙) → Customize & Account… → Biometric App Lock (Android)**.
- **Native Android PDF & Print Support:** Added a native `PrintManager` bridge (`printHtml`) so tapping **Print / Save as PDF** inside **Doctor Visit Summary** launches Android's built-in Print / Save as PDF dialog directly.
- **Health Connect Timezone Offsets:** Included `startZoneOffset` and `endZoneOffset` in synced sleep sessions so late-day sessions map cleanly to the correct local calendar date.

### Fixed
- **Eliminated Post-Sync Blank Screen & Scroll Jump:** Replaced the post-sync `webView.reload()` call in `MainActivity.kt` with a silent in-place `window.onNativeSyncComplete()` refresh (`loadAll({ background: true })`), keeping your scroll position and current tab completely steady when background Health Connect syncs finish.

---

## [Dashboard & Web Updates — Dec 30, 2026]
*(Delivered automatically to all web & Android app users)*

### Improved
- **Calm Brand Refresh & Dial-Driven Overview (`@wellsync` Marketing Strategy Alignment):**
  - Updated Sign-In tagline to *"Turn your daily health data into clearer conversations with your doctor."*
  - Replaced text-heavy Overview cards with calm, color-coded SVG radial dials (**Health Pulse** stat dials + 3-column **Weekly Digest**, **Med Safety & Intel**, and **Wins & Next Steps** status dials) where detailed narratives and context live cleanly behind hover popovers and click-to-open full detail views (**Full Analysis →**, **Full Check-In →**, and target tabs).
- **Persistent Top-Bar Quick-Log Buttons (`+ Food` & `+ Check-In`):**
  - Added compact **+ Food** and **+ Check-In** shortcuts to the top bar across every tab; **+ Food** jumps directly to meal/barcode entry and **+ Check-In** opens the live Symptom & Wellness Check-In widget in a quick modal from any page without losing your place.
- **Mobile Animated Swipe Tab Navigation & Topbar Fit:**
  - Upgraded mobile touch-swipe navigation to a 60fps side-by-side dual-panel drag engine (`passive: false` + `requestAnimationFrame` GPU `translate3d`), tracking `activeTouchId` (ignoring accidental right-palm touches), completing bezel-edge `touchcancel` swipes past threshold, and auto-clearing stale transforms so panels never stick mid-drag.
  - Converted **Recent & Favorite Meals** on **Food Log & Nutrition Lookup** into a compact single-line dropdown + `1-Tap Log` button to save vertical space.
  - Moved the **Live** status pill next to the hamburger menu on mobile and tightened row-2 action buttons (`+ Food`, `+ Check-In`, profile avatar, Refresh, `?`, `⚙`) so every topbar icon fits cleanly without clipping on phone screens.
- **Streamlined Settings (`⚙`), Customize, and New Help (`?`) Menu:**
  - Added a dedicated **Help (`?`)** menu in the header housing **Getting Started**, **FAQ**, **Take Guided Tour**, and public **Privacy** / **Terms** links.
  - Moved **Change Password**, **Download All My Data (ZIP)**, and **Remove All My Data** into **Customize & Account…** (`Account & Data` section), keeping the **Settings (`⚙`)** menu concise and uncluttered.

### Fixed
- **Mobile Widget Swipe, Client Update Detection & Silent Android Sync Refresh:**
  - Reduced server-side `/v1/client/latest-release` cache TTL from 6 hours to 10 minutes and added live `?force=true` check whenever opening **Settings (⚙) → Health Connect Sync…** so newly published Android beta releases surface immediately.
  - Scoped horizontal scroll-yield checks strictly to `.table-wrap` and `.metric-switcher`, applied `touch-action: pan-y` across cards, radial dials, and SVG charts, and suppressed stray post-swipe clicks (`320ms`) so swiping with your finger on any widget works smoothly.
  - Replaced `webView.reload()` after Android Health Connect sync in `MainActivity.kt` with silent in-place `window.onNativeSyncComplete()` (`loadAll({ background: true })`) to eliminate the blank reload & scroll-to-top jump on launch (activates in next APK release; web scroll-position preservation added immediately).

---

## [Dashboard & Web Updates — Dec 29, 2026]
*(Delivered automatically to all web & Android app users; Android Biometric Lock activates in the next APK release)*

### Added
- **Robust Dietary Structure (Allergies/Intolerances + Specific Diet Plans):**
  - Separated **Allergies & Intolerances** from **Active Diet Plans** on **Food Log & Nutrition Lookup** with one-tap quick toggles for `Low-FODMAP`, `Paleo`, `Vegan`, `Vegetarian`, `Pescatarian`, `Keto / Low-Carb`, `Mediterranean`, `DASH / Low-Sodium`, `Low Cholesterol`, `Whole30`, `Anti-Inflammatory`, `Halal`, and `Kosher`.
  - Added deterministic diet-plan conflict evaluation in `app/analytics/food_analyzer.py` and automatic schema migration (`018_diet_plans_and_barcode_method.sql`, applied automatically on startup).
- **1-Tap Recent & Favorite Meals + Zero-AI-Cost Barcode Scanner:**
  - Added `GET /v1/food-logs/frequent` and a **1-Tap Recent & Favorite Meals** strip on **Food Log & Nutrition Lookup** so repeat meals log in a single click (`input_method: "quick"`).
  - Added a 4th **Barcode** tab powered by the free public OpenFoodFacts v2 API (`GET /v1/food/barcode/{code}`, cached 30 days in `ai_lookup_cache` with zero AI cost, works even in 100% Local Mode) with live camera scanning (`BarcodeDetector`) and manual UPC/EAN entry fallback, automatically checking all allergies and active diet plans.
- **Interactive Lab Biomarker Trend Graphs:**
  - Added a **Lab Biomarker Trends** SVG chart card to **Labs & Tests** featuring marker selector pills, shaded green normal reference bands (`ref_low`–`ref_high`), flag-colored data points, vertical protocol-change timeline lines, unified tap/hover detail popups (`bindChartTooltip`), and row-click jump from Lab History.
- **One-Click Doctor Visit Summary (Printable PDF):**
  - Added `GET /v1/export/clinician-summary?days=90` and a **Doctor Visit Summary (Printable PDF)** modal accessible from **Overview**, **Settings (⚙)**, and the mobile navigation drawer with selectable `30D`/`90D`/`180D` windows, section checkboxes (Sleep & Vitals, Labs, Meds & Audit, Diet & Allergies, Protocol & Clinician Questions), and clean print/PDF export with non-diagnostic framing.
- **Weekly & Event-Driven Digest Check-In UI:**
  - Wired `GET /v1/digests/latest` and `POST /v1/digests/evaluate` directly to the deterministic `should_trigger_digest()` evaluator, `build_digest_payload()`, and `digest_runs` table, surfacing a calm **Weekly & Event-Driven Check-In** card on **Overview**.
- **Full User Data Export (ZIP) & Public Legal Pages:**
  - Added `GET /v1/profile/export` and **Settings (⚙) → Download All My Data (ZIP)** to export a strictly user-scoped ZIP archive of CSV tables, `summary.json`, `ai_reports.json`, and `README.txt` (excluding all passwords, tokens, and recovery hashes).
  - Added public standalone **Privacy Policy** (`/privacy`) and **Terms of Use** (`/terms`) pages linked from the Sign-In/Registration screen and **Settings (⚙)**.
- **Android Biometric App Lock (Ready for Next APK Release):**
  - Added `androidx.biometric:biometric:1.1.0`, `SyncPrefs.biometricLockEnabled`, `BiometricPrompt` lock gating on cold start / >60s background return, and native WebView bridge controls wired to **Settings (⚙) → Customize… → Biometric App Lock (Android)**.
- **Cross-Domain Data Correlations Engine (Food Journal + Biometric Devices + Check-Ins + Silent Local Weather & Humidity):**
  - Expanded `compute_health_correlations()` (`app/analytics/correlations.py`) to correlate logged foods, allergens, High-FODMAP triggers, recurring dishes, daily nutrition totals (sodium, saturated fat, sugar, fiber, calories), Quick Check-In diet/lifestyle tags, custom symptom metrics (e.g., Headaches, Fatigue, Bloating / GI), synced biometric device metrics (sleep stages/score, HRV, resting HR, BP, steps, SpO₂, blood glucose, CPAP AHI), and optional silent **Local Weather & Humidity** (temperature, daily temperature swing, relative humidity, barometric pressure, day-over-day barometric pressure drops, and precipitation via free Open-Meteo with coarse ~1 km city-level coordinates cached for 6 hours — never displayed as a weather widget on the dashboard) across same-day and next-day (`t+1`) windows.
  - Added an optional **Background Weather & Humidity (Correlations Only)** city/ZIP or 1-tap coarse city selector under **Settings (⚙) → Customize…** (plus optional `WEATHER_LAT` / `WEATHER_LON` server defaults).
  - Enforced strict data-sufficiency & statistical significance thresholds (≥ 5 trigger days, ≥ 5 baseline days, ≥ 14 total comparison days with Welch `|t| ≥ 2.0` for food/tag exposures; ≥ 8 paired days with `|r| ≥ 0.45` and `|t| ≥ 2.2` for continuous links), displaying a clear "Correlation data is not available yet" notice where correlations appear until sufficient paired data is logged.
  - Added plain-English **Observed Data Correlations** directly inside **Recommendations** (as both a dedicated correlation card and tailored Wins / Next Steps), **Doctor Visit Summary** (dedicated toggleable section in modal preview + printed PDF/HTML + automatic clinician discussion questions), **Overview**, and **Journal & Effects**.
- **Updated Getting Started Guide, FAQ & Repository READMEs:**
  - Documented all new features across **Settings (⚙) → Getting Started** and **Settings (⚙) → FAQ**, including Allergies vs. Specific Diet Plans, 1-Tap Recent Meals, Zero-AI OpenFoodFacts Barcode Scanner, Lab Biomarker Trend Graphs, PHI Blackout Redactor, Weekly & Event-Driven Digests, Cross-Domain Correlations (including silent local weather/humidity & sufficiency thresholds), Doctor Visit Summary (PDF/HTML), Full Data Export (ZIP), 100% Local AI Mode, Password Recovery Codes, and Android Biometric App Lock.
  - Refreshed `README.md`, `docs/RELEASES_README.md` (synced automatically to `wellsync-releases/README.md`), and `.env.example` to reflect the full WellSync architecture, modules, and configuration options.

### Fixed
- **Doctor Visit Summary Print / Save as PDF & Cached Safety Questions:**
  - Replaced popup-dependent printing (`window.open`) with popup-blocker-proof hidden `<iframe>` printing, added a **Download Printable File** (`.html`) button and auto-retry on network errors, and wired native Android `PrintManager` (`printHtml`) for the next APK release.
  - Fixed `PostgresIngestRepository.get_regimen_safety()` when called without a fingerprint so cached medication safety clinician questions are included in the Doctor Visit Summary.

---

## [Dashboard & Web Updates — Dec 28, 2026]
*(Delivered automatically to all web & Android app users — no APK update required)*

### Added
- **Image & PDF PHI Privacy Guardrails (EXIF/Metadata Stripping & Blackout Redactor):**
  - Added a zero-dependency server-side media sanitizer (`app/analytics/media_sanitizer.py`) that automatically strips embedded JPEG EXIF/GPS/XMP/COM segments, PNG text/EXIF chunks, WebP EXIF/XMP metadata, and PDF author/title/XMP fields before any lab screenshot, PDF, medication label, or meal photo is sent to Gemini Vision.
  - Removed `prescriber` and `pharmacy` fields from medication label AI extraction so provider and pharmacy details are never extracted or sent back by external Vision calls.
  - Added an interactive touch- and mouse-friendly **Redact / Black Out PHI** canvas editor on **Labs & Tests** and the **Medication Label Scanner** with drag-to-blackout boxes, a one-tap **Mask Top Header (18%)** shortcut, Undo/Clear, and client-side EXIF removal on apply.
- **Explicit Privacy Consent, Local-Only AI Toggle & One-Time Password Recovery:**
  - Added idempotent database migration (`016_consent_and_recovery_codes.sql`) with automatic startup schema enforcement, recording consent timestamps (`tos_accepted_at`, `privacy_accepted_at`, `consent_version`), per-user `ai_consent_enabled`, and SHA-256 hashed single-use `password_recovery_codes`.
  - Added a **Privacy & AI Processing** control in **Settings (⚙) → Customize…** (**Allow Anonymized Gemini AI Analysis**) plus an informational-use & privacy acknowledgement on account registration; turning off external AI runs WellSync 100% locally with zero external Gemini calls.
  - Added a rate-limited **Forgot Password?** recovery flow on Sign In (`WR-XXXX-XXXX` single-use 24-hour codes) paired with an admin recovery code generator inside **Manage Invites**, automatically invalidating prior sessions on password reset.
- **Weekly & Event-Driven Digest Foundations (Schema, Gating & Payload Serializer):**
  - Added idempotent database migration (`015_digest_runs_and_med_intervals.sql`) introducing `digest_runs` (keyed by `(profile_id, period_type, period_key, trigger_reason)` + SHA-256 `idempotency_key`), effective-dated `medication_intervals` (`start_date`, `end_date`, `dose`, `change_type`), and per-user `llm_usage_ledger` accounting — keeping `raw_ingest_batches` and `metric_observations` separate so 48-hour grace reconciliations never mutate sent digests.
  - Added pure-Python deterministic `should_trigger_digest()` evaluator (`app/worker/digest_gate.py`) with Spearman rank correlations (`r_s`), lag offsets (`t0`–`t-2d`), data-quality flags (`missing_cpap`, `partial_sync`, `split_session`), medication stabilization windows, 48-hour cooldowns, monthly extra-run caps, and duplicate-retry idempotency before any LLM call.
  - Added compact PII-free digest payload serializer (`app/worker/digest_payload.py`) separating operational `ntfy` sync-gap alerts from narrative digests, plus centralized parameterized `LLMConfig` (`GEMINI_MODEL`, `GEMINI_MODEL_TIER`, `GEMINI_THINKING_BUDGET`, `GEMINI_USE_BATCH_API`).
- **All Tracked Vitals & Activity Graphs:** The **Vitals & Activity** tab now automatically renders individual trend graphs (with latest, average, min–max range, sample size `n=`, and hover tooltips) for every synced metric that has data — including Steps, Active Calories, Distance, Total Calories, Hydration, Heart Rate, Resting Heart Rate, HRV, SpO₂, Respiratory Rate, Body Weight, Body Fat %, Blood Glucose, Body Temperature, VO₂ Max, and any additional synced biometric series.
- **Nutritional Trends & Breakdown Graphs:** Added 4 interactive daily nutrition graphs below the Food Log on **Food Log & Nutrition Lookup** — Daily Calories (with rolling 7D average), Daily Fats & Saturated Fat, Daily Cholesterol (with 300 mg reference line), and FODMAP & Dietary Conflict exposure.
- **Combined Meds & Supps + Med Intel:** Merged **Med Intel** directly below your regimen list inside **Meds & Supps**, and added a **Risky & Relevant Med Intel Alerts** flag section inside the top Safety Screen card so clicking any active FDA recall, boxed warning, or safety study jumps directly to and expands its full details below.
- **Mobile Client Update Alert Banner:** Added a top-of-screen pop-up notification inside the Android companion app whenever a newer signed WellSync APK is published, with a direct download link and per-version dismiss.
- **Live "Updating…" indicators:** Dynamic dashboard sections (Highlighted Stats, AI Health Insights, Medication Watchlist, Recommendations, Tracked Vitals, Journal Highlights, and Nutrition Trends) now show a subtle pulsing **Updating…** pill while fresh data loads in the background.
- **Multi-brand Android sideloading guide & "How-to install" links:** Added step-by-step beta sideloading instructions (clarifying that sideloading is temporary until Google Play Store launch) for Samsung Galaxy (including Auto Blocker), Google Pixel, OnePlus / OPPO / Realme, Motorola, Xiaomi / HyperOS / MIUI, Google Play Protect prompts, Obtainium auto-updates, and SHA-256 verification, plus **How-to install** buttons beneath every Android download link in the app.
- **Mobile header stacking:** Positioned the active tab name (e.g., *Overview*) directly below the **WellSync** name and logo on mobile screens.

### Improved
- **Merged Digestive Check-In Metric:** Removed the separate **IBS / Abdominal Pain** check-in option and merged it into the more general **Bloating, Gas & Abdominal Discomfort** (`0–10`) metric, automatically migrating existing profile configurations and preserving all historical digestive check-in scores and correlations without data loss.
- **Non-diagnostic informational framing:** Softened clinical phrasing across recall popovers, recommendations, and medication screening (*Relevance & Discussion Summary*, *Entry & Label Verification Checks*, and *Discuss with Pharmacist*) to reinforce informational clinician-review guidance.
- **Plain-English data tags & chart labels:** Replaced raw internal tags (like `missing_vitals`, `partial_sync`, `missing_stages`) with friendly descriptions (*No overnight vitals*, *Partial data*, *Stages unavailable*), and replaced statistical shorthand (`n=6`, `r_s=`, `t-2d..t0`, `±14d`) with everyday labels (*6 readings*, *14 days before vs. after*, *Moderate link*).
- **Navigation order:** Moved **Recommendations** right after **Journal & Effects**, and moved **Labs & Tests** to the end of both desktop and mobile navigation menus.
- **Health Connect Sync client download & version status:** Moved the Android Companion App download box (with Copy URL, Download Latest APK, **How-to install**, and installed vs. latest app version indicator) from **Customize…** into **Settings (⚙) → Health Connect Sync…**, and simplified **Sync HC Now** to **Sync Now**.
- **Med Intel dismissals & High-Concern Safety Screen:** Added quick **Dismiss** buttons to all Med Intel alerts (recalls, dosage checks, interactions, FDA boxed warnings, and studies), and limited top Safety Screen banners strictly to **High Concern** alerts with a jump link to Med Intel for lower-concern items.
- **Renamed Food tab:** Updated **Food & Diet** to **Food Log & Nutrition Lookup** across navigation, mobile drawer, tour, and guides.
- **Persistent active tab on refresh:** Refreshing the page or pulling to refresh now keeps you on the tab you were viewing instead of jumping back to Overview.
- **Instant load with zero layout shift:** Displays your last rendered stats and insights immediately while fresh data syncs in the background.
- **Cleaner mobile header:** Tab name now sits cleanly next to the hamburger menu on the left, with the WellSync mark and wordmark aligned on the right.
- **Minimized logs with 10-row paging:** All logged tables (Sleep Sessions, Vitals Readings, Clinical Labs, Food Log, Protocol History, Check-In History, and Ingest Batches) start collapsed by default and display the latest 10 entries with **Show 10 More / Show All** controls.
- **Streamlined data entry:** Moved manual Clinical Test Result entry and Medication/Supplement entry (plus bottle label scanning) under **Ingest & Auto-Sync**, with direct quick-add links on **Labs & Tests** and **Meds & Supps**.
- **Journal & Effects upgrades:**
  - Added a 4-card **Journal Highlights** strip at the top.
  - Added interactive **Check-In Metrics Trend Graphs** for every logged symptom and wellness metric (core + custom).
  - Kept medication logging exclusively in **Meds & Supps** (Journal protocol anchors focus on Supplements, Diet, and Lifestyle).
- **Consolidated Med Intel priority view:** Unified FDA Recalls, Dosage Checks, Interactions, Medication Profiles, and Peer-Reviewed Studies into a single expandable list with compact 2-line previews sorted by highest risk and relevance first.

### Fixed
- **Interactive hover & tap-to-pin chart popups:** Unified all 15 SVG charts under `bindChartTooltip()` so desktop hover displays fluid tooltips, clicking/tapping any chart bar or point opens a pinned detail popup with a dedicated `×` close button (without being dismissed by Sleep Inspector redraws), and tapping `×`, tapping outside, tapping the same bar again, scrolling, switching tabs, or pressing `Escape` dismisses it cleanly within phone viewports.
- **Health Connect Sleep Scores & Local Timezone Wake Dates:**
  - Added a deterministic **WellSync Composite Sleep Score (0–100)** in `HealthConnectConnector` (weighted from total sleep duration, sleep efficiency %, and restorative Deep + REM balance, preserving explicit vendor scores when provided) so newly synced Android Health Connect nights update **Avg Sleep Score**, the Sleep Score trend chart, and nightly rings automatically.
  - Added idempotent backfill migration (`017_backfill_hc_sleep_scores.sql`, applied automatically on startup) to compute sleep scores for existing Health Connect nights that previously stored `NULL`.
  - Fixed `_local_wake_date()` in `HealthConnectConnector` (and added `startZoneOffset`/`endZoneOffset` in `HealthConnectSyncManager.kt`) to honor device zone offsets and the server's configured `TZ` so late-afternoon sessions stay on the correct local calendar date.
- **UI contrast, responsive layout, chart & data-consistency polish (verified via browser simulation):**
  - Fixed invisible white-on-white **Recommendations** hero heading and pale-mint active tab/dropdown/mobile-drawer text contrast in **Linen Light** theme.
  - Styled `<input type="number">`, `<input type="url">`, `<input type="email">`, `<input type="search">`, and `<textarea>` uniformly across both Linen Light and Bedside Night themes (fixing the bright-white Server URL input in Health Connect Sync, raw Lab reference-range inputs, and narrow Food Log textarea), and fixed mid-word URL wrapping.
  - Fixed the mobile (`390px`) slide-over navigation drawer horizontal scrollbar and squished close (`×`) button, kept 4-card KPI grids symmetrical (`4×1` or `2×2`), tightened desktop 8-tab navigation spacing at `1280px`, prevented penultimate chart x-axis date tick collisions across all SVG charts, kept Protocol History dates on one line, and toggled collapsible table hints between *Click to expand* and *Click to collapse*.
  - Standardized **Recent Vitals & Activity Readings** table units (`lb`, `°F`, `mi`) to match Vitals cards and graphs, sorted **Symptom Check-In History** strictly newest-first by timestamp, upgraded offline local food fallback to split multi-item meals (e.g., *"2 scrambled eggs and toast"*) with toast/sourdough gluten detection, and fixed demo sleep-efficiency flagging so `"low_efficiency"` only applies below 70%.
- **Linen Light popover & tooltip contrast:** Replaced remaining hardcoded dark-mode pastel/white text colors inside hover popovers, chart tooltips, detail panels, and delete confirmation modals with accessible theme-aware tokens (Deep Teal `#0F766E`, dark slate `#0F172A`, and crimson/amber inks on Linen Light) and prevented native browser `title` tooltips from overlapping styled check-in popovers.
- **Overnight Sleep Stages & Heart Rate chart (formerly Epoch Vitals Timeline):** Rebuilt into a clean 4-lane sleep stage hypnogram (*Awake / REM / Light / Deep*) with proportional stage bars, interactive hover tooltips, optional heart rate overlay, and evenly spaced non-overlapping clock labels.
- **Overview AI badge text:** Removed the misleading `Local Analytics (Set GEMINI_API_KEY)` developer label when showing baseline summaries during refresh cooldowns, displaying **WellSync Summary** instead.
- **Eliminated random `429` errors on Recommendations and AI views:** Automatic page/tab loads now gracefully serve the latest cached analysis or statistical baseline during cooldowns instead of showing an error screen, with a 15-minute cooldown preventing fallback retry storms.
- **Customize modal scrolling:** Removed nested scroll containers so all Overview Highlighted Stats and all 17 Wellness Check-In options scroll smoothly on phones and desktop.

---

## [v0.9.0-beta] — 2026-12-28
### Added
- **Built-in App Update Detection:** Exposes the installed WellSync Android version (`appVersion` / `appVersionCode` and `WellSyncAndroid/<version>` User-Agent) to the dashboard so the top-of-screen **App Update** banner automatically notifies you whenever a newer signed beta APK is published and clears once upgraded.
- **Sub-1.0 Beta Versioning:** Standardized beta release numbering to `v0.9.x-beta` ahead of the `v1.0.0` Google Play Store launch, using a strictly monotonic `versionCode` (`20900+`) so all existing signed installs upgrade cleanly in place without uninstalling or re-pairing Health Connect.

---

## [v0.8.0-beta] — 2026-12-27
### Fixed
- **Android Food Journal (and Lab / Label) camera capture:** Switched to Android's native `TakePicture` contract with proper runtime `CAMERA` permission handoff and Android 11+ `<queries>` camera visibility so tapping **Take Photo (Camera)** opens the system camera reliably on Android 11–15 devices.
- **Mobile Highlighted Stats overlap:** Stacked card titles above status badges on narrow screens so long pills (e.g., Blood Pressure stage, Out-of-Range Labs, Steps) never overlap card headings.
- **Two-row mobile top bar:** Switched to the compact WellSync mark-only icon on phones to prevent page title truncation.

### Added
- **Dynamic Overview Highlighted Stats:** Automatically surfaces up to 6 stat cards based on what data you actually sync (Sleep, Sleep Score & HRV, Blood Pressure, Steps, Heart Rate, Weight, Blood Glucose, SpO₂, Wellness Check-In, Daily Nutrition, Clinical Labs, Active Regimen), with the option to pin up to 6 favorites in **Settings → Customize…** while remaining slots auto-fill.

---

## [v0.7.0-beta] — 2026-12-27
### Added
- **First persistent-key signed public beta release** (`SHA256SUMS.txt` + signed APK) with automatic strictly-increasing `versionCode` so all future releases upgrade cleanly in place without uninstalling or re-pairing Health Connect.
- **General `Customize…` modal & first-login onboarding:** New accounts can choose **1 to 6 numeric scores** from a 17-metric pre-defined catalog (including Headaches / Migraine, Bloating, Acid Reflux, Nausea, Fatigue, Brain Fog, Dizziness, Muscle Soreness, Back/Neck Pain, Breathing/Congestion, Anxiety, and Overall Recovery alongside Joint Pain, IBS Pain, Energy, Stress, and Mood).
- **Dedicated Health Connect Sync popup in Settings (⚙):** Once Health Connect is connected and paired, the top native Android sync bar hides automatically and sync status, manual 7D/30D sync buttons, permissions, and server URL settings live cleanly inside **Settings (⚙) → Health Connect Sync…**.
- **Decluttered top bar:** Moved Day/Night theme toggle into Settings and replaced the Refresh button text with a compact spinning refresh icon.

---

## [v0.6.0-beta] — 2026-12-27
### Added
- **WellSync brand artwork:** Wired high-resolution interlocking wave-mark PNG assets across the web navbar, login screen, PWA manifest, browser favicons, `ntfy` badges, and Android adaptive launcher icon (padded within Android's 66dp safe zone).

---

## [v0.5.0-beta] — 2026-12-27
### Added
- **WellSync Brand Retheme (`@wellsync`):**
  - Centralized design tokens (`#0F766E` Deep Teal, `#5EEAD4` Soft Sage, `#F8FAFC` Linen Light default canvas, and `#0B1717` / `#102422` low-glare Bedside Night mode).
  - `Plus Jakarta Sans` headings, `Inter` body text, and `IBM Plex Mono` (`tabular-nums`) for all telemetry, lag offsets, sample sizes (`n`), `AHI`, and `r_s`.
  - Subtle shaded protocol windows, data-quality flags (`missing_cpap`, `partial_sync`, `split_session`), and clinician-ready non-diagnostic framing on charts and weekly digests.

---

## [v0.4.0-beta] — 2026-12-27
### Changed
- **Rebranded to WellSync** across the web dashboard, notifications, invite codes (`WS-XXXX-XXXX`), and Android companion app (`com.wellsync.app`).
- **Onboarding & Help:** Added a first-launch interactive Guided Tour, a **Getting Started** guide, and a searchable **FAQ** under the Settings (⚙) menu.
- **Clipboard & modal polish:** Added cross-browser clipboard fallback for Invite Link/Code copy buttons and pinned modal close (`×`) buttons cleanly to the top-right.

---

## [v0.2.0-beta] — 2026-12-27
### Fixed
- **Android 15 edge-to-edge layout:** Applied `WindowInsetsCompat` padding for status bars, display cutouts/notches, navigation bars, and soft keyboard (`IME`) so top controls are never hidden behind system icons.

---

## [v0.1.0-beta] — 2026-12-26
### Added
- **Initial native Android companion app:** Direct Google Health Connect (`1.1.0`) background syncing every 2 hours + foreground auto-pairing over authenticated HTTPS sessions (replacing third-party webhook apps).
- **Core platform foundations:** Multi-user invite-only accounts with isolated datasets, peer-reviewed clinical evidence standard (openFDA + human clinical PubMed trials/guidelines), shared TTL AI lookup caching, automatic outgoing PII anonymization, multimodal Food & Diet tracker (Text / Voice / Camera + FODMAP & allergy conflict screening), Clinical Lab screenshot scanner, Medication label scanner, and positive-first AI insights & recommendations.
