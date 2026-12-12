# Google Play listing & publishing guide — Pediatric ER Companion

The Android app is a **Trusted Web Activity (TWA)**: a thin Android wrapper around
https://er.pediaos.com, published under the **PediaOS** developer account, the same way as
Code Blue Companion. Content updates go live on the website; the Play app picks them up
automatically, so a new `.aab` is only needed when the app shell or package settings change.

- **Package ID:** `com.pediaos.er.twa`
- **App name:** Pediatric ER Companion · **Launcher name:** Ped ER
- **Developer:** PediaOS (Dr Vignesh N)

---

## Store listing copy

**App name** (max 30 chars)
```
Pediatric ER Companion
```

**Short description** (max 80 chars)
```
Paediatric emergency protocols, weight-based drug doses & scores. Offline.
```

**Full description** (max 4000 chars)
```
Pediatric ER Companion is a fast, weight-based decision-support aid for paediatric
emergencies, built on international paediatric guidelines (AHA PALS, WHO, ISPAD,
Surviving Sepsis Campaign, AES, GINA, NICE and others). It is designed for trained
healthcare professionals — a recall-and-calculation aid, not a replacement for
clinical judgement.

Enter the child's weight (or estimate it from age) and every dose is calculated,
capped at the paediatric maximum single dose, with the volume to draw up.

WHAT IT DOES
• 28 step-by-step protocols — status epilepticus, anaphylaxis, DKA, septic and
  dengue shock, acute severe asthma, croup, bronchiolitis, bradycardia, SVT,
  choking, raised ICP, head injury, meningitis, burns, poisoning, paracetamol,
  snake bite, scorpion sting, organophosphate, electrolyte emergencies and more.
• Drug library of 58 ER drugs — weight-based doses, stock strengths, draw-up
  volumes and concentration checks for look-alike ampoules (e.g. adrenaline
  1:1000 vs 1:10,000).
• Scores and calculators — paediatric GCS, PEWS, PRAM, Westley croup score, WHO
  dehydration, PECARN head injury, burns fluids, maintenance fluids and normal
  vital signs by age.
• References on every protocol, linked to the source guidelines and trials.
• Voice commands and read-aloud, Night / Day / Bright (sunlight) modes,
  adjustable text size, phone and tablet layouts.
• New patient button; patient details are kept only while the app is open.
• Works fully offline once opened. No account, no ads, no tracking.

WHO IT IS FOR
Paediatricians, emergency physicians, residents, anaesthetists, nurses and
paediatric emergency trainees.

IMPORTANT
A decision-support aid for qualified clinicians. Independently verify every dose
before administration. It does not diagnose, is not a medical device, and the
treating clinician remains responsible for all decisions.

A PediaOS product · Created by Dr Vignesh N. Mentors: Dr Janani Sankar and
Dr Radhika Raman, Kanchi Kamakoti CHILDS Trust Hospital, Chennai.
```

**Category:** Medical
**Tags:** paediatrics, emergency medicine, drug doses, PALS
**Contact email:** use the PediaOS developer-account email
**Privacy policy URL:** https://er.pediaos.com/privacy.html
**Website:** https://er.pediaos.com

---

## Assets in this folder
- `feature-graphic.png` — 1024×500 feature graphic (required).
- `screenshot-1-home.png` — browse protocols, drugs and scores.
- `screenshot-2-protocol.png` — status epilepticus with weight-based doses.
- `screenshot-3-drug.png` — adrenaline with draw-up volumes and concentration check.
- `screenshot-4-score.png` — paediatric GCS.
- App icon (512×512): `../icon-512.png`.

Screenshots are 1080×2160 (9:18). Play needs at least 2 phone screenshots.

---

## Build the Android app (.aab)

### Option A — PWABuilder (no coding, recommended)
1. Go to https://www.pwabuilder.com and enter `https://er.pediaos.com`.
2. **Package For Stores → Android → Generate Package**, then open **Options**:
   - Package ID: `com.pediaos.er.twa`
   - App name: `Pediatric ER Companion` · Launcher name: `Ped ER`
   - App version `1.3.7`, version code `1`
   - Status bar / theme colour `#0B1F3A`, splash background `#F5F7FA`
   - Signing key: **Create new** (or reuse your PediaOS key if you prefer one key for all apps).
3. Download the zip. It contains the signed `.aab`, the `.apk` for testing, the
   **signing key + passwords** and an `assetlinks.json`.
4. **Keep the signing key and its passwords safe and private** (never put them in
   this repo — it is public). You need them for every future update.

### Option B — Bubblewrap CLI
This repo contains `twa-manifest.json`. On a computer with Node and Java:
```
npm i -g @bubblewrap/cli
bubblewrap build     # first run offers to create ./android.keystore (git-ignored)
```

---

## CRITICAL — Digital Asset Links (removes the address bar)
`/.well-known/assetlinks.json` on er.pediaos.com proves the app owns the website. Its
`sha256_cert_fingerprints` must include the SHA-256 of the key that finally signs the app.

With **Play App Signing** (Google's default): after uploading the first `.aab`, open
**Play Console → Test and release → App integrity → App signing** and copy the
**SHA-256** of the *app signing key*. Also note the SHA-256 from PWABuilder's
`assetlinks.json` (your upload key) for testing the `.apk` directly.

Send both SHA-256 values to Claude: they go into `.well-known/assetlinks.json`
(package `com.pediaos.er.twa`) and the site is redeployed. Until then the app works
but shows a small address bar at the top.

---

## Play Console steps
1. In the **PediaOS** developer account, **Create app** → "Pediatric ER Companion",
   App, Free.
2. Upload the `.aab` to **Closed testing** first.
3. **Main store listing** — paste the copy above; upload the feature graphic, the 512
   icon and the screenshots.
4. Forms:
   - **Data safety:** no data collected or shared (settings stay on the device; no
     account, analytics or ads). Data is not encrypted in transit because none is sent.
   - **Content rating:** reference/medical, no user interaction features.
   - **Target audience:** 18+ (healthcare professionals).
   - **Health apps declaration:** clinical reference / decision-support aid for
     healthcare professionals — not a diagnostic tool or medical device.
5. Personal developer accounts created after Nov 2023 need a **closed test with 12+
   testers for 14 days** before production. Organisation accounts are exempt.
6. Then **Production → submit for review**.

Bump the **version code** (PWABuilder option or `appVersionCode` in
`twa-manifest.json`) for every new `.aab` you upload.
