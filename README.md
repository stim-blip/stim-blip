<div align="center">

# Muhammad Nizar

**Systems, Quantitative Research & Software Engineering** · Indonesia

[![Portfolio](https://img.shields.io/badge/Portfolio-stim--blip.github.io-111110?style=flat-square)](https://stim-blip.github.io/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammad-nizar-dev/) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/flico.za/)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat-square&logo=sqlite&logoColor=white)

</div>

---

## About

I build reproducible econometric and data pipelines, low-overhead native apps (Android and Linux desktop), and offline-first web tools. My work sits at the intersection of **quantitative finance / systematic macro**, **statistical data engineering**, and **privacy-first software**.

- **Data & Econometrics:** Zero-dependency Python tooling, time-series and walk-forward validation, macroeconomic nowcasting, and public-sector fiscal auditing.
- **Systems & Native Apps:** Offline-first Android (Kotlin / Jetpack Compose) and Linux desktop utilities (Rust `egui`, Compose Multiplatform) built for constrained hardware.
- **Engineering Discipline:** Reproducible pipelines, client-side encryption (`AES-256-GCM`), and out-of-sample testing.

---

## Featured Work

### 1. The *Hard to Fool* Quantitative Research Trilogy (Gold · Crypto · Multi-Asset)
*Rust · Python · Numba · 1.095B Real Bid-Ask Ticks · 112 Pre-Registered Trials · 5-Gate Overfitting Seal*

Three-part independent empirical monograph series auditing **112 pre-registered systematic hypotheses** across **1.095 billion real bid-ask ticks** (2020–2026) and 17 years of Point-in-Time macro data (2010–2026), built on a causal five-module engine (`20/20` bit-for-bit causality tests) and audited via DSR, CSCV PBO (924 splits), Hansen SPA, MinTRL, and 15,000+ path Monte Carlo suites:

- **No. 1 — Gold (`MHGS v1.1`, 52 trials, 394.4M ticks):** [stim-blip/mhgs-research](https://github.com/stim-blip/mhgs-research) · [Free Sample](https://github.com/stim-blip/mhgs-research/blob/main/MHGS_Free_Sample_2Pages.pdf) · [Monograph + Code](https://pribonezz.gumroad.com/l/hard-to-fool-gold) *(17Y core SR +0.97, PBO 16.1% PASS; 11Y hybrid SR +1.24, MaxDD 4.8%, PBO 17.5% PASS)*
- **No. 2 — Crypto (`MPCS`, 51 trials, 785.6M ticks):** [stim-blip/mpcs-research](https://github.com/stim-blip/mpcs-research) · [Free Sample](https://github.com/stim-blip/mpcs-research/blob/main/MPCS_Free_Sample_2Pages.pdf) · [Monograph + Code](https://pribonezz.gumroad.com/l/hard-to-fool-crypto) *(7Y real-tick SR +1.45, MaxDD −15.1% vs. −76.3% B&H, unedited −53% BTC holdout)*
- **No. 3 — Multi-Asset + Dynamic MM (`MABC`, 9 overlays, 1.095B ticks):** [stim-blip/mabc-research](https://github.com/stim-blip/mabc-research) · [Free Sample](https://github.com/stim-blip/mabc-research/blob/main/MABC_Free_Sample_2Pages.pdf) · [Monograph + Code](https://pribonezz.gumroad.com/l/hard-to-fool-multi-asset) *(Gold-Crypto daily corr +0.085, Conviction Sizing MM3 SR +1.72, MaxDD −7.2%, Calmar 1.89)*

---

### 2. CivicMetric — Public Fiscal Audit & Econometrics Toolkit
*Python · Zero-Dependency · PyPI `v0.4.0` · MCP Server*

Open-source Python library, CLI, and `stdio` JSON-RPC 2.0 MCP server for public budget auditing (APBN/APBD), procurement econometrics (Benford's Law, HHI, bid-rotation detection), causal policy evaluation (Panel DiD with parallel-trends checks), and conflict-of-interest graph screening.

- **Core Toolkit:** [stim-blip/civicmetric](https://github.com/stim-blip/civicmetric) · [PyPI Package](https://pypi.org/project/civicmetric/)
- **Nationwide Case Study:** [stim-blip/indonesia-apbd-audit](https://github.com/stim-blip/indonesia-apbd-audit) — reproducible audit of IDR 1,365.10T across all 38 Indonesian provincial budgets (2023–2024)
- **Client-Side Calculator:** [stim-blip/civicmetric-web](https://github.com/stim-blip/civicmetric-web) · [Live App](https://xlixzolit.github.io/civicmetric-web/)

---

### 3. Persist — Habit, Time & Statistical Self-Analytics Suite
*Kotlin · Jetpack Compose · Compose Multiplatform · SQLite · Supabase E2EE*

<a href="https://github.com/stim-blip/persist-releases/releases/latest">
  <img src="https://raw.githubusercontent.com/stim-blip/persist-releases/main/assets/persist-v1.4.1.2.png" alt="Persist — Habits, Time Tracking and Statistical Analytics" width="100%">
</a>

Offline-first habit, time-tracking, and goal system for Android and Linux Desktop featuring an **80+ card statistical analytics engine** (EWMA consistency curves with forecast, change-point detection, Markov failure risk, survival curves, partial correlations, and reliability badges) with client-side `AES-256-GCM` cloud sync and OTA updates.

- **Releases (`v1.4.1.3`):** [stim-blip/persist-releases](https://github.com/stim-blip/persist-releases) *(application source private)*

---

### 4. Web Applications & Tools

| Project | Stack | Summary | Links |
| :--- | :--- | :--- | :--- |
| **Mulai Belajar** | TypeScript · Vite · CSS | Offline-first focus dial, 66-day non-reset habit tracker, and Wilson 95% CI / EWMA self-analytics app. | [Repo](https://github.com/stim-blip/mulai-belajar) · [Live](https://stim-blip.github.io/mulai-belajar/) |
| **siapUTBK** | HTML · JS · Web Crypto | Client-side `AES-256-GCM` encrypted UTBK SNBT 2027 tryout and drill portal (1,877 active questions). | [Repo](https://github.com/stim-blip/siapUTBK) · [Live](https://stim-blip.github.io/siapUTBK/) |
| **ForestWealth** | Kotlin · Compose · Supabase | Shared-wallet finance app for Android with row-level security, PIN lockout, and OTA updates. | [Releases](https://github.com/stim-blip/forestwealth-releases) *(source private)* |

---

## Private Research & Systems

- **Quantitative Finance & Macro Systems:** Tick-level backtesting engines (`C++17` and `Python` + `Numba`), Monte Carlo and walk-forward validation suites, and macroeconomic nowcasting pipelines (`BLS` / `FRED` / `yfinance`).
- **Low-Overhead Native Tools:** Multi-threaded desktop applications in `Rust` (`eframe`/`egui`, `rayon`) and native Android system utilities designed for low-RAM Linux hardware.

---

## Public Repositories

| Repository | Domain | Description |
| :--- | :--- | :--- |
| [**mhgs-research**](https://github.com/stim-blip/mhgs-research) | Quant Research / Rust + Python | Trilogy No. 1 (Gold v1.1): 52 hypotheses across 17 years & 394.4M ticks (11Y Hybrid PBO 17.5% PASS). |
| [**mpcs-research**](https://github.com/stim-blip/mpcs-research) | Quant Research / Python + Numba | Trilogy No. 2 (Crypto): 51 hypotheses across 785.6M ticks & -53% one-shot holdout (dossier, exhibits, 2-page sample). |
| [**mabc-research**](https://github.com/stim-blip/mabc-research) | Quant Research / Multi-Asset | Trilogy No. 3 (Multi-Asset + MM): Gold+Crypto orthogonality & 9 dynamic overlays across 1.095B ticks. |
| [**civicmetric**](https://github.com/stim-blip/civicmetric) | Python / Econometrics | Zero-dependency fiscal audit toolkit, CLI, and MCP server. |
| [**civicmetric-web**](https://github.com/stim-blip/civicmetric-web) | JavaScript / Static Web | 100% client-side APBN/APBD/LPSE/LHKPN audit calculator. |
| [**indonesia-apbd-audit**](https://github.com/stim-blip/indonesia-apbd-audit) | Python / Open Data | Reproducible 38-province Indonesian budget audit (IDR 1,365T). |
| [**mulai-belajar**](https://github.com/stim-blip/mulai-belajar) | TypeScript / Vite | Offline-first focus dial and statistical habit analytics web app. |
| [**siapUTBK**](https://github.com/stim-blip/siapUTBK) | Web Crypto / EdTech | Encrypted UTBK SNBT 2027 tryout and drill portal. |
| [**persist-releases**](https://github.com/stim-blip/persist-releases) | Android / Linux | Persist binary releases (APK, DEB) and OTA channel. |
| [**forestwealth-releases**](https://github.com/stim-blip/forestwealth-releases) | Android | ForestWealth binary releases (APK) and OTA channel. |

---

<div align="center">
<sub>Based in Indonesia · Open to quantitative research, data engineering, and software engineering opportunities.</sub>
</div>
