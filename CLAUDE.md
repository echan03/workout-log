# Workout Log

A single-file, phone-first web app (`index.html`, no build step, no dependencies) for logging a coach's workout programs. The user pastes a workout, logs weight and reps per set, then exports a text summary to send back to the coach.

## Run it
Open `index.html` in a browser, or serve the folder (`npx serve .`, or the VS Code Live Server extension). Test at a phone-sized viewport; the user mostly uses a phone.

## Data
- Everything is stored in `localStorage` under the key `workout-log-v1`. There is no backend.
- localStorage is per origin. The original copy ran as a claude.ai artifact, so logs saved there do not appear when this file is opened from disk or another host. Export anything worth keeping first.
- State shape:
  `{programs: [{id, ts, name, who?, from?, ex: [{n, w, p, s: [{l, p, wt, rp}], d, note, prev?}]}], pid, me, who, role, v2, v3, v4}`
  - `n` name, `w` warm-up text, `d` done flag, `note` free text, `prev` the coach's previous block (shown as "Previous").
  - Set: `l` label ("Set 1"), `p` prescribed text, `wt` weight logged, `rp` reps logged.
  - `p` on the exercise is the original prescribed text and is not kept in sync with edits.
  - Program `who` is the athlete (whose workout it is). `from` is who sent the link it came from.
  - `me` is this device's user name, from "You: … / Change" and the `#sMe` sheet. Export asks for it first if it's blank. Changing it renames `who` on your own programs too. `who` at the top level is the athlete filter (`""` means All). The `#people` filter row only appears when there are two or more distinct athletes.
  - `role` is `"athlete"` (the default) or `"coach"`, set by the Athlete | Coach toggle; see Coach view below.
  - `pid` is the selected program. `week` is a leftover from an old version and is unused.
- `v2`, `v3`, `v4` are one-time migration flags (comma-split sets, `a` -> `wt`/`rp`, removal of the old untouched seed programs). Keep them when adding new migrations.

## Key functions (all in the `<script>`)
- `parse(text)`: the coach's message. Blocks are separated by lines of `⸻`. Inside a block, paragraphs are separated by blank lines: the last paragraph is the new values, earlier paragraphs are "Previous". Lines starting `WU:` or `Warm-up:` are warm-ups. A trailing `(comment)` on a set line goes into the exercise note as `Coach: ...`. `3..75` is fixed to `3.75`.
- `buildSets(p)`: turns prescribed text into sets. Handles `x 2`, `Set 1-2:`, `NxM` as sets x reps (`2x8`, `1x4-5`), reps-first legacy `8x2`, comma reps (`x8,7`, `5,4,4`), and strips a trailing `!`.
- `parseExport(text)` / `isExport(text)`: re-import of an exported workout. The header is `Name (n/m done)` (athlete export) or `Name (program)` (coach export). Text after the colon on each `Set n:` line becomes the prescribed value, and `as prescribed` becomes blank. A `Notes:` line goes into that exercise's `note`.
- `exportText()`: builds the export. It starts with a header and an `Athlete:` line. Only done exercises are listed (name, `Warm-up:`, then `Set n: <weight>kg x<reps>`), then a `Not done:` line. `parseExport` reads `Athlete:` back into `who`.
- `fillFrom(p)`: splits prescribed text into weight and reps for the `→` button on each set (handles `87.5 x 8 reps`, `Max 10`, `33.75kg + 2 bars x8`).
- `did(s)`: formats a set's logged weight and reps for export.
- `card(x)`: renders an exercise in view mode or edit mode (tracked by the `editing` set). In edit mode, each warm-up line and each set's prescribed text is shown as `kg | reps` fields by `wrRow`. These are split with `fillFrom` and joined with `joinWR`. Storage stays text (`x.w`, `s.p`). Text that doesn't split cleanly (`splitWR(...).ok` false, e.g. `Max 10`, `AMRAP`) is shown as "Was: …" and only overwritten once the row is typed in.
- Details row (`#ren`): edits the workout name and the athlete (`who`).
- `addProgram(r)`: adds `{name, ex}` as a new program and selects it. Every import adds a new program; nothing is merged.
- "New from this" (`#next`): copies the current program with logged sets moved into each exercise's `prev` (`Set 1: 90kg x8`), and clears logged values, done and notes, ready for the next round.

## Coach view (`S.role === "coach"`, `coach()`)
- Every card renders through the edit branch of `card()` without tapping Edit. There's no Done editing button, no logging inputs, no `→` and no Mark done.
- Read-only: "✓ Done by athlete" (`x.d`), a "Did: …" line under each set (`did(s)`), and Previous. Notes stay editable.
- The footer buttons read New workout / Send workout. The count line is "N exercises · D done by athlete".
- The Add sheet shows an Athlete field (prefilled from the filter) and a Start blank button.
- The coach is never assumed to be the athlete: `who` isn't filled with `me` in Coach view.
- `exportText()` in Coach view lists every exercise with its prescriptions under a `Name (program)` header, so the athlete can paste the text if the link doesn't work.

## Share links (two-way: athlete <-> coach)
Either person can export a workout and the other gets an exact copy, including logged values, done flags, notes and Previous.
- The link is `<app url>#w=<base64url(deflate(JSON))>`. If `CompressionStream` is missing, it is `#j=<base64url(JSON)>`. It is in the hash, so it never reaches a server.
- The payload is `{v:1, name, ts, who?, from?, ex:[{n, w?, p?, prev?, note?, d?, s:[{p?, wt?, rp?}]}]}`. Empty fields are left out, and set labels are rebuilt on import. Bump `v` if the shape changes, and keep decoding old versions.
- `encodeProgram` / `linkData` / `shareUrl` build the link. `decodeLink(str)` finds a link anywhere in a string and returns `cleanProgram(...)` (checked and normalised) or `null`. Decoded data is capped at `LINK_MAX` (1 MB): `pipeBytes` stops decompressing once past it, so a crafted link can't expand without limit and freeze the tab.
- On load (and on `hashchange`), `checkHash()` opens the `#sImp` sheet to confirm, then clears the hash. Pasting a message that contains a link into Add program also imports it. This matters because chat apps open links in their own browser, which has separate localStorage.
- In the export sheet, **Copy** copies only the program text (`exportText()`) and **Copy URL** copies only the link, which is also shown in the read-only `#urlOut` box. **Share** sends both (`fullMessage()`: text + `Open in Workout Log:` + link). No link is made when the page is served from `file:`.
- Links only work when the app is hosted at a URL both people open (for example GitHub Pages).

## Constraints and conventions
- Inputs must stay at 16px font size or iOS Safari zooms in on focus.
- Do not use `alert`, `confirm` or `prompt`; the app was first hosted in a sandboxed page where they are blocked. Use the in-page `.sheet` panels (see `#sDel`).
- Colors are CSS variables with a dark theme under `prefers-color-scheme`. Keep both themes working.
- `navigator.share` can be blocked in embedded views, so the Share button falls back to copying the text.
- Keep it one file and dependency-free.

## Exercise formats the coach uses
`37.5kg 2x8`, `95kg x6-8`, `33.75kg + 2 bars x8`, `8 reps`, `Max 10!`, `Set 1: 92.5kg x8`, `WU: 30kg x8`, `27.5 x 8`.
