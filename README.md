# Muhammad Nizar

Quantitative researcher and systems engineer in Depok, Indonesia.

[Portfolio](https://stim-blip.github.io/) · [LinkedIn](https://www.linkedin.com/in/muhammad-nizar-dev/) · [Gumroad](https://pribonezz.gumroad.com) · [PyPI](https://pypi.org/project/civicmetric/) · [Email](mailto:pribonezzprisai@gmail.com)

I test systematic trading ideas on raw bid-ask tick data, maintain public fiscal audit software in Python, and write low-overhead apps in Rust, Kotlin, and C++ for a Linux laptop with 5.6 GB RAM.

---

## Quantitative Research (166 Hypotheses · 1.38B Real Ticks)

All studies use pre-registered hypothesis ledgers, Point-in-Time macro data, custom Rust/Numba tick simulation, and five-gate overfitting checks (DSR, CSCV PBO across 924 splits, Hansen SPA, MinTRL, and Regime Stability). Failed ideas and negative results stay in the public record.

| Study | Scope | Key Result | Links |
| :--- | :--- | :--- | :--- |
| **Multi-Asset (MABC)** | 1.095B ticks (2020–2026), 9 MM overlays | Gold-Crypto daily corr `+0.085`; Conviction Sizing MM3 `+1.72` Sharpe (`+1.62` at 2x cost), `-7.2%` MaxDD, `$25k+` real-lot threshold | [Dossier](https://github.com/stim-blip/mabc-research) · [Sample PDF](https://github.com/stim-blip/mabc-research/blob/main/MABC_Free_Sample_2Pages.pdf) · [Monograph](https://pribonezz.gumroad.com/l/hard-to-fool-multi-asset) |
| **Gold (MHGS v1.1)** | 17Y PIT daily + 394.4M ticks (11Y), 52 trials | 17Y LFT `+0.97` Sharpe (`16.1%` PBO PASS); 11Y Hybrid `+1.24` Sharpe (`4.8%` MaxDD, `17.5%` PBO PASS); frozen filter blocked `605/605` losing 2016–2019 fills | [Dossier](https://github.com/stim-blip/mhgs-research) · [Sample PDF](https://github.com/stim-blip/mhgs-research/blob/main/MHGS_Free_Sample_2Pages.pdf) · [Monograph](https://pribonezz.gumroad.com/l/hard-to-fool-gold) |
| **Crypto (MPCS)** | 785.6M ticks (2020–2026), 51 trials, `-53%` holdout | `+1.45` Sharpe (`+1.38` at 2x spread), `-15.1%` MaxDD vs `-76.3%` B&H, `31.3%` PBO PASS (4/5 gates, honest Gate 5 warning) | [Dossier](https://github.com/stim-blip/mpcs-research) · [Sample PDF](https://github.com/stim-blip/mpcs-research/blob/main/MPCS_Free_Sample_2Pages.pdf) · [Monograph](https://pribonezz.gumroad.com/l/hard-to-fool-crypto) |
| **G10 FX Audit** | 6 central banks + OECD/CFTC + 207.4M ticks, 54 trials | Rejected for live deployment (`0/54` survivors); isolated Yahoo `00:00 UTC` close-time leak (`+2.01 -> -0.56`) and retail swap drag | [Portfolio summary](https://stim-blip.github.io/#research) |

---

## Open Source & Systems

### CivicMetric (`v0.4.0`)
Zero-dependency Python library, CLI, and `stdio` JSON-RPC 2.0 MCP server (`48/48` tests passing) for public budget auditing (APBN/APBD), procurement econometrics (Benford's Law, HHI, bid-rotation checks), Panel DiD, and conflict-of-interest graph screening.

- [stim-blip/civicmetric](https://github.com/stim-blip/civicmetric) · [PyPI](https://pypi.org/project/civicmetric/)
- [stim-blip/indonesia-apbd-audit](https://github.com/stim-blip/indonesia-apbd-audit): reproducible audit of IDR 1,365.10T across 76 official DJPK Kemenkeu files covering all 38 Indonesian provinces (2023–2024)
- [stim-blip/civicmetric-web](https://github.com/stim-blip/civicmetric-web) · [Live Calculator](https://xlixzolit.github.io/civicmetric-web/)

### Persist
Offline-first habit, time-tracking, and statistical self-analytics app for Android and Linux Desktop (`Kotlin`, `Jetpack Compose`, `SQLite`, client-side `AES-256-GCM` sync) with 80+ statistical cards (EWMA forecasts, change-point detection, Markov failure risk, and survival curves).

<a href="https://github.com/stim-blip/persist-releases/releases/latest">
  <img src="https://raw.githubusercontent.com/stim-blip/persist-releases/main/assets/persist-v1.4.1.2.png" alt="Persist statistical habit analytics interface" width="100%">
</a>

- Releases (`v1.4.1.3`): [stim-blip/persist-releases](https://github.com/stim-blip/persist-releases) *(source private)*

### Other Public Builds

| Repository | Stack | Notes | Links |
| :--- | :--- | :--- | :--- |
| **Mulai Belajar** | TypeScript, Vite | Offline-first focus dial, 66-day habit tracker, and Wilson 95% CI / EWMA self-analytics. | [Repo](https://github.com/stim-blip/mulai-belajar) · [Live](https://stim-blip.github.io/mulai-belajar/) |
| **siapUTBK** | HTML, JS, Web Crypto | Client-side `AES-256-GCM` encrypted UTBK SNBT 2027 drill portal (`1,877` active questions). | [Repo](https://github.com/stim-blip/siapUTBK) · [Live](https://stim-blip.github.io/siapUTBK/) |
| **ForestWealth** | Kotlin, Compose, Supabase | Shared-wallet Android finance app with RLS, PIN lockout, and OTA updates. | [Releases](https://github.com/stim-blip/forestwealth-releases) *(source private)* |

Private local builds include BLS/FRED PPI macro nowcasting (OOS Headline R² `0.617`, `81.6%` directional accuracy), native Rust desktop apps (`eframe/egui`, `rayon`), offline Whisper/MediaPipe utilities for low-RAM Linux, and a `1.7 MB` zero-dependency `C++20/AAudio` groovebox synthesizer APK (`TODEP`).

---

## Stack

- **Languages:** Python, Rust, C++, TypeScript, JavaScript, Kotlin, Go, SQL, GDScript
- **Quantitative:** NumPy, Pandas, Numba, SciPy, Time-Series Validation, DSR / CSCV PBO / Hansen SPA, Monte Carlo
- **Systems & Web:** Linux, eframe/egui, Jetpack Compose, Vite, Express, MariaDB, SQLite, Supabase, MCP Servers
