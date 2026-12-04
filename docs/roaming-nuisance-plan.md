# Plan: a roaming nuisance (for Phil to review)

> Status: **proposal, not yet implemented.** Goal: instead of the agent staying pinned in the corner and commenting, have it **move around making comments where it's near.**
> Source briefing + open questions below; nothing here changes app behavior until we build it.

## Current state (2026-12-04)

- **Pet is parked.** `app/main.js` creates one transparent, frameless, always-on-top `BrowserWindow` (`WIN_W`/`WIN_H` = 380) at the **bottom-right corner**. It's an accessory app (never frontmost), `focusable: false`, click-through with `setIgnoreMouseEvents(..., { forward: true })`. Nothing moves the pet except sabotage.
- **Movement already exists.** `app/src/actions.js` has eased `win.setPosition(...)`, glide-to / glide-home, `block_view` (glide to centre, hold 5 s, glide back), `singFloat(win, durationMs)` + `stopFloat` (glide across the screen while singing, one reversible `nudgeFrontWindow`, always glide home, never clicks), and a front-window move via AppleScript. `screen` is already imported in `main.js`. `watcher.js` knows the frontmost app/window; `screen.workArea` gives safe bounds.
- **Popups dodge the corner.** `app/src/popups.js` places ads/dialogs randomly but *avoids the bottom-right corner "where the pet lives."* If the pet roams, that assumption breaks.
- **Pause/safety exists.** `paused` (`⌃⌥M` closes popups + stops timers + sends `paused`), `⌃⌥Q` quit, `⌃⌥P` cascade, `⌃⌥U` annoyance levels, `SING` + `singFloat`. Roast content is whole-screen capture + app/title; nothing under the pet is blocked. Pet speaks from inside its own window (speech bubble travels with it).
- **Safety model (from `context/BRIEF.md`):** harmless sabotage only; never click, close, delete, send, submit; can't talk to it; no sound-by-default override (voice on); privacy filtering on brain output.

## Proposed change: a "roaming nuisance" mode

### 1. New `app/src/roam.js`
Extract/extend the existing window-movement helpers from `actions.js` (don't duplicate):
- `glideTo(win, x, y, ms)`, `glideHome(win, ms)`, `easeOut`, and
- `pickTarget(workArea, currentBounds, opts)` — pure geometry, unit-testable, no Electron.
Keep roaming orchestration thin on top.

### 2. Roam loop in `main.js`
`startRoam()` / `stopRoam()` mirroring `scheduleSing()`. Each cycle:
1. Pick a safe target inside `screen.workArea` (inset margins; never OS chrome; `ROAM_MARGIN`; `ROAM_MIN_DISTANCE` from current; optional bias toward frontmost window — see Q2).
2. Glide (easing) to it, rest `ROAM_REST_MS`, then **let the pet comment**, then repeat.
- **Comments originate where the pet is.** It already speaks from inside its own window; moving the window moves the bubble. Roast generation itself is **unchanged** (screen capture + `prompts/personality.md`). See Q1 for whether comments should be *about* what it sits near.

### 3. Movement vs. speech ordering
Move first, **then speak after arrival** (no moving target / moving audio origin). Never stack with `busy`, `paused`, or `singing`. Reuse `sayFixed` / `schedule()`. Optionally a slightly shorter roast interval while roaming.

### 4. Safe recenter + controls
- On `⌃⌥M` pause: `stopRoam()` + glide home.
- `⌃⌥Q` quit (no need to glide first).
- New **`⌃⌥C` "calm down / come home"**: recenter to bottom-right on demand.
- Never steal focus; keep `focusable: false`; `setIgnoreMouseEvents` forwarding correct as bounds change; clamp every target to `workArea`; no clicking underneath.

### 5. Popups avoid the moving pet
Update `popups.js` placement to read the pet's **current** `win.getBounds()` and avoid it, instead of hardcoding bottom-right.

### 6. Don't collide with existing sabotage
`block_view`, `nudgeFrontWindow`, `singFloat`, `drag_cursor`, and roaming share the pet's window. Add a single **window-busy guard**: roaming pauses during those actions / singing and resumes after, always ending at a safe spot.

### 7. Multi-display + reduced motion
Primary display for now (multi-display as a follow-up); `ROAM=off` kill switch; instant placement when reduced motion is requested.

### 8. Config (`.env` + `app/.env.example`)
`ROAM=on|off`, `ROAM_INTERVAL` (s between moves), `ROAM_SPEED` / `ROAM_MS`, `ROAM_MARGIN`, `ROAM_REST_MS`, `ROAM_MIN_DISTANCE`, `ROAM_HOME`. Optionally scale frequency/speed by `annoyance` level like ads/dialogs. Safe defaults; `ROAM=off` restores today's behavior. **Recommended default for this change: `ROAM=on`.**

### 9. Verification
- Extend `ACTION_TEST` with a `roam` self-check: glide out → back; log `getBounds()` before/after to prove bounds are clamped to `workArea`, min-distance holds, and home is restored; prove no stacking with singing/pause; prove popups avoid the pet; prove still non-focusable and click-through.
- Unit-test `pickTarget` geometry (pure) where a runner exists.
- Manual rehearsal on macOS (Screen Recording + Accessibility granted; moving our own window needs no extra permission).
- Safe fallback: any failure in roaming must never crash the app and always glide home / recenter; roast loop is independent.

### 10. Docs
Update `context/BRIEF.md` (hotkeys `⌃⌥C`, code layout `src/roam.js`, config, status, "not parked" change vs. today's "non-focusable popups avoid the pet corner"), `README.md`, `context/DECISIONS.md`, `app/.env.example`, `SHARED_CONTEXT.md`; note interplay with `singFloat` / `block_view`. This matches the doc-sync pass already done.

## Open questions for Phil

1. **What does "where it's near" mean?**
   - **(a) Roam to random safe spots** and speak from there; comments still roast the screen. *Simplest, safe.* **Recommended default.**
   - **(b) Drift toward / sit near the frontmost window** and comment *about* what it's near. Needs window bounds (`osascript ... bounds of front window`); still can't reliably know *which element* inside is relevant.
   - **(c) Spatially anchor comments** — drop a short speech/label near a random on-screen point (like fake dialogs), not just move the pet. Bigger change.
2. **Movement model:** smooth glide vs. snappy discrete jumps? Keep moving *continuously* while commenting, or **settle at a spot → speak → move**? (Recommend settle → speak → move; easier to read + safer.)
3. **Frequency / trigger:** roam on its own timer (every N s) **and/or** tie to `ANNOYANCE`, or move only just before each roast? And default `ROAM=on` (matches the ask) vs. opt-in?
4. **Scope:** keep popups separate (they already roam)? Is **multi-display** in scope now or a follow-up?
5. **Safety carve-outs:** anything roaming should never move over (e.g. never cover the OS chrome; minimum idle window; `⌃⌥M` always freezes + recenters)?

## Effort & risk

- **Effort:** contained — new `src/roam.js`, a `startRoam`/`stopRoam` in `main.js`, a window-busy guard, popup-placement tweak, config, one `ACTION_TEST` case, doc sync. Builds on existing movement code.
- **Risk:** window movement is the riskiest part (focus theft, clicking underneath, leaving the pet off-screen, colliding with singing/cascade/sabotage). Mitigations above: non-focusable + click-through preserved, clamp to `workArea`, single window-busy guard, always glide home, `ROAM=off`, `⌃⌥M`/`⌃⌥C`. Rehearse live on the demo machine.
- **Out of scope for this plan:** changing roast prompts/personality, capturing individual on-screen elements, multi-display (follow-up), anything that clicks or types under the pet.
