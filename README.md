## Prithvi Bhola

**Principal Android Engineer at Gojek** · Kotlin Multiplatform · App performance & reliability at scale

I make large Android apps fast, stable and easy to change. For 10+ years I've worked on apps in mobility, fintech, payments/POS and e-commerce. Since 2019 I've worked on Gojek's driver app, a high-traffic app that drivers keep open for whole shifts on low-end devices. There I lead performance, stability and architecture across teams, and mentor 9–10 engineers.

### What I take on

- **Reliability programmes, not one-off fixes.** I turned ANRs from a backlog of tickets into a measured, team-wide programme. The user-perceived ANR rate fell from **~2.2% to ~0.75%** over three review cycles.
- **Architecture that holds up as the app grows.** Modularising a monolithic app, a coroutine-based startup graph, unidirectional (MVI/Mobius) flows for booking, bidding and home. I start with an RFC and proofs of concept, then move teams across in steps.
- **Platform and vendor risk.** Technical lead for a year-long Google Maps renderer migration, working with Google's Maps team, and for a cloud migration with no production issues.
- **Engineering speed.** CI pipeline duration **−55%** and failures **−30%**; Firebase Test Lab cost **−50%** through code-diff–based test selection. Now building AI-agent workflows and skills for frontend teams.

### Results

| Area | Before → after | Change |
|---|---|---|
| User-perceived ANR rate | ~2.2% → ~0.75% | **−66%** |
| Slow cold starts (Android Vitals) | 22% → 10% | −55% |
| Excessive wakeups (Android Vitals) | 27% → 5% | −81% |
| Top Maps ANR (weekly events) | ~10,000 → ~2,000 | −80% |
| Top image-loading ANR (monthly events) | ~23,000 → under 1,000 | **−95%** |

### How I work

- Measure first: vitals, traces and cohort data before any fix, and the same numbers after.
- Change things in small, safe steps, behind flags, with the old path kept until the new one is proven.
- Let the build enforce the rules (module boundaries, lint, architecture checks), not reviewers.
- Make the team better: knowledge-sharing sessions, PR reviews and pairing, so the work keeps going without me.

### Now building

Products in **Kotlin Multiplatform**: one codebase for Android, iOS, Web (Compose Multiplatform on Wasm) and a Ktor backend.

**Stack:** Kotlin · Java · Swift · Jetpack Compose · Compose Multiplatform · Coroutines/Flow · Ktor · Dagger/Hilt · Koin · Room · Gradle · GitHub Actions

**Public work:** [kmp-startup-lab](https://github.com/prithvibhola/kmp-startup-lab) · [Palette](https://github.com/prithvibhola/Palette) (400K+ Play Store downloads) · [WorkManager sample](https://github.com/prithvibhola/WorkManager)

[LinkedIn](https://www.linkedin.com/in/prithvi-bhola-1bb698127/)
