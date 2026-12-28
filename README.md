<!-- ANIMATED HEADER -->
<div align="center">
  <img src="assets/banner.png" alt="Almaz — Reverse Engineer & Cross-Platform Developer" width="100%" style="border-radius:12px" />

  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=900&lines=Cross-Platform+Developer;Android+Reverse+Engineer;Mobile+Security+%26+Threat+Intelligence;Offline-First+Architecture;Based+in+Seoul%2C+South+Korea" alt="Typing SVG" />
  </a>

  <p>
    <img src="https://komarev.com/ghpvc/?username=aalmaz1&label=Profile%20views&color=38bdf8&style=flat-square" alt="profile views" />
    <img src="https://img.shields.io/badge/Focus-Reverse%20Engineering%20%7C%20Mobile%20Security-8b5cf6?style=flat-square" alt="focus" />
    <img src="https://img.shields.io/badge/Location-Seoul,%20KR-38bdf8?style=flat-square" alt="location" />
  </p>

  <!-- TROPHIES -->
  <img src="https://github-trophies.vercel.app/?username=aalmaz1&theme=tokyonight&column=7&margin-w=15&margin-h=15&no-frame=true&rank=S-A-B-C" alt="trophies" />

  <!-- CONTACT BADGES -->
  <p>
    <a href="https://www.linkedin.com/in/almaz-khudayberdiev/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="mailto:zamla1@protonmail.com"><img src="https://img.shields.io/badge/ProtonMail-8B89CC?style=for-the-badge&logo=protonmail&logoColor=white" alt="ProtonMail" /></a>
    <a href="https://github.com/aalmaz1"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  </p>
</div>

---

## 🧑‍💻 About Me

**Hi, I'm Almaz** 👋 — a **Cross-Platform Developer & Android Reverse Engineer** based in Seoul.

I bridge the gap between building modern offline-first applications and dissecting, hardening, and auditing mobile apps down to the bytecode level.

> 🔬 **Encountered a suspicious scam APK?** I actively research mobile threat actors (pig butchering schemes, fake investment portals, card harvesters and more). If you've encountered a suspicious APK, active C2 domain, or SHA-256 hash and want it defensively analyzed, reach out via [ProtonMail](mailto:zamla1@protonmail.com).

---

## 📊 GitHub Stats

<div align="center">
  <img height="180em" src="profile/stats.svg" alt="stats" />
  <img height="180em" src="profile/top-langs.svg" alt="top langs" />
  <img height="180em" src="https://streak-stats.demolab.com/?user=aalmaz1&theme=tokyonight&hide_border=true" alt="streak" />
</div>

---

## 🛡️ Reverse Engineering & Mobile Security

### 🔍 [AtsermyyRE — Pig Butchering Scam APK Analysis](https://github.com/aalmaz1/AtsermyyRE)
> **Defensive static analysis of an Android malware/scam app** used in high-profile romance investment fraud (*Pig Butchering* / 杀猪盘).

- **Threat Analysis:** Reverse-engineered obfuscated routines harvesting payment card numbers and personal identity data.
- **Infrastructure Mapping:** Extracted hardcoded AWS secrets and exposed active C2 servers concealed behind Amazon CloudFront CDN.
- **Tooling:** `jadx` · `apktool` · `Smali` · `Static Analysis` · `Threat Intelligence` · `OSINT`

### 🪓 [YOOZ World Decomp & Privacy Hardening](https://github.com/aalmaz1/yooz_app_decomp)
> **Binary patching, telemetry removal, and runtime stabilization** of a commercial Flutter/Android application.

- **Bytecode Patching (Smali):** Fixed boot black-screens via fail-safe exception handling in `GeneratedPluginRegistrant.smali`; mocked AWS Cognito routines in `AmplifyAuthCognitoPlugin.smali`.
- **Telemetry Neutralization:** Blinded `CctTransportBackend` (forced null packet drop) and spoofed identity providers (`DeviceIdUtil`, `FirebaseInstallations`).
- **Binary Footprint Reduction:** Stripped to ARM64, recompressed assets → **115 MB → 44.1 MB (-61%)**.
- **Tooling:** `Apktool` · `Smali` · `Dalvik Bytecode` · `Android Internals` · `Asset Compression`

---

## ⚡ Software Engineering & Cross-Platform

### 🌊 [GlassWave — Offline-First Cross-Platform Notes](https://github.com/aalmaz1/glasswave)
> Rich-text notes ecosystem with glassmorphism design, zero-friction offline caching, and cross-platform builds.

- **Cross-Platform Reach:** Single codebase → PWA, mobile (Capacitor Android/iOS), desktop (Tauri), plus a companion Flutter port.
- **Features:** TipTap rich-text engine, Firebase multi-device sync, 12 dynamic themes, full RU/EN/KO localization.
- **Live Demo:** [glasswave.pages.dev](https://glasswave.pages.dev)
- **Stack:** `TypeScript` · `React` · `Vite` · `Firebase` · `Capacitor` · `Tauri` · `Flutter` · `TailwindCSS`

### 👾 [Pixel Word Hunter — Arcade Vocabulary Trainer](https://github.com/aalmaz1/pixelwordhunter)
> Retro arcade-style TOEIC vocabulary trainer built completely framework-free.

- **Core:** Zero-framework vanilla JS SPA, custom CRT scanline engine, synthesized Web Audio, spaced-repetition, offline Workbox SW.
- **Live Demo:** [pixelwordhunter.d1amond.workers.dev](https://pixelwordhunter.d1amond.workers.dev)
- **Stack:** `JavaScript (ESM)` · `Vite` · `Workbox (PWA)` · `Firebase` · `Vitest`

### 📍 [Pinple — Location-Based Campus Meetup Matching](https://github.com/aalmaz1/pinple)
> **Location-based small-group matching app for Kongju National University students** — find, create, and join study, workout, food-tour, and hobby clubs in real time around a live campus map.

- **Explore Mode:** Instagram-style map browsing — tap a categorized card pin (KNU brand colors) and a bottom card slider appears while the map smoothly pans to the meetup; immersive group page with an expandable map sheet, glass buttons, and haptic feedback.
- **Smart Geofencing:** DMZ-aware boundary logic based on the Military Demarcation Line curve, with warnings near restricted zones; sign-up restricted to university-domain accounts (`@smail.kongju.ac.kr`).
- **Optimized Builds:** WebP assets (-70%), R8 compression, ABI-split APKs (~22 MB arm64), full KO/EN/RU localization.
- **Stack:** `Flutter` · `Dart` · `Riverpod` · `Firebase` · `Naver Maps SDK` · `Geolocator` · `go_router`

---

## 🧰 Technical Arsenal

<div align="center">
  <img src="https://skillicons.dev/icons?i=typescript,javascript,dart,python,html,css,react,flutter&perline=8" alt="skills" height="48" style="vertical-align:middle" />
  <img src="assets/icons/capacitor.svg" alt="Capacitor" height="48" style="vertical-align:middle" />
</div>
<div align="center">
  <img src="assets/icons/android.svg" alt="Android" height="48" style="vertical-align:middle" />
  <img src="https://skillicons.dev/icons?i=tauri,vite,tailwind,firebase,cloudflare,vitest,linux,bash&perline=8" alt="skills" height="48" style="vertical-align:middle" />
</div>

| Domain | Tools & Technologies |
| :--- | :--- |
| **Reverse Engineering & Security** | Dalvik Bytecode, Smali Patching, `apktool`, `jadx`, APK Repackaging/Signing, Threat Analysis, OSINT |
| **Languages** | TypeScript, JavaScript (ES6+), Dart, Smali, Python, HTML5/CSS3 |
| **Mobile & Cross-Platform** | Flutter, Android SDK, Capacitor, Tauri |
| **Frontend & Architecture** | React, Vite, PWA / Service Workers, Offline-First Architecture, TailwindCSS |
| **Backend & Cloud** | Firebase (Auth, Firestore), Cloudflare Pages / Workers |
| **Testing & CI/CD** | Vitest, GitHub Actions, Git |

---

## 📈 Contribution Activity

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=aalmaz1&theme=tokyo-night&hide_border=true&area=true&radius=16" alt="activity graph" />
</div>

---

## 📬 Contact & Links

- 💼 **LinkedIn:** [almaz-khudayberdiev](https://www.linkedin.com/in/almaz-khudayberdiev/)
- ✉️ **Email (ProtonMail):** `zamla1@protonmail.com`
- 🐙 **GitHub:** [@aalmaz1](https://github.com/aalmaz1)

<div align="center">
  <sub>⚡ Profile README crafted with stats, trophies & a lot of ☕</sub>
</div>
