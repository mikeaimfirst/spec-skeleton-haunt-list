# HauntList

A Halloween scavenger-hunt checklist web app, built for the Kiroween hackathon (SpecSkeleton, Skeleton Crew category).

## What it is

HauntList lists 12 Halloween hunt items, each with a hint. Tick an item when you find it. A progress bar shows how many you have found out of 12, and a banner appears when all 12 are found. You can copy your list as plain text to share it, and reset the list to start again.

## How to run

No build step and no install step are needed.

- Open `index.html` directly in a browser, or
- Serve the folder with any static file server and open the page.

Example with a local static server (optional, not required):

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/` in a browser.

The app works when served from a GitHub Pages project subpath, because it uses relative paths only and has no external dependencies or network fetches for assets.

## How ticking and storage work

- Each item has a checkbox. Ticking or unticking a checkbox saves immediately to `localStorage` under the key `hauntlist-found-v1`.
- Ticks survive a page reload and a browser restart on the same device and browser, because they are read back from `localStorage` on load.
- The progress bar (`found / total`) updates in real time on every tick.
- When all 12 items are found, a "Hunt complete!" banner appears.
- The "Copy list" button copies the list as plain text to the clipboard. Found items are marked `[x]` and unfound items `[ ]`, with each item's hint included. This is text copy only; there is no account sharing and nothing is sent to a server.
- The "Reset" button clears all ticks (and the stored state) so the hunt can start again.

## Files

- `index.html` - the whole app: HTML, CSS, and vanilla JavaScript in one file.
- `README.md` - this file.
- `BUILD-NOTE.md` - file list and how each acceptance criterion is met.
- `.kiro/specs/haunt-list-spec.md` - the human-readable spec.
- `.kiro/steering/product.md` - product notes.
- `.kiro/steering/tech.md` - technical notes.
- `.kiro/steering/structure.md` - structure notes.
