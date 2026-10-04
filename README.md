<div align="center">

# Xahara

**Software engineer building native, offline-first apps for Android and Linux.**
Kotlin · Jetpack Compose · Compose Multiplatform

![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Android-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Compose Multiplatform](https://img.shields.io/badge/Compose_Multiplatform-Linux_Desktop-4F46E5?style=flat-square)
![Supabase](https://img.shields.io/badge/Supabase-Sync-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

</div>

---

## About

I design and build productivity software end to end: data model, sync, security, analytics, and a polished native UI.
My current focus is **Persist**, a habit and routine system that runs on Android and Linux desktop and stays in sync between them.

## Featured project

### Persist — habit & routine system with built-in analytics

> The source is private. Binaries are published openly in
> [**persist-releases**](https://github.com/stim-blip/persist-releases/releases/latest).

A cross-platform habit and task tracker with a liquid-glass interface, offline-first storage, and an analytics engine
that turns your history into concrete, plain-language findings.

| Area | What it does |
| :--- | :--- |
| **Cross-platform** | Two native apps — Android (Jetpack Compose) and Linux desktop (Compose Multiplatform) — kept in sync through the cloud. |
| **Offline-first sync** | Room (Android) and SQLite (desktop) as the source of truth, synced through Supabase with row-level security. |
| **Zero-knowledge encryption** | AES-256-GCM client-side encryption; the vault key is paired between devices with a QR code. |
| **Insight engine** | Pure-Kotlin analytics shared by both apps: EWMA consistency score, Markov-chain failure risk, exact binomial tests for day-of-week patterns, task-to-task dependency detection, goal forecasting, and a logistic-regression model that is **backtested against a baseline before it is trusted**. |
| **Self-updating** | In-app OTA updates driven by a version manifest and GitHub Releases. |

**Stack:** `Kotlin` `Jetpack Compose` `Compose Multiplatform` `Room` `SQLite` `Coroutines & Flow` `Supabase` `OkHttp`

## Repositories

| Repository | Description |
| :--- | :--- |
| [**persist-releases**](https://github.com/stim-blip/persist-releases) | Release binaries (Android APK, Linux DEB) and the OTA update channel for Persist. |
| Persist *(private)* | Application source code — Android and Linux desktop. |

---

<div align="center">
<sub>Based in Indonesia.</sub>
</div>
