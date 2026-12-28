# Muhammad Nizar

Quantitative researcher and systems engineer in Depok, Indonesia.

[Portfolio](https://stim-blip.github.io/) · [LinkedIn](https://www.linkedin.com/in/muhammad-nizar-dev/) · [X](https://x.com/MuhammadNlzar) · [PyPI](https://pypi.org/project/civicmetric/) · [Gumroad](https://pribonezz.gumroad.com) · [Email](mailto:pribonezzprisai@gmail.com)

I build tick and L2 market data pipelines in Rust and Python, audit systematic trading hypotheses on raw bid-ask ticks, and maintain open-source fiscal econometrics tooling.

---

## Market Data & Microstructure Infrastructure

### [bybit-mbp10-rust](https://github.com/stim-blip/bybit-mbp10-rust)
Zero-dependency streaming Rust parser that reconstructs Bybit Linear Perpetual `OB200`/`OB500` orderbook archives into **49 MBP-10 microstructure features** (Cont-Kukanov-Stoikov Multi-Level OFI, Stoikov Microprice, depth imbalance, book slope, liquidity vacuum) at `1m` and `10s` resolutions.

- **Throughput:** ~864,000 orderbook messages/day parsed in **3.4 seconds** under `<50 MB` RAM on a 5.6 GB RAM Linux laptop (`~100x` compression into Zstd Parquet).
- **Verification:** `5/5` unit tests, `0` warnings under `clippy -D warnings`, Rust CI passing.

---

## Quantitative Research (166 Hypotheses · 1.38B Real Ticks)

All studies use pre-registered hypothesis ledgers, Point-in-Time macro data, Rust/Numba tick simulation, and five-gate overfitting checks (DSR, CSCV PBO across 924 splits, Hansen SPA, MinTRL, and Regime Stability). Failed ideas and negative results stay in the public record.

| Study | Scope | Key Result | Links |
| :--- | :--- | :--- | :--- |
| **Multi-Asset (MABC)** | 1.095B ticks (2020-2026), 9 MM overlays | Gold-Crypto daily corr `+0.085`; Conviction Sizing MM3 `+1.72` Sharpe (`+1.62` at 2x cost), `-7.2%` MaxDD, `$25k+` real-lot threshold | [Dossier](https://github.com/stim-blip/mabc-research) · [Sample PDF](https://github.com/stim-blip/mabc-research/blob/main/MABC_Free_Sample_2Pages.pdf) · [Monograph](https://pribonezz.gumroad.com/l/hard-to-fool-multi-asset) |
| **Crypto Perpetuals (MPCS)** | 785.6M ticks (2020-2026), 51 trials, `-53%` holdout | `+1.45` Sharpe (`+1.38` at 2x spread), `-15.1%` MaxDD vs `-76.3%` B&H, `31.3%` PBO PASS (4/5 gates, honest Gate 5 warning) | [Dossier](https://github.com/stim-blip/mpcs-research) · [Sample PDF](https://github.com/stim-blip/mpcs-research/blob/main/MPCS_Free_Sample_2Pages.pdf) · [Monograph](https://pribonezz.gumroad.com/l/hard-to-fool-crypto) |
| **Spot Gold (MHGS v1.1)** | 17Y PIT daily + 394.4M ticks (11Y), 52 trials | 17Y LFT `+0.97` Sharpe (`16.1%` PBO PASS); 11Y Hybrid `+1.24` Sharpe (`4.8%` MaxDD, `17.5%` PBO PASS); frozen filter blocked `605/605` losing 2016-2019 fills | [Dossier](https://github.com/stim-blip/mhgs-research) · [Sample PDF](https://github.com/stim-blip/mhgs-research/blob/main/MHGS_Free_Sample_2Pages.pdf) · [Monograph](https://pribonezz.gumroad.com/l/hard-to-fool-gold) |
| **G10 FX Audit** | 6 central banks + OECD/CFTC + 207.4M ticks, 54 trials | Rejected for live deployment (`0/54` survivors); isolated `00:00 UTC` close-time leak (`+2.01 -> -0.56`) and retail swap drag | [Portfolio summary](https://stim-blip.github.io/#research) |

---

## Applied Econometrics & Open-Source Data Tooling

### [CivicMetric (`v0.4.0`)](https://github.com/stim-blip/civicmetric)
Zero-dependency Python library, CLI, and `stdio` JSON-RPC 2.0 MCP server (`48/48` tests passing) for public budget auditing, procurement econometrics (Benford's Law, HHI, bid-rotation screening), Panel DiD, and conflict-of-interest graph analysis.

- **Package:** [stim-blip/civicmetric](https://github.com/stim-blip/civicmetric) · [PyPI](https://pypi.org/project/civicmetric/)
- **Nationwide Audit:** [stim-blip/indonesia-apbd-audit](https://github.com/stim-blip/indonesia-apbd-audit) (reproducible audit of IDR 1,365.10T across 76 official DJPK Kemenkeu files covering all 38 Indonesian provinces)
- **Web Calculator:** [stim-blip/civicmetric-web](https://github.com/stim-blip/civicmetric-web) · [Live App](https://xlixzolit.github.io/civicmetric-web/)

*Additional local research:* BLS/FRED PPI macro nowcasting model (walk-forward OOS Headline R² `0.617`, `81.6%` directional accuracy).

---

## Stack

- **Languages:** Python, Rust, C++, MQL5, SQL, TypeScript
- **Quant & Data:** NumPy, Pandas, Numba, PyArrow (Parquet/Zstd), Scikit-learn, LightGBM, L2 Orderbook Microstructure (MBP-10, ML-OFI, Microprice), DSR / CSCV PBO / Hansen SPA, Monte Carlo
- **Systems:** Linux, REST/WebSocket Market Feeds, JSON-RPC 2.0 MCP Servers, Git, SQLite

---

<details>
<summary><strong>Other Engineering & App Builds (Non-Quant Archive)</strong></summary>

Outside quantitative research and data pipelines, I also build lightweight offline-first apps for Android, Linux, and the web:

| Repository | Stack | Notes | Links |
| :--- | :--- | :--- | :--- |
| **Persist** | Kotlin, Compose, SQLite | Offline-first habit and statistical self-analytics app (80+ statistical cards, client-side AES-256-GCM sync). | [Releases](https://github.com/stim-blip/persist-releases) *(source private)* |
| **Mulai Belajar** | TypeScript, Vite | Offline-first focus dial and Wilson 95% CI / EWMA self-analytics web app. | [Repo](https://github.com/stim-blip/mulai-belajar) · [Live](https://stim-blip.github.io/mulai-belajar/) |
| **siapUTBK** | HTML, JS, Web Crypto | Client-side AES-256-GCM encrypted UTBK SNBT 2027 drill portal (`1,877` questions). | [Repo](https://github.com/stim-blip/siapUTBK) · [Live](https://stim-blip.github.io/siapUTBK/) |
| **ForestWealth** | Kotlin, Compose, Supabase | Shared-wallet Android finance app with RLS and OTA updates. | [Releases](https://github.com/stim-blip/forestwealth-releases) *(source private)* |

</details>
