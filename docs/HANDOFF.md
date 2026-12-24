# Handoff notes

Running notes so anyone can pick up the work where it stopped.

## 2026-12-24: work with selected files (issue #16)

- Every file has a tick box. Clean, Save and Remove act on the ticked files, or on the whole list when nothing is ticked. The buttons say how many files they will use.
- Ctrl/⌘-click or Space ticks a file, Shift-click ticks a range, Ctrl/⌘+A ticks all, Delete removes the ticked files.
- Right-click menu: clean, save, remove, select all, select none.
- Fixed: files that could not be read were left out of a clean without a word. The message now counts them.
- Fixed: a failed clean-up of old results left the app stuck on "Working…".
- Fixed: the "stamp" animation on the verification card never played.
- The Clean and Save buttons stay in view on small windows.

## 2026-12-04: interface redesign, bug fixes, new features

### Design
The interface (`src/style.css`, `index.html`) now uses three materials, each with a single job:

- **Glass** for frames: the header, file list and options panels sit as frosted, translucent panels over a violet, pink and aqua gradient backdrop.
- **Soft extruded surfaces (neumorphism)** for controls: toggles, inputs, the language menu, file rows, the preset switch and the drop well.
- **Hard ink outlines with offset shadows (neubrutalism)** for decisions and verdicts: the Clean and Save buttons, status chips, format tags and the verification card. The card plays a short "stamp" animation once, when its result arrives.

Light and dark themes are defined as CSS variables at the top of `style.css`. The theme button cycles through system, light and dark, and the choice is stored in `localStorage` (`scruvix.theme`). Fonts are system fonts only, because the app has no network access and the CSP blocks remote fonts. Reduced motion is respected, and right-to-left layout is preserved for Arabic and Urdu.

### Bugs fixed
- After adding more files, the "could not be processed" count included errors from earlier batches.
- Options could be changed in the middle of a batch, so files in one batch were cleaned with different settings. Toggles and presets are now locked while cleaning.
- "Clear list", "Add files" and "Add folder" stayed active during a clean. Clearing during a clean discarded results that were still being written.
- The search filter text carried over to the next file and survived "Clear list".
- Wording said "images" in many places even though audio, video and PDFs are supported (all 8 languages).
- The workspace panels were visible before any file was added, because `.workspace { display: grid }` overrode the `hidden` attribute. A global `[hidden]` rule fixes it.
- The desktop Save dialog labelled every format as "Image".
- "Save all" stopped at the first file it could not write, and the interface was never told which files had already been saved. It now continues, reports how many could not be written, and fails only when nothing was written.
- Cleaned copies in private storage were deleted only at the next launch. They are now also deleted when the app exits.
- On phones the header overflowed and the options panel was squashed into a small scrolling box.

### Features added
- A remove button (×) on each file, and Delete/Backspace on the selected file. The file's private cleaned copy and thumbnail are freed.
- A keyboard-navigable file list (listbox): ↑/↓, Home, End.
- Shortcuts: Ctrl/⌘+O add files, Ctrl/⌘+Shift+O add folder, Ctrl/⌘+Enter clean, Ctrl/⌘+S save all, Esc stop. They are shown as button tooltips.
- Presets: "Recommended" (the previous defaults) and "Remove everything".
- Options are remembered between sessions (`localStorage` key `scruvix.options`).
- A summary bar: number of files, identifying fields, files with location, and verified files.
- A "Location" tag on any file that contains GPS or location fields.
- A progress bar while cleaning.
- Files without a thumbnail show their format, and the before/after preview is shown only when there is a picture to compare.

### Checks run
`node scripts/check_i18n.mjs` (8 languages, 172 keys, 0 problems), `npm run build`, `cargo fmt --check`, `cargo clippy --workspace --all-targets -D warnings`, `cargo test --workspace` (60 passed), a release build and the native self-test under Xvfb (passed).

### Ideas for next time
- The CLI cannot remove only GPS data, because the engine removes EXIF as a whole block. A per-field EXIF filter in `clear-core` would allow a "location only" preset.
- Consider a list virtualiser if users drop folders with many thousands of files. Today the list redraws in full.
