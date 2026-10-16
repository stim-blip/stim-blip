<div align="center">

# Xahara

**Building offline-first, privacy-focused apps for Android and Linux.**
Kotlin · Jetpack Compose · Compose Multiplatform · Supabase

![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Android-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Compose Multiplatform](https://img.shields.io/badge/Compose_Multiplatform-Linux_Desktop-4F46E5?style=flat-square)
![Room](https://img.shields.io/badge/Room-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Sync-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

</div>

---

## About

I design and ship productivity and finance apps end to end: data model, sync, security, analytics, and a polished
native UI. Everything I build is offline-first and encrypts personal data on the device before it ever reaches the cloud.

## Featured: Persist

<a href="https://github.com/stim-blip/persist-releases/releases/latest">
  <img src="https://raw.githubusercontent.com/stim-blip/persist-releases/main/assets/persist-v1.4.1.2.png" alt="Persist v1.4.1.2 — To-Do, Track and Analisis screens" width="100%">
</a>

**A habit, time and goal system with a built-in analytics engine.** Native Android app (plus a Linux desktop app),
synced through the cloud with client-side encryption.

| Area | What it does |
| :--- | :--- |
| **Habits (To-Do)** | Atomic Habits built in: identity votes, two-minute minimal versions, habit stacking ("after … at …"), a *Reduce* mode for bad habits with clean-day streaks, and real reminders with Done / +1 actions. |
| **Track** | Stopwatch, time ranges or plain durations on a 24-hour timeline that shows *target vs. reality*. Logged time automatically advances the linked habit. |
| **Analytics** | 80+ analysis cards: consistency curve with forecast, change-point detection, Markov-chain failure risk, survival curves, partial correlations, sleep health & sleep debt, compound "1% a day" scores, weekly summaries and realistic target suggestions. Every card shows a data-reliability badge. |
| **Daily check-in** | Mood, energy, sleep quality and reasons for missed habits, linked back to outcomes with COM-B / Four Laws suggestions. |
| **Screen time** | Hourly phone usage, unlocks, top apps and user-editable app categories (productive / neutral / distraction) correlated with habits. |
| **Goals** | Milestones, roadmap phases, then-vs-now reflections, burn-up projections and weekly reviews. |
| **Privacy & sync** | Room/SQLite as source of truth, Supabase sync with strict row-level security, AES-256-GCM client-side encryption. |
| **Self-updating** | In-app OTA updates from a version manifest and GitHub Releases. |

**Stack:** `Kotlin` `Jetpack Compose` `Compose Multiplatform` `Room` `SQLite` `Coroutines & Flow` `Supabase` `OkHttp`

## ForestWealth

**A shared-wallet finance app for Android.** Record income and expenses together, see statistics, and get a
notification for every change made by anyone in the wallet. Supabase Auth with row-level security and PIN lockout.

## Repositories

| Repository | Description |
| :--- | :--- |
| [**persist-releases**](https://github.com/stim-blip/persist-releases) | Persist release binaries (Android APK, Linux DEB) and the OTA update channel. |
| [**forestwealth-releases**](https://github.com/stim-blip/forestwealth-releases) | ForestWealth release binaries (Android APK) and the OTA update channel. |
| Persist · ForestWealth *(private)* | Application source code. |

---

<div align="center">
<sub>Based in Indonesia.</sub>
</div>
