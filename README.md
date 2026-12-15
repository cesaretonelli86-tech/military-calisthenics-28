# Military Calisthenics 28

Companion web app for the book *Military Calisthenics for Men Over 50*.

- One static page (`index.html`): no server, no accounts, no API keys. Fonts and illustrations are inside the file.
- Works offline after the first visit (`sw.js`) and can be added to the home screen (`manifest.webmanifest`).
- Progress is saved on the reader's phone (browser storage). Readers can move it with the backup code in *Progress*.
- QR addresses from the book: `/day/1` … `/day/28`, `/ex/1` … `/ex/20`, `/warm-up`, `/cool-down`, `/food`, `/privacy`, `/terms`, `/phase-2`, `/start`, `/timer` are redirected by `404.html` to the right page.

When you change `index.html`, also change `VERSION` in `sw.js` so phones pick up the new version.

Privacy: the app has no cookies, analytics or server-side storage. Its privacy policy is at `#privacy` (also `/privacy`).
