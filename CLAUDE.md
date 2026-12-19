# Pediatric ER Companion — project context

Weight-based paediatric ER protocols and doses (status epilepticus, anaphylaxis, DKA, septic
and dengue shock, snake bite, scorpion, OP, asthma, dehydration/SAM, resus card, SVT, croup,
bronchiolitis, hyperkalaemia, hypoglycaemia). Plain HTML/CSS/JS, no build step.
Sister app of Code Blue Companion (`drvigneshn/cbc`, https://cbc.pediaos.com).

## Hosting
- **Live at:** https://er.pediaos.com — GitHub Pages from the `main` branch, root folder.
- `CNAME` holds the domain; DNS is a CNAME at Hostinger (`er` → `drvigneshn.github.io`).
- The old address cbc.pediaos.com/er/ redirects here (handled in the `drvigneshn/cbc` repo, `er/`).
- Deploy = commit and push to `main`. Always `git fetch` first; never clobber newer work.

## Files
- `index.html` — the whole app. Protocol data is the `P` array, references `REFS`, home
  groups `G`, search keywords `KW`. Saves weight/est flag/pins/theme/layout/text size to
  `localStorage` key `perc` (read again by a tiny script in `<head>` to avoid a theme flash).
- `sw.js` — offline service worker. `manifest.webmanifest` + icons — installable PWA.

## UI (v1.1+)
- Look = "Clinical Slate": Inter, white/slate, one blue accent (#1D4ED8), red only for danger,
  amber for "estimated/verify". Themes via `data-app-theme` = `day` / `night` / `bright` on
  `<html>`; style only through the CSS variables so all three work. CSS is in `rem`, so the
  text sizer (`--ts`, 85–135%) scales everything.
- One layer of chrome per element: a surface gets a border *or* a fill, not border + shadow + fill.
  On the browse index (`.idxs`) the section card has the border; tiles (`.ilink`) are filled with
  `--soft` and unbordered (Bright theme keeps borders for contrast); category labels (`.idxt`) are a
  coloured rule + text, not a filled bar. (From the v1.3.5 audit of the All tab, where bordered
  tiles inside bordered, shadowed cards under filled bars all competed.)
- Disclaimer gate `#gate` shows once per browser session, i.e. on every app launch
  (`sessionStorage percAck`); footer "Read the disclaimer" reopens it. It must fit one phone
  screen without scrolling. The Medshark award belongs to Code Blue Companion — don't show it here.
- `about.html` and `privacy.html` are linked from the footer; keep the privacy page accurate
  (no accounts/analytics; localStorage only; Google Fonts; browser speech recognition).
- Top bar: logo + name + version | weight + age (age select sets an *estimated* weight and
  flags it) | voice, menu ≡ (`#disp`: text size, layout, colour mode, help). Colour mode and
  How-to live only in the menu (the separate sun and ? buttons were removed in v1.3.6).
- Layouts: Auto / Mobile / Tablet (list beside protocol). Landscape was removed in v1.3.6; a
  saved `land` is read as `tab`.
- Footer carries the shared `.pmark` "A PediaOS product" mark (same in CBC and PALS).
- Weight checks: outside 0.5–150 kg is rejected; <2 or >100 kg shows "verify".
- **Design rules from the v1.3.9–1.3.12 audit** (each cites the screen that triggered it):
  - Character: a calm clinical instrument; the dose for this child is the focal point of every
    protocol and drug page. No gradients, glass, emoji or decorative motion in the app.
  - Dose cards are fill + 4px colour stripe, no border (Bright keeps a border for contrast); the
    dose value is 22px. *Trigger: every dose card stacked border + stripe + fill (protocol pages).*
  - Red means danger only. A dose cap is a muted "max dose". *Trigger: anaphylaxis at 60 kg showed
    "capped at max" in alarm red beside a correct dose.*
  - Secondary navigation (Back, Pin) is a ghost button. *Trigger: an outlined accent "Pinned"
    button competed with the protocol title.*
  - Wide start screen: search (max 36rem) and section tabs share one row; index groups flow in CSS
    columns, never a rigid grid. *Trigger: 1,300px-wide search and tab bars, and large holes under
    short groups on the desktop All index.*
  - Tabs use role="tab" + aria-selected only (aria-pressed is invalid there). Targets ≥44px.
    The top bar and tabs must wrap, not overflow, at 200% text (`--ts:2`).
  - Footnotes help the user act; they don't explain the system.
- **Now strip (v1.4.0):** every protocol opens with a "Now" strip showing the current step and
  its lead action = the step's **first item as authored** (warnings skipped), with this child's dose.
  So put the action you want shown first in each phase's `items`. The step index is `speakIdx`
  (shared with read-aloud), kept in sessionStorage `percPt.step`, and reset by New patient.
  Dose values may wrap (no `nowrap`) so 200% text never scrolls sideways.
- **Bottom tab bar (v1.5.0):** `#tabbar` (All / Protocols / Drugs / Scores / Pinned) shows whenever
  the layout is single-column (`body.tabbar-on`, i.e. not split/wide); the top section tabs are then
  hidden. It slides away on scroll-down, returns on scroll-up, and hides while an input has focus
  (keyboard). On a detail page it marks that page's section; tapping goes back to that list.
  `sec="f"` (Pinned) exists only there — split layouts map it to All. Add new full-page chrome to
  the `setModal` inert list alongside `#tabbar`.
- **Shared PediaOS look with PICU Companion (v1.6.0, `drvigneshn/picu`):** both apps use the navy
  bar, weight in the bar, ≡ menu and bottom tabs on phones. CBC is deliberately left as it is.
  - Phones (<560px): the bar is **one row**: logo · weight · age · voice · ≡ (62px, was ~117px).
    "New patient" moves into the ≡ menu (`#mNew`, `.mnew`); from 560px it stays in the bar.
    *Trigger: the two-row bar took ~20% of a 390px screen before any protocol content.*
  - Dose readout: **big dose = big volume**, left-aligned under the drug/indication, then
    "of <strength> · rule · route · max dose" in one muted line (`readout()`, `ruleLine()`).
    When a drug has more than one matching strength the volumes stay on their own "= … or …" line.
    Display only: numbers still come from `doseCalc` / `doseNums`, which `tests/check.mjs` checks.
    ER keeps its blue dose colour (red = danger here); PICU uses red for doses.
- Navigation lives in the URL hash — `#p/<id>`, `#d/<id>`, `#s/<id>` — via `nav()` /
  `route()` / `popstate`, so refresh keeps the page and the phone back button works.
- Storage: preferences (pins, theme, layout, text size, tab) in `localStorage perc`;
  patient data (weight, est, age, score answers, TBSA) in `sessionStorage percPt` only — cleared
  when the app is closed or by **New patient**. Never put patient data in localStorage.
- Tablet/desktop start full-width (`body.wide`, All index in 3 columns) and switch to the
  split view only once something is open. "How to use" guide `#guide` shows once ever
  (`localStorage percGuide`), reopenable from the menu (≡) and the footer.

## Versioning (every change)
Bump all together: every `vX.Y.Z` in `index.html` (top bar, disclaimer gate, footer —
`grep -n 'v1\.' index.html`), the badge in `about.html`, and `const CACHE = 'perc-vX.Y.Z'` in
`sw.js` (this is what pushes updates to returning users). Small change → patch; new
protocol/feature → minor.

## Preview → live workflow (new clinical content)
- New protocols, drugs or scores go into `preview.html` first: copy `index.html`, set
  `const PREVIEW = true`, add a `.pvbanner` div at the top of `#home` and
  `<meta name="robots" content="noindex">`, and add new protocol ids to `NEWP`. The author
  reviews it at https://er.pediaos.com/preview.html. `sw.js` never caches `preview.html`.
- Go live only when the author approves: copy `preview.html` → `index.html`, set
  `PREVIEW = false`, remove the `.pvbanner` div and the `robots` meta, bump versions, and
  delete `preview.html`. (v1.2.0 through v1.3.2 went live this way.)
- Since v1.2 the added data sits after the original `KW` block: `NEWP` (new protocol ids),
  `DRUGS` / `DCLS` (drug library; `forms` give strengths so volumes are computed when a
  use's unit matches), `SCORES` (scores need every item answered before a result shows;
  `calc` entries are calculators/reference), `LUND`, `VITALS`.
- When a drug appears in both a protocol and the library, the doses must match.

## Clinical content
- References must be strong primary sources — international guidelines, landmark trials,
  Cochrane reviews — with DOIs verified (e.g. on PubMed). Do not cite the IAP STG book (the
  author removed it in v1.3.2). Shared reference objects: `PALS`, `WHOPB`, `BNFC`, `R.*`.
- Dose caps (`max`) are the paediatric maximum single dose, not "adult doses".
Doses and protocols are the author's (Dr Vignesh N, paediatrician). Don't change a dose,
maximum or protocol step unless asked; flag suspected errors instead.

## Android / Play Store
- Packaged as a **TWA** (PWABuilder or Bubblewrap) under the PediaOS developer account;
  the app just loads er.pediaos.com. **Package ID:** `com.pediaos.er.twa`.
- `twa-manifest.json` holds the Bubblewrap settings; `store/` holds the Play listing copy
  (`play-listing.md`), feature graphic and screenshots (also referenced by the web manifest).
- `.well-known/assetlinks.json` must list the SHA-256 of the Play **app signing** key (and the
  upload key) for `com.pediaos.er.twa`; it does not exist until the author supplies them.
  `.nojekyll` must stay so GitHub Pages serves `.well-known/`.
- Never commit keystores or signing passwords (`.gitignore` covers `*.keystore`, `*.jks`).
  Bump `appVersionCode` for every uploaded `.aab`.

## Testing
- **Run `node tests/check.mjs` before every push** (and `node tests/check.mjs preview` for a
  preview). No dependencies. It recomputes golden doses/volumes with the app's own dose code,
  checks drug-library doses match the protocols, data integrity, version sync, and that
  `index.html` has no preview markers. Exit 1 = do not push. Only change a golden value for a
  deliberate, author-approved dose change.
- Also load the page in Chromium (Playwright) and check for page errors.
