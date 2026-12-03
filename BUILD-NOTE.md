# HauntList Build Note

## Files created

- `index.html` - the whole app: HTML, CSS, and vanilla JavaScript in one file.
- `README.md` - what the app is, how to run it, and how ticking, storage, and share work.
- `BUILD-NOTE.md` - this file.
- `.kiro/specs/haunt-list-spec.md` - copy of the human-readable spec, including all 12 items with hints.
- `.kiro/steering/product.md` - product notes (a few lines).
- `.kiro/steering/tech.md` - technical notes (a few lines).
- `.kiro/steering/structure.md` - structure notes (a few lines).

All files are under `~/workspace/kiroween/staging-haunt-list/`. Nothing was opened, read, copied, or executed under `~/workspace/kiroween/spec-skeleton*`. No git commands, no npm/pip installs, and no network fetches were used.

## How each acceptance criterion is met

- Ticking stores immediately: the checkbox `change` handler calls `saveFound(found)`, which writes `localStorage` under the key `hauntlist-found-v1` on every tick or untick. Verified by reading `index.html` (handler and `saveFound` function).
- Ticks survive reload: on load, `loadFound()` reads `hauntlist-found-v1` from `localStorage`, parses it, and `render()` checks the matching boxes and applies the found styling. Verified by reading `index.html` (`loadFound`, `render`).
- Progress bar updates in real time: every tick calls `updateProgress()`, which sets the text to `N / 12 found`, sets the fill width to `N / 12 * 100` percent, and updates the `aria-valuenow` attribute. Verified by reading `index.html` (`updateProgress`, called from the checkbox handler and from `render`).
- Completed state when all 12 are found: `updateProgress()` adds the `show` class to the `#done-banner` element ("Hunt complete! You found all 12 items. Happy Halloween!") exactly when the count reaches 12, and removes it otherwise. Verified by reading `index.html`.
- Copy list as text: the "Copy list" button builds plain text (`HauntList - Halloween Scavenger Hunt`, the `N / 12 found` line, then one line per item marked `[x]` or `[ ]` with its hint) and writes it with `navigator.clipboard.writeText`, with a `textarea` + `execCommand("copy")` fallback. A status line confirms the copy. No account sharing and nothing is sent to a server. Verified by reading `index.html` (`buildShareText`, copy handler, `fallbackCopy`).
- Reset button: the "Reset" button clears the in-memory state, writes an empty state to `localStorage`, clears the copy status, and re-renders. Verified by reading `index.html` (reset handler).
- 12 items, exact seed content: the `ITEMS` array in `index.html` holds exactly 12 entries, with the names and hints copied exactly from the spec. Verified by counting the entries in the file (12) and comparing each name and hint against the spec.
- No horizontal scrolling at 375px: the page uses `box-sizing: border-box`, a `max-width: 640px` centered wrapper, a viewport meta tag, flexible buttons (`flex-wrap: wrap`), and a media query for screens up to 400px. No fixed-width elements wider than the viewport. Verified by reading the CSS in `index.html`. Not verified by a live browser render (see below).
- Static, relative paths only: single `index.html`, no build step, no external dependencies, no network fetches for assets, no absolute paths (no leading `/` asset paths). Verified by reading `index.html` and by the file list (no other asset files).
- English only, zero non-ASCII, no emoji: all files were checked for non-ASCII bytes (see verification below). Filenames are Windows-legal ASCII.
- Halloween palette: dark purple background (`#1a0b2e`, `#2a1545`) with orange accents (`#ff8c1a`).

## Verification done

- Read `index.html` after writing it: 12 items present, handlers and storage key present, progress and banner logic present, copy and reset handlers present.
- Checked all files for non-ASCII bytes with `grep -rP '[^\x00-\x7F]'` (expecting no matches) and listed all files with `find`.
- Counted the items in the `ITEMS` array (12) and checked the file list is exactly the 7 files above.

## Not verified (needs live browser testing by the coordinator after deploy approval)

- Live browser click-testing was NOT done: no browser was opened, no code was executed, and no page was rendered. The coordinator should click ticks, reload the page, confirm ticks survive, watch the progress bar, reach 12/12 to see the banner, click "Copy list" and paste the result, click "Reset", and check for horizontal scrolling at a 375px viewport.
