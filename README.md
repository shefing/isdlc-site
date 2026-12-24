# iSDLC showcase site

The site for Shefing iSDLC: short films, one real audit, and the long film in seven chapters. Hebrew by default; add `#en` to the link for English.

- `gen.py` writes `index.html`. Edit the text there, then run `python3 gen.py`.
- `subs.js` holds the subtitles: start, end and text per film and language.
- `v/` holds the films and their cover pictures.

The page carries a `noindex` tag until launch. Remove it in `gen.py` when the site goes live.

© Shefing. All rights reserved.
