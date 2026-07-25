# Asmā' ul-Ḥusnā — Names of Allah learning app

A single-file, self-contained spaced-repetition web app for learning the Names of Allah.
`asma-ul-husna.html` is the entire application — no build step, no dependencies, no backend.
Open it in a browser and it runs.

---

## 1. What this app is for

The deck follows the well-known list of ninety-nine names narrated in **Jāmiʿ al-Tirmidhī 3507**.
The goal is not rote memorisation. It is *iḥṣā'* — the three ascending levels scholars describe:

1. **Know** the name (recognise it, know its translation)
2. **Understand** its meaning (know what it implies about Allah and about your life)
3. **Invoke** it (call on the right name at the right moment in du'ā)

Every design decision below serves that three-stage goal. Keep it.

---

## 2. Hard constraints — do not break these

These were each fixed after a real bug or a wrong assumption. Re-introducing them is a regression.

| Constraint | Why |
|---|---|
| **`localStorage` key must stay `asma_book_v2`** | The user has live progress and a day streak saved under this key. Changing it silently wipes their history. If the schema must change, migrate in place. |
| **Name order is the canonical Tirmidhī 99 — never reorder it** | `n` = position in the Tirmidhī 3507 list, 1–99 (Al-Raḥmān → Al-Raḥīm → Al-Malik → … → Al-Ṣabūr). `ch`/`theme` are a browsing convenience only; they group *contiguous runs* of that order and must never be used to resequence it. The app previously followed Jinan Yousef's book ordering — see the migration note below. |
| **`en` and `tr` must stay unique across all 99** | `answer()` finds the correct button by comparing `textContent` against `en`/`tr`. Two names sharing an English gloss makes it mark the wrong option correct. Al-Bāri' and Al-Mubdi' both rendered as "The Originator" and had to be disambiguated. |
| **Answer options must be dark text on the parchment card** | The card is light (`--parch`). Light-on-light made options unreadable. Options use `color:#243733` on `rgba(255,255,255,.45)`. |
| **Sessions never surface names ahead of the user's reading** | New names are introduced strictly in `n` order, capped by `newPerDay`. The setup screen seeds everything up to the user's current position. |
| **Distractors are the confusable siblings** | The `CONFUSE` map exists so Al-Ghafūr vs Al-Ghaffār, Al-Wāḥid vs Al-Aḥad, Al-Qādir vs Al-Qadīr vs Al-Muqtadir get genuinely discriminated. Random-only distractors make the quiz trivially easy and teach nothing. |
| **A session must stay under ~5 minutes** | `SESSION_CAP = 20`, default `newPerDay = 3`. |

---

## 3. Architecture

Single HTML file. Three sections:

- **`<style>`** — all CSS, custom properties at `:root`
- **`<body>`** — fixed shell: `header` (brand + streak), `.topbar` (progress bar), `main#main` (all views render here), `nav` (3 tabs)
- **`<script>`** — data, state, SRS logic, renderers

There is no framework. Views are rendered by assigning `main.innerHTML` and wiring handlers imperatively.

### Data model

```js
const NAMES = [
  { n, ch, theme, ar, tr, en, note, scen, dua }, ...
]
```

| Field | Meaning |
|---|---|
| `n` | position in the Tirmidhī 99, 1–99 |
| `ch` | thematic group number, 1–27 — browsing only |
| `theme` | thematic group title, e.g. `"Raising and Lowering"` |
| `ar` | Arabic script |
| `tr` | transliteration, e.g. `"Al-Jabbār"` |
| `en` | English meaning |
| `note` | one-sentence theological reflection |
| `scen` | a real-life situation this name answers — powers Stage 2 questions |
| `dua` | a short invocation containing the literal token `{X}` where the name goes — powers Stage 3 questions |

`{X}` is substituted two ways:
- `duaBlank(nm)` → `"O ____, mend what is broken in me."` (the question)
- `duaFull(nm)` → `"O Jabbār, mend what is broken in me."` (the reveal)

`shortName()` strips a leading `Al-` for natural vocative form.

### Persisted state

```js
S = {
  cards: { [n]: { box, due, seen } },  // box 1–6, due = epoch ms
  newPerDay,        // 1 | 3 | 5
  streak, lastDone, // lastDone = "YYYY-MM-DD"
  newToday, newDate,
  totalReviews, totalCorrect,
  setupDone,
  list              // "tirmidhi99" — which ordering S.cards keys refer to
}
```

Written to `localStorage["asma_book_v2"]` as JSON, debounced 120ms.

### Migration off the book ordering

`S.cards` is keyed by `n`, so changing the name list would silently reassign every
saved box to the wrong name. `migrateToTirmidhi()` runs once on load whenever
`S.list !== LIST_ID`: it maps each old key through `LEGACY_ORDER` (Yousef's 100
transliterations, index 0 = old `n` 1) to the new `n` via transliteration match.
77 of the 100 carry over with box and due date intact; the 23 names absent from
the Tirmidhī list are dropped; the 22 names new to it start unseen. Streak,
totals, and `setupDone` are untouched.

`LEGACY_ORDER` exists **only** for this migration — do not use it as a name list.

`Store` wraps storage with a three-tier fallback (`window.storage` → `localStorage` → in-memory) so it survives sandboxed contexts. Keep the fallback if you keep artifact compatibility; drop it if you go pure-web.

### Spaced repetition

Leitner boxes with fixed intervals in days:

```js
INTERVALS = [0, 1, 3, 7, 16, 35, 90]  // index = box
```

- Correct → `box + 1` (max 6)
- Wrong → `box - 2` (min 1) and requeued once more within the same session
- `due = now + INTERVALS[box] * DAY`

### Stage derivation

Stage is derived from `box` — it is not stored separately:

| box | stage | question types |
|---|---|---|
| 1–2 | `know` | name → meaning, meaning → name |
| 3–4 | `und` | scenario → name |
| 5–6 | `inv` | scenario → name, or blanked du'ā → name |

This is why a wrong answer drops the box by 2: it demotes a name a full stage, so the label always reflects real ability.

### Views

| Function | Purpose |
|---|---|
| `renderSetup()` | first-run: "Where are you up to?" — tap last studied name, `seedUpTo()` marks all prior names as box 2 |
| `renderIntro()` | per-session plan: N to review, N new, estimated minutes, Start button |
| `renderToday()` | the card — new-name teaching card, or a stage-appropriate quiz |
| `answer()` | grades, recolours options, shows reveal panel with meaning + du'ā |
| `renderDone()` | session complete, streak update, "learn more"/"practise" options |
| `renderBrowse()` | all 99 names grouped by theme, tap for detail |
| `renderStats()` | streak, counts per stage, accuracy, iḥṣā' explainer, settings |

---

## 4. Design language

Deep teal-green night background, illuminated parchment cards, gold accents. Islamic-manuscript feel without literal pastiche.

```css
--ink:#0c2624  --ink-2:#0f302d  --ink-3:#143a36   /* background */
--gold:#cba84f --gold-soft:#e0c982                /* accents */
--parch:#f6f1e3 --parch-2:#efe7d2                 /* card surface */
--sage:#5f8c73 /* correct, invoke stage */
--clay:#b06149 /* wrong */
--sky:#5b7f9e  /* know stage */
```

Fonts: **Amiri** (Arabic), **Cormorant Garamond** (display/serif English), **Inter** (UI). Loaded from Google Fonts — a public release should self-host these.

Cards have corner rules drawn with `::before`/`::after` and 8-point star SVGs at two corners. Max width 460px, mobile-first.

---

## 5. Content provenance — important before publishing

**All `note`, `scen`, and `dua` strings were written for this app.** They are concise summaries consistent with mainstream Islamic scholarship, not quotations from any author.

The name list itself is the enumeration in Jāmiʿ al-Tirmidhī 3507 — public domain, and the list found on virtually every poster and app. Nothing here derives from a copyrighted selection or ordering any more.

Worth stating plainly somewhere in the app: the hadith affirming that Allah has ninety-nine names is sound, but **the enumerated list is most likely a narrator's addition (*mudraj*), not prophetic text**, and other enumerations exist. The `theme` groupings are this app's own editorial convenience, not scholarship.

Before any public release:

- Consider having the content reviewed by a qualified person. This is religious material and errors carry real weight.

---

## 6. Known gaps / good next steps for a public release

Roughly in priority order:

1. **Arabic audio** — pronunciation per name is the single biggest learning gain still missing. Needs sourced/recorded audio + a play control on the card and reveal.
2. **Self-host fonts** and add `font-display:swap`; the app currently depends on Google Fonts CDN.
3. **Export / import progress** as a JSON blob — `localStorage` is fragile, and users will clear it or switch devices.
4. **PWA**: manifest, service worker, offline support, add-to-home-screen. This is a daily-habit app; it should work offline.
5. **Optional daily reminder** notification.
6. **Typed recall mode** — multiple choice is recognition; typing the transliteration is stronger retrieval. Should be optional.
7. **Accessibility** — audit focus states, keyboard nav, `aria-live` on the reveal panel, contrast on `.opt.dim`, `prefers-reduced-motion` is handled but verify.
8. **Split the file** if it grows — `names.js` (data) / `srs.js` (logic) / `ui.js` / `styles.css`. Keep the single-file build as the shipped artifact if you like the zero-install property.
9. **Tests** for the SRS: box progression, demotion on miss, `newToday` daily reset, streak continuity across a missed day, midnight rollover.
10. **Verify every Arabic string** — vowel marks and hamza forms should be checked by someone fluent before release.
11. **Second reference list** — optionally let users switch back to Jinan Yousef's ordering, or add the Ibn Mājah variant. `S.list` and `LEGACY_ORDER` are the seam this would build on, but `S.cards` is keyed by a single list's `n`, so a real toggle needs per-list card keys.

## 7. Bugs worth watching

- Streak uses `toISOString()` (UTC), so day boundaries are UTC, not local. Users in far-offset timezones may see a streak roll over at an odd hour. Fix by computing local `YYYY-MM-DD`.
- `renderDone()`'s "Learn more now" mutates `S.newPerDay` upward permanently rather than granting a one-off extra batch. Should use a separate `extraToday` counter.
- `answer()` identifies the correct button by comparing `textContent` to `en`/`tr`. It works because those strings are unique, but it's brittle — attach the name number as a `dataset` property instead.
