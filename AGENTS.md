Cocktail Club PHL: a one-page static site (`index.html`, no build step) served at cocktailclubphl.com from this repo.

## Gotchas

- Bump `VERSION` in `sw.js` with every change to any file, a one-word fix included. The service worker serves from cache first, so returning visitors otherwise keep the old page. If you add a file, add it to `ASSETS` too.
- Before you change the next round, the seats or the archive, follow "Each quarter" in `README.md`. The date and venue appear in four places that must agree: the `#next` card, the `.ics` file, the Google Calendar link's `dates=` and the Venmo note.
- Mark a seat taken (`.seats i.taken`) only when Helen says the person has paid. Never infer it from anything else.

## Before you commit

Serve it with `python3 -m http.server 8000` and check the page in a browser. Pushing to `main` is fine without asking.
