# Hi, I'm Almaz 👋

**Cross-Platform Developer & Android Reverse Engineer** based in Seoul.  
I bridge the gap between building modern offline-first applications and dissecting, hardening, and auditing mobile apps down to the bytecode level.

---

## 🛡️ Reverse Engineering & Mobile Security

> 🔬 **Encountered a suspicious scam APK?**  
> I actively research mobile threat actors (pig butchering schemes, fake investment portals, card harvesters and etc.). If you've encountered a suspicious APK, active C2 domain, or SHA-256 hash and want it defensively analyzed, feel free to reach out via [ProtonMail](mailto:zamla1@protonmail.com).

### 🔍 [AtsermyyRE — Pig Butchering Scam APK Analysis](https://github.com/aalmaz1/AtsermyyRE)
> **Defensive static analysis of an Android malware/scam app** used in high-profile romance investment fraud (*Pig Butchering* / 杀猪盘).

* **Threat Analysis:** Reverse-engineered obfuscated routines responsible for harvesting payment card numbers and personal identity data.
* **Infrastructure Mapping:** Extracted hardcoded AWS secrets and exposed active Command & Control (C2) servers concealed behind Amazon CloudFront CDN.
* **Tooling:** `jadx` `apktool` `Smali` `Static Analysis` `Threat Intelligence` `OSINT`

---

### 🪓 [YOOZ World Decomp & Privacy Hardening](https://github.com/aalmaz1/yooz_app_decomp)
> **Binary patching, telemetry removal, and runtime stabilization** of a commercial Flutter/Android application.

* **Bytecode Patching (Smali):** 
  * Fixed boot black-screens by implementing fail-safe exception handling in `GeneratedPluginRegistrant.smali` and mocking AWS Cognito routines in `AmplifyAuthCognitoPlugin.smali`.
  * Neutralized Google/Firebase telemetry by blinding `CctTransportBackend` (forced null packet drop) and spoofing identity providers (`DeviceIdUtil`, `FirebaseInstallations`).
* **Binary Footprint Reduction:** Stripped unused ABIs to ARM64, recompressed assets, and reduced final package size from **115 MB to 44.1 MB (-61%)**.
* **Tooling:** `Apktool` `Smali` `Dalvik Bytecode` `Android Internals` `Asset Compression`

---

## ⚡ Software Engineering & Cross-Platform

### 🌊 [GlassWave — Offline-First Cross-Platform Notes](https://github.com/aalmaz1/glasswave)
> Rich-text notes ecosystem with glassmorphism design, zero-friction offline caching, and cross-platform builds.

* **Cross-Platform Reach:** Single codebase deployed as PWA, mobile (Capacitor for Android/iOS), and desktop (Tauri), plus an independent companion port in Flutter.
* **Features:** TipTap rich-text engine, Firebase multi-device sync, 12 dynamic themes, full RU/EN/KO localization.
* **Live Demo:** [glasswave.pages.dev](https://glasswave.pages.dev)
* **Stack:** `TypeScript` `React` `Vite` `Firebase` `Capacitor` `Tauri` `Flutter` `TailwindCSS`

---

### 👾 [Pixel Word Hunter — Arcade Vocabulary Trainer](https://github.com/aalmaz1/pixelwordhunter)
> Retro arcade-style TOEIC vocabulary trainer built completely framework-free.

* **Core:** Zero-framework vanilla JavaScript SPA, custom CRT scanline engine, synthesized Web Audio, spaced-repetition algorithm, and offline Workbox service worker.
* **Live Demo:** [pixelwordhunter.d1amond.workers.dev](https://pixelwordhunter.d1amond.workers.dev)
* **Stack:** `JavaScript (ESM)` `Vite` `Workbox (PWA)` `Firebase` `Vitest`

---

### 📄 [GithubLink2PDF — ATS Resume Builder](https://github.com/aalmaz1/githublink2pdf)
> Client-side application that transforms public GitHub profile metadata into print-ready, ATS-compliant PDF resumes with 30 switchable themes.
* **Stack:** `TypeScript` `Vite` `TailwindCSS`

---

## 🧰 Technical Arsenal

| Domain | Tools & Technologies |
| :--- | :--- |
| **Reverse Engineering & Security** | Dalvik Bytecode, Smali Patching, `apktool`, `jadx`, APK Repackaging/Signing, Threat Analysis, OSINT |
| **Languages** | TypeScript, JavaScript (ES6+), Dart, Smali, HTML5/CSS3 |
| **Mobile & Cross-Platform** | Flutter, Android SDK, Capacitor, Tauri |
| **Frontend & Architecture** | React, Vite, PWA / Service Workers, Offline-First Architecture, TailwindCSS |
| **Backend & Cloud** | Firebase (Auth, Firestore), Cloudflare Pages / Workers |
| **Testing & CI/CD** | Vitest, GitHub Actions, Git |

---

## 📬 Contact & Links

- 💼 **LinkedIn:** [almaz-khudayberdiev](https://www.linkedin.com/in/almaz-khudayberdiev/)
- ✉️ **Email (ProtonMail):** `zamla1@protonmail.com`
