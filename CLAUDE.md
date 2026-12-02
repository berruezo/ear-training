# Notes for Claude

## GitHub account

This is a personal project owned by **`berruezo`** on GitHub. Every git, `gh`, or GitHub-related operation for this repo MUST use that personal account — never the owner's work account.

Before running any `gh` command or `git push`:

1. Check `gh auth status` and confirm the active account is `berruezo`. If it isn't, run `gh auth switch -u berruezo` first.
2. Do not change `origin` from HTTPS back to SSH on machines that may have other GitHub SSH keys loaded — the HTTPS + `gh auth git-credential` setup is what keeps pushes pinned to the active gh account.
3. Local `git config user.email` for this repo should be the personal address used by `berruezo`, never a work address.

This rule is permanent. Even small slips (a stray push, a `gh repo fork` under the wrong account) are considered mistakes to avoid, not minor.

## What goes into the repo

This is a public repository. Anything committed here ends up readable by the entire internet. Before adding, editing, or staging ANY file that will be committed, apply these rules:

1. **No credentials of any kind.** No app passwords, API keys, OAuth tokens, session secrets, database URLs with embedded creds, signed JWTs, SSH keys, GPG keys, `gh` tokens, `.env` files, `*.pem`, `*.key`, cloud-provider keys, service-account JSON — none of it. Not in source, not in comments, not in commit messages, not in fixture files, not in screenshots.
2. **No runtime user data.** The `data/` directory holds password hashes and per-user settings — it stays gitignored. Never commit a snapshot of it, even "scrubbed".
3. **No personal information beyond what's already public.** The public GitHub username (`berruezo`) and the personal email associated with commit authorship are already exposed by the commit log and the repo URL. Do not add new personal details: real-world location, full legal name beyond the existing commit author, phone numbers, other email addresses, family / coworker names, etc.
4. **No machine- or environment-specific paths or identifiers** that reveal who the developer is or where they work. Don't bake `/home/<username>/...` paths, work email domains, internal hostnames, VPN addresses, employer-internal URLs, or similar into source or docs.
5. **If there is the slightest doubt** — about whether a value is a secret, whether content is private, whether something is safe to be public, or whether a new file should even exist — STOP and ASK the user before committing or pushing. The user has explicitly asked for this. "I'll just be careful" is not an acceptable substitute for asking.

This rule is permanent and applies to every interaction in this repo.

## Commit / push policy

This is an **AI-first project** — code changes are expected to come from the assistant, not from hand-editing. Every prompt that modifies a tracked file ends with an automatic commit AND push to `origin/main`. Do not ask the user for permission to commit or push — standing approval has been granted.

- **One commit per prompt** by default. Bundle every change a prompt produced into a single commit. Split into multiple commits only when the work clearly covers unrelated topics.
- **Subject line:** short, imperative description of user intent. **Body:** brief explanation of what changed and why. Always include the `Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>` trailer.
- **Push immediately** after each commit, after re-confirming `gh auth status` lists `berruezo` as the active account.
- **Reverts use new forward commits.** If the user asks to undo a prior change, create a new commit that reverses it and explain the reason in the message. Never `--amend` a pushed commit, never `push --force` to `main`.
- **Prompts that don't modify tracked files** (questions, explanations, debugging sessions without edits, running the app) require no commit.
- **This policy yields to the "What goes into the repo" rule above.** If a change might leak credentials or personal information, the "STOP and ASK" rule wins — do not auto-commit something that could be sensitive.

This policy is permanent and implicit. The user does NOT have to say "commit and push" — that's the default for every code-modifying prompt.

## Version management

The app version lives in `VERSION` in `main.py` and is served at `/api/version`. The frontend (`app.js`) fetches it on load and displays it in the footer as `vX.Y.Z`.

**The assistant manages version bumps automatically and transparently.** The user never needs to ask. On every code-modifying prompt, decide whether to bump and which part:

- **Patch** (`0.x.PATCH`) — bug fix, copy/style tweak, minor internal improvement, SEO / meta-tag update. Most commits fall here.
- **Minor** (`0.MINOR.0`) — new user-visible feature, new exercise, new page/view, new endpoint with meaningful functionality.
- **Major** (`MAJOR.0.0`) — architectural overhaul, breaking change to the public API, complete redesign. Reserved until the project is considered stable (currently pre-1.0).

The project is currently pre-1.0 (`0.x.x`), meaning the major digit stays 0 until the user explicitly declares the project stable/complete. When bumping, update `VERSION` in `main.py` as part of the same commit as the change. No need to inform the user unless they ask.

## Keeping documentation in sync

**This is a hard requirement, not a suggestion.** The project relies on `CLAUDE.md` (and to a lesser extent `README.md`) so any fresh Claude session can pick up work without re-reading the whole codebase. Every prompt that modifies tracked files MUST end with a deliberate doc-sync check: **does this change introduce context that a future cold-start agent would need to know, and that isn't already in the docs?**

If yes, update the docs **as part of the same commit** — not in a follow-up. The goal is that a cold-start agent reading the docs gains near-complete expertise about the project without needing to inspect the source. Source inspection should be confirmation, not first-time discovery.

**Skipping this step is always an error.** If you realize you forgot it after committing, fix it immediately in a follow-up commit and explicitly acknowledge the oversight. No feature is too small to document if it changes a public contract, adds a config option, or introduces a non-obvious constraint.

**Changes that require a doc update (non-exhaustive — when in doubt, document it):**
- New file, module, or significant function role.
- New server endpoint, or any change to an existing endpoint's contract (params, headers, response shape).
- New frontend view, route, key state object, or convention.
- New external dependency or system requirement.
- New configuration option, setting, or environment variable exposed to the user.
- New pattern or convention that future contributors are expected to follow.
- New gotcha, edge case, or non-obvious constraint discovered while making the change.
- Anything that adds or removes a step from the existing "Adding a new exercise" checklist.

**Changes that do NOT require a doc update:**
- Bug fix that preserves behavior shape and the public contract.
- Pure refactor that preserves the existing API.
- Adding tests that don't change what's being tested.
- Internal helpers used by only one caller.

If a fact would have helped you on this prompt and isn't in the docs, that's a sign the docs are missing context — add it. The cost of an extra paragraph in `CLAUDE.md` is trivial compared to the cost of a future agent making the wrong assumption from incomplete docs.

This rule is permanent. Doc updates are part of the change itself, not a separate task. The "no personal info" rule still applies — any doc update that might include sensitive information must pause for confirmation.

---

## How to approach tasks

**Consult this file before opening source files.** CLAUDE.md is written so a cold-start agent can understand the project's architecture, conventions, and patterns without reading the code. For any question about layout, structure, endpoints, frontend patterns, or conventions, derive the plan from the docs first. Only open source files for specifics the docs cannot provide — exact line numbers for edits, variable names not listed here, git remotes, and similar. Source inspection is confirmation, not first-time discovery.

---

# Project architecture

Read this before making non-trivial changes so cold-start sessions don't have to reverse-engineer the codebase.

## Layers

- **Server — `main.py`.** Single file using Python's stdlib `http.server.ThreadingHTTPServer`. No framework. Handles static files, exercise audio generation, auth (cookie sessions + PBKDF2), per-user settings and stats, and an admin panel.
- **Frontend — `static/`.** Vanilla JS SPA, no build step.
  - `index.html` — every screen is a `<section class="view" id="view-X" hidden>`; the router shows one at a time. Contains canonical/OG/Twitter Card meta tags, JSON-LD `WebApplication` structured data, and the theme-flash-prevention inline script.
  - `app.js` — routing, game state, audio playback, i18n strings (en + es), settings/stats sync, auth.
  - `style.css` — CSS-variable theming (`--bg`, `--text`, …) with light/dark variants on `[data-theme]`.
  - `vexflow.js` — bundled VexFlow. Don't modify.
  - `robots.txt` — allows all crawlers; includes `Sitemap:` pointer to `/sitemap.xml`.
  - `sitemap.xml` — lists all indexable URLs: canonical roots plus `?lang=en` and `?lang=es` variants for each page. Served via `STATIC_FILES` in `main.py`.

## Multilingual SEO

The site is fully translated (en + es). To signal this to search engines:
- `index.html` carries `hreflang` link tags pointing at `/?lang=en` and `/?lang=es`, plus `og:locale` / `og:locale:alternate`.
- `getInitialLang()` in `app.js` reads the `?lang=` URL query parameter first; if present it saves the value to `localStorage` and strips the param from the URL with `history.replaceState`. This means a Google result link like `https://ear-training.berruezo.es/?lang=es` lands in Spanish and then behaves like a normal navigation from that point on.
- The sitemap lists both language variants of every indexable page so Googlebot discovers and crawls them.
- **Audio.** Rendered server-side via `pyfluidsynth` against `TimGM6mb.sf2`. Central function: `render_notes_wav(midi_notes, note_duration_s, simultaneous=False)`.
- **Storage.** `data/users.json` (gitignored). Holds PBKDF2 password hashes, per-user `settings`, and per-user `stats`.

## Server endpoints

| Endpoint | Purpose |
|---|---|
| `/` and all SPA routes (`/interval-recognition`, `/chord-recognition/play`, `/scale-recognition/results`, `/account`, `/stats`, `/admin`, `/debug`, …) | Serve `index.html`. Listed in `STATIC_FILES`. Add new SPA routes here. |
| `/exercise?mode=&range=&direction=&tempo=&allowed=` | Interval exercise — returns WAV + `X-Interval`, `X-Notes`. |
| `/chord/exercise?allowed=&inversions=` | Chord exercise — returns WAV + `X-Chord`, `X-Notes`. `allowed` is a comma-separated list of chord keys (defaults to all). Keys: triads `major, minor, augmented, diminished`; sevenths (4 notes) `major7, dominant7, minor7, minor_major7, sensible7, diminished7`. `inversions=1` makes the server apply a random inversion (root / 1st / 2nd / 3rd) before rendering audio; the correct answer is still the chord type, not the inversion. Default `inversions=0` (root position only). |
| `/scale/exercise?direction=&tempo=&allowed=` | Scale exercise — returns WAV + `X-Scale`, `X-Direction`, `X-Notes`. |
| `/debug/notes?notes=…`, `/debug/info` | Internal debug tools (admin-only via UI). |
| `/auth/login`, `/auth/register`, `/auth/logout`, `/auth/me` | Session auth (cookie `session`). |
| `/api/settings` (GET/PUT), `/api/stats` (GET/POST) | Per-user state sync. |
| `/api/account/username`, `/api/account/password`, `/api/account` | Profile mutations. |
| `/api/admin/users`, `/api/admin/unlock` | Admin-only. |

## Frontend key objects (`app.js`)

- **`gameState`** — current game's state: `exercise`, `groups[]` (each with `audioUrl`, `notes`, `correctAnswer`, `userGuess`, timing, etc.), `currentIndex`, `score`, `playMode`, timer state, `allowedIntervals`, `allowedScales`, `allowedChords`, `chordInversions` (boolean). Reset on entry to `view-game` via `resetGameState()`.
- **`STRINGS`** — `{ en: {...}, es: {...} }`. Every user-visible string MUST exist in both. HTML uses `data-i18n="key"`, `data-i18n-aria-label="key"`, `data-i18n-title="key"`, `data-i18n-placeholder="key"`. `applyLanguage()` propagates.
- **`ROUTES`** — path → `view-X` id. The SPA router (`showRoute(path)` / `navigate(path)`) shows the matching view, handles `gameState.exercise` for exercise paths, and calls per-view init (`renderResults`, `renderStatsPage`, etc.).
- **`SCALE_I18N_KEY`** / similar lookup tables map exercise-specific values to i18n keys. Same pattern is the right one for any new exercise.

## Adding a new exercise — checklist

The three existing exercises (interval, chord, scale) all follow this pattern. To add a fourth, touch every item below or the integration will be partial.

### `main.py`
- [ ] Add the exercise's data dict near `CHORD_TYPES` / `SCALE_TYPES` (e.g. `MELODY_PATTERNS`).
- [ ] Add a picker function (`pick_<exercise>(...)`) returning the name + chosen MIDI notes (mirror `pick_chord` / `pick_scale`).
- [ ] Add a new endpoint `/<exercise>/exercise` in `Handler.do_GET` — parse query params, call picker, call `render_notes_wav`, write WAV + `X-<Exercise>` + `X-Notes` headers.
- [ ] Add three SPA routes to `STATIC_FILES`: `/<exercise>-recognition`, `/<exercise>-recognition/play`, `/<exercise>-recognition/results`.
- [ ] Accept `"<exercise>"` in `_handle_post_stats`'s `exercise not in (...)` check.

### `static/index.html`
- [ ] Add an `<a class="exercise-item">` tile in `#view-home`'s exercise-list, routing to `/<exercise>-recognition`.
- [ ] Add a `<section class="card view" id="view-<exercise>" hidden>` config view — exercise-specific config and allowed-items toggles first, then Game mode (Free/Timed/Streak) last, then the Start play-btn. **Game mode is always the last field before the Start button** — this order is a UI constraint that applies to every exercise config view.
- [ ] Add a `.<exercise>-grid` of guess buttons inside `#view-game`, hidden by default, alongside `#interval-answers` / `#chord-answers` / `#scale-answers`. Each button: `data-<exercise>="<value>"`.

### `static/app.js`
- [ ] Add en + es strings: name, description, any new labels, every answer value.
- [ ] Add the three routes to `ROUTES`.
- [ ] Update `showRoute()` so the config and play paths set `gameState.exercise = '<exercise>'` (do NOT set it for the `/results` path — results inherits).
- [ ] Update `exerciseBasePath()` to return `/<exercise>-recognition`.
- [ ] Update `syncExerciseUI()` — show/hide the new answer grid, set the title key.
- [ ] If the exercise has its own server params, add a `build<Exercise>Params()`; if it has its own tempo input, add the controls.
- [ ] Update `playCurrentGroup()` — fetch the new endpoint, read `X-<Exercise>` and `X-Notes`, set `g.correctAnswer`, set `g.unlockOffset` (0 if the user can guess as soon as audio starts).
- [ ] Update `updateGuessButtons()` — branch for the new exercise to apply correct/wrong/disabled classes to its buttons.
- [ ] Update `updateStaff()` if the exercise should render notation post-guess (skip if too many notes / different shape).
- [ ] Wire `.<exercise>-btn` click handlers: `handleGuess(btn.dataset.<exercise>)`.
- [ ] Wire allowed-items toggle clicks (mirror `.interval-toggle` / `.scale-toggle`).
- [ ] Update `answerKeysForExercise()`, `labelForKey()`, `exerciseTitle()` — all three.
- [ ] Update `capturePlayMode()` — switch on `gameState.exercise` to read the right `<exercise>-play-mode` radio.
- [ ] Update `makeEmptyGroup()` — add an `<exercise>: null` field.
- [ ] Update `resetGameState()` — capture exercise-specific allowed values.
- [ ] Update `gatherSettings()` / `applySettings()` — add the `<exercise>: { ... }` section so per-user settings persist.
- [ ] Update the global `change` event listener selector to include the new exercise's form controls; hook click handlers on toggle buttons and tempo +/- so they trigger `scheduleSettingsSave()`.
- [ ] Update `renderStatsPage()` — add `'<exercise>'` to the rendered sections list.

### `static/style.css`
- [ ] Add `.<exercise>-grid`, `.<exercise>-btn`, `.<exercise>-toggle` rules modelled on the `.scale-*` set, plus matching `@media` tweaks.

If any step is missed the app still partly works but breaks subtly — e.g. forgetting `applySettings` means the user's choices don't survive logout; forgetting `renderStatsPage` means games count but never appear in the stats page.

## Other recurring patterns

- **Config view field order** — in every exercise config view, exercise-specific options (allowed items, tempo, direction, etc.) come first; **Game mode (Free/Timed/Streak) is always the last field, immediately above the Start button**. Never place Game mode at the top.
- **Chord types** — defined in 3 places that must stay in sync: `CHORD_TYPES` (main.py), `CHORD_INTERVALS` + `CHORD_KEYS` (app.js, used for stacked-thirds staff spelling, which handles 4 notes generically), and the `.chord-btn` / `.chord-toggle` buttons in index.html (+ `chord*` i18n keys). All chord toggles default to on (`aria-pressed="true"`) except `minor_major7` which defaults to off; users who saved settings before this change retain their saved selection. Answer buttons for chords not in `gameState.allowedChords` are shown greyed/struck-through (`guess-disabled`), like scales. Every chord button (answer grid and config toggle) shows a name span plus a small light `.chord-intervals` subtitle with the intervals above the root (e.g. en `PM m7` / es `PM 7m` = perfect-major triad + minor 7th); the subtitle text comes from the per-chord i18n key `<nameKey>Intervals` (e.g. `chordDominant7Intervals`) because Spanish uses different interval abbreviations (Spanish interval abbreviations differ) — add one when adding a chord. The half-diminished chord is the "sensible" (leading-tone) 7th and is keyed `sensible7` (no separate half-diminished entry). Subtitle notation: `PM`/`Pm` = perfect 5th + major/minor 3rd, `A5` (es `5A`) augmented 5th, slashed 5 / slashed 7 = diminished 5th / diminished 7th (i18n strings store digit + combining slash U+0338; `applyLanguage()` turns each into a CSS-drawn `.slashed` span because fonts render the combining mark badly), 7ths as `M7`/`m7` (es `7M`/`7m`). Stats labels use `CHORD_I18N_KEY` (key → i18n key), so add new chords there too.
- **Post-guess staff for chords** — `renderStaff(target, notes, mode, chordType, clefOverride, rootMidi)` takes the target container explicitly. `#staff` (`.staff`, flex row) holds two `.staff-score` cells: `#staff-played` (the notes actually sounded, from `g.notes`, drawn **as played** — inversions keep their sounded voicing, e.g. C-E-G sounded as E-G-C; `rootMidi` = `g.rootNotes[0]` is passed so `spellChordAsPlayed()` spells the chord from its true root and places each tone at the sounded octave; without `rootMidi` the chord is stacked above its lowest note, used for `#staff-c`; clef picked by `pickChordClef()`, the one needing fewer ledger lines) and `#staff-c` (the same chord type in root position from C4, always treble). `#staff-c` is shown only when `g.chord` is set; intervals and scales keep the single played staff with `#staff-c` hidden. Both appear together on reveal and are cleared in `updateStaff()` when hidden.
- **Chord toggle selector** — the chord config view has two kinds of `.chord-toggle` buttons: chord-type toggles (have `data-chord` attribute) and the inversions toggle (`#chord-inversions-btn`, no `data-chord`). Any JS that targets chord-type toggles specifically (min-count guard, `captureAllowedChords`, `applySettings`) uses `.chord-toggle[data-chord]` — **not** `.chord-toggle` — to exclude the inversions button. Keep this distinction when touching chord toggle logic.
- **Chord audition after reveal** — once the answer is revealed (`g.userGuess != null`) every `.chord-btn` stays enabled (including ones outside `allowedChords`, which keep the `guess-disabled` look) and clicking one does NOT score a guess. Handled by `previewChordAfterReveal()` in app.js: clicking the correct chord calls `playCurrentGroup()` (replays the same audio); any other chord is built in root position from `CHORD_INTERVALS` on `g.rootNotes[0]` (same root as the correct chord) and played via `/hint?type=chord&simultaneous=1` + `playHintAudio()`. Before the reveal, chord buttons still go through `handleGuess()`.
- **Hint system** — `#hint-container` sits in the score row inside `view-game` (absolutely positioned at the right) and is **always visible**. It holds a row of five icon-only `.hint-btn` buttons (`.hint-icons`, no text, no menu); each has a `data-i18n-title` tooltip (native `title`, text from the same i18n keys as before) and a matching `data-i18n-aria-label`. Buttons, left to right: **Slow replay** (`#hint-slow`, intervals + scales only, hourglass icon), **Play arpeggiated** (`#hint-arpeggiate`, chords only, dotted rising-notes icon), **Root position** (`#hint-root`, chords only, visible only when `gameState.chordInversions` is true, target icon) — replays the chord in root position simultaneously using `g.rootNotes`; **Play cadence** is *not* in the icon row: it is a full-width `.play-btn.cadence-btn` (`#hint-cadence`, `hidden` by default, `.cadence-btn[hidden]` CSS rule needed) placed in `view-game` directly below the Play/Prev/Next `.game-controls` row (both wrapped in `.game-controls-stack`, 8px gap, so the card's 22px gap doesn't apply), 40px tall (shorter than Play), in the primary accent colour. It is visible only after the reveal and only for chords in `CHORD_CADENCE_OFFSET` (app.js: `dominant7` +5, `diminished7` / `diminished` +1 (`sensible7` deliberately has none), i.e. the chord they resolve to). The target is the major triad at `g.rootNotes[0] + offset`, voice-led from the **played** notes `g.notes` (any inversion) by `voiceLeadCadence()`: each voice moves to the nearest octave of a triad tone, every triad tone must appear, with 4 voices the bass tone is doubled (cadential 6/4 style, so G-B-D-F → G-C-E-G), and total motion is minimised; parallel 5ths/8ves and crossing are rejected, and hidden outer 5ths/8ves too, falling back to the rule-free minimum if nothing passes. Played via `/hint?type=chord&simultaneous=1`; the cadence is audio-only, never drawn on the staff. Adding a new resolving chord = add an entry to that table plus its i18n name keys; **Song mnemonic** (`#hint-song`, intervals only, hidden for unison class 0, music-note icon) — fetches `/hint?type=interval_song` which plays a well-known song starting from the exact root note, returns `X-Song-Name` header; the name is shown in `#hint-song-label` while it plays; **Eliminate an option** (`#hint-eliminate`, all exercises, minus-in-circle icon) removes one random non-eliminated wrong answer, pushing it to `g.eliminated[]`. Eliminate is **disabled** (not hidden) once the answer is revealed (`g.userGuess != null`) or when only 2 options remain. Root position and Song mnemonic are hidden after the reveal (Play cadence is the reverse: hidden until it); Slow replay and Play arpeggiated stay available after it. `updateHintState()` (called at the end of `updateAllButtons()`) keeps visibility/disabled state in sync. Hint buttons that need audio data (`g.notes`) clicked before the first Play are intercepted by a capture-phase click guard on `#hint-container`, which calls `playCurrentGroup()` instead. CSS rule `.hint-container[hidden], .hint-btn[hidden]` is required because author `display` rules would otherwise override the `hidden` attribute. `g.playCount` is incremented at the top of `playCurrentGroup()` (not in the `play` audio event) because headless Chromium may not fire the `play` event. `stopHintAudio()` is a function declaration (hoisted) so `playCurrentGroup()` can call it even though the hint code appears later in the file.
- **`/hint` endpoint** — `GET /hint?type=interval|chord|scale|interval_song&notes=<csv-midi>&tempo=<bpm>&simultaneous=0|1`. Returns WAV audio. Chords (simultaneous=0, default): sequential at 80 BPM. Chords (simultaneous=1): played simultaneously at 1.0s duration (root position replay). Intervals/scales: sequential at half the current tempo (min 40 BPM). `interval_song`: plays a well-known song mnemonic transposed to start from `notes[0]`, using `render_melody_wav()` with per-note durations from `INTERVAL_SONG_MNEMONICS`; responds with `X-Song-Name` header (e.g., "Star Wars"). Returns 400 on bad input, 404 if no mnemonic exists (e.g., unison). `eliminated` values in `g.eliminated[]` are always strings (interval class numbers, chord names, scale names) to match `btn.dataset.*`.
- **`INTERVAL_SONG_MNEMONICS`** — dict in `main.py` keyed by `(interval_class, 'asc'|'desc')` (class 1–12). Each value is `(display_name, [(semitone_offset, duration_beats), ...], bpm)`. Root is always `notes[0]` (lower note for ascending, upper note for descending). Offsets are transposed to MIDI absolute values with octave-clamping. The `render_melody_wav(sequence, bpm)` function renders the melody with per-note durations via the fluidsynth lock. Song choices can be refined independently — the data table is self-contained in `INTERVAL_SONG_MNEMONICS`.
- **Chords always sound 4 notes** — `pick_chord()` (main.py) pads a 3-note triad by repeating one randomly chosen tone one octave higher (C major → C4 E4 G4 C5), then sorts. 4-note chords are unchanged. `X-Notes` therefore has 4 entries for every chord. The triad root range reserves the extra +12. The played staff's `spellChordAsPlayed()` emits one entry per sounded note (not per chord tone), so all 4 noteheads show after reveal; the same letter in two octaves is one StaveNote with two keys. Every chord tone must still be present or it returns null (falls back to sharps-only spelling). `#staff-c` (root-position reference) still shows only the chord's tones.
- **`/chord/exercise` root notes** — always sends `X-Root-Notes` header with the root-position MIDI notes (saved before `apply_chord_inversion()` is called). Frontend stores as `g.rootNotes`. When inversions are disabled, `X-Root-Notes` equals `X-Notes`. `g.rootNotes` is used by the Root position hint.
- **Chord inversions** — when `gameState.chordInversions` is `true`, `resetGameState()` sets the flag from `#chord-inversions-btn[aria-pressed]` and passes `inversions=1` to `/chord/exercise`. The server applies a random inversion via `apply_chord_inversion()` in `main.py`; the user's answer is still the chord type. The setting persists in `chord.inversions` under per-user settings.
- **Adding a new setting** — `gatherSettings()` writes it, `applySettings()` reads it, and the change handler near the bottom of `app.js` schedules a save. All three must be touched.
- **Game preference persistence** — two mechanisms, same `gatherSettings()` blob. (1) Anonymous visitors: `scheduleSettingsSave()` mirrors the blob (minus `language` and `theme`, which have their own keys) into `localStorage` key `ear-training-settings` on every debounced change; `applyLocalSettings()` restores it synchronously at startup, before `initAuth()`. (2) Logged-in users: the same debounced save also `PUT`s `/api/settings`, and `initAuth()` → `applySettings(j.settings)` overrides the local copy. Because the local mirror is written regardless of login state, a logout followed by refresh restores the last-used settings on that browser. Excluding `language`/`theme` from the local blob is required so the `?lang=` URL param is not overridden on load.
- **Auto-advance toggle** — one global flag `autoAdvanceNext` (default `false`) shared by all games, stored as top-level `autoAdvance` in per-user settings (`applySettings()` treats a missing key as `false`). Exposed as native checkboxes (`.auto-advance-input`, wrapped in a `label.auto-advance-check` so clicking the one-line text also toggles it; no title) in three places: `#interval-auto-advance`, `#chord-auto-advance`, `#scale-auto-advance` in each config view (placed directly above Game mode, which stays last), and `#game-auto-advance` in `.auto-advance-row` inside `view-game` (below the game controls). All checkboxes are kept in sync by `syncAutoAdvanceCheckboxes()`; `change` calls `setAutoAdvance()` + `scheduleSettingsSave()`. Behaviour in `handleGuess()`: when on, a correct guess advances as before; when off, a correct guess sets `g.showStaff = true` and stays on the item (green answer, notes shown, Next enabled) exactly like a wrong guess. Read at guess time, so toggling mid-game affects the next guess. Wrong answers are unaffected.
- **Adding a new i18n string** — append to BOTH `en` and `es` blocks in `STRINGS`. Use a `data-i18n="key"` attribute in HTML (or call `STRINGS[lang][key]` in JS).
- **Routes shared across exercises** (`view-game` and `view-results`) — their back / finish buttons have their `data-route` rewritten dynamically by `syncExerciseUI()`. Don't hard-code per-exercise paths into those views.
- **Admin** — username literally `"admin"` (constant `ADMIN_USERNAME`). Exempt from permanent lock. Sees `/admin` and `/debug` entries on the home view.
- **Connections log IP** — `Handler._client_ip()` gives the visitor IP recorded in the page-view log (`/api/admin/connections`). In production the TCP peer is the Caddy container (e.g. `172.22.0.5`), so the function reads `X-Forwarded-For` only when the direct peer is loopback or a private address, and uses the rightmost entry (the one Caddy appended). Requests from a public peer ignore the header. Entries logged before 0.11.3 still hold the proxy IP.
- **Theme + language flash prevention** — the inline `<script>` in `index.html`'s `<head>` applies `data-theme` synchronously before CSS loads. Don't move it.

## Production deployment

The app is publicly hosted at **<https://ear-training.berruezo.es>**. There is no CI/CD pipeline — a manual deploy step (out of scope for this repo) is needed after pushing changes. When verifying a change end-to-end, prefer the local server; treat the public URL as the canonical live reference.

**Deploy (server):** the server has no development work of its own. `docker-compose.yml` sets `build: https://github.com/berruezo/ear-training.git#main`, so Docker clones `main` from GitHub and builds the image from the repo's `Dockerfile`. The deploy is one command, run from the server directory that holds `docker-compose.yml` and `data/`:

```bash
docker compose up -d --build
```

Consequences: the server must have pushed `main` before deploying (local uncommitted changes are never built), and `docker compose up --build` on a dev machine also builds from GitHub, not the working tree. Use `docker compose build` only after pushing. `data/` is a bind mount (`./data:/app/data`) that stays on the server and is never committed.

In production the app runs inside Docker (`docker-compose.yml` + `Dockerfile`). A separate Caddy instance acts as the HTTPS reverse proxy and terminates TLS. The two stacks share a Docker network: `docker-compose.yml` declares `caddy_default` as an external network and attaches the app service to it, so Caddy can reach the container by service name on port 8080. The Caddy stack is managed independently of this repo.

## Running locally for verification

System deps (Debian/Ubuntu): `apt install libfluidsynth3 timgm6mb-soundfont`. Soundfont path is hardcoded to `/usr/share/sounds/sf2/TimGM6mb.sf2`.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
PORT=8080 python main.py
```

Set `HTTPS=1` in production to add the `Secure` flag to session cookies. Omit it (or set it to `0`) for local HTTP development.

Then `curl http://127.0.0.1:8080/exercise?mode=melodic&tempo=120` (etc.) to smoke-test endpoints, or open the browser at the root.
