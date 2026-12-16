# Read Tracker

A personal book tracker, replacing Goodreads. Every book sits on one of five shelves (Want to read, Owned, Currently reading, Read, Didn't finish), and an owned book can also be on Want to read, with formats, themes, reading dates and rereads, plus filters and a monthly view of books finished. Books are added from a Google Books search, with Open Library as a fallback.

This repo holds **only the app**: one `index.html`, a manifest, icons and `version.json`. It contains no reading data, no keys and no tokens.

## How privacy works

- The library lives in a separate **private** repo (`read-tracker-data`), as `data/library.json`, `data/index.json` and `data/overrides.json`.
- The app reads and writes that repo through the GitHub API, using a fine-grained token scoped to that one repo (Contents: Read and write, nothing else).
- The token, the Google Books API key and a passcode are entered once per device and kept in that browser's local storage. They are never committed anywhere.
- The Google Books key is restricted to this site's address and to the Books API.
- **Be aware:** this page's URL is public, as every GitHub Pages site on a free account is. Anyone who finds it sees only a setup or passcode screen and no data. The passcode is a convenience lock, not real security. The real protection is the private data repo and the token.

## Setting up a device

1. Open the site and enter a passcode, your GitHub username, `read-tracker-data`, your token and your Google Books API key.
2. On an iPad or iPhone: Share → **Add to Home Screen** for a full-screen app.

Changes save to GitHub a moment after you make them, and every device loads the latest when the app opens or comes back into view. Changes made offline are kept on the device and sent later.

## Hand corrections (`overrides.json` in the data repo)

- `"isbn:<isbn>": { "gb": "<Google Books ID>" }` uses this Google Books volume for an ISBN.
- `"t:<title>|<author>": { "gb": "<Google Books ID>" }` does the same for a book with no ISBN.

The **Find match** button on a book writes these for you.

## Troubleshooting

- **Red dot / "GitHub rejected the access token (401)"**: the token has expired or has the wrong permissions. Make a new one and update it in Settings. Changes made meanwhile stay on the device and sync once it works.
- **404**: check the username and repo name in Settings (they are case-sensitive).
- **"Google Books didn't respond"**: the key may be wrong or not allowed for this site; the search falls back to Open Library meanwhile.

Book details and covers from Google Books and Open Library.
