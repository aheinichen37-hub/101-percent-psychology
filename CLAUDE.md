# Notes for Claude

101% Psychology is a single-file study game built on the 101% Anatomy engine by the `textbook-study-app` skill. Content lives in `tools/course.txt`; `index.html` is generated from it.

- **Edit content in `tools/course.txt`, then rebuild** with the skill's `build_course.py tools/course.txt .` Never hand-edit deck text inside `index.html`; the next rebuild would overwrite it.
- Andrew talks in raw, rambling thoughts. Catch side ideas into `IDEAS.md` under **Open** with the date.
- Version every release with semver (MAJOR.MINOR.PATCH): bump `version:` in `@app`, rebuild (it updates the footer, CSS comment and service worker cache).
- Card IDs are a deck line's position. After the first release: add new cards at the END of a deck, retire a card by starting its line with `~`, never insert, delete or reorder lines. `python3 tools/card_ids.py --update` locks them; run it with no flag before each release to prove nothing moved.
- Storage key prefix is `psych101` (save in `psych101.v1`). Never change it after release: it would look like a wiped save.
- Release checks, real output reported, before every push:
  1. `python3 tools/regress.py index.html --full`
  2. `python3 tools/correctness.py index.html`
  3. `python3 tools/groups.py index.html` (hand fixes in `tools/groups-overrides.json`, applied with `--apply`)
  4. `python3 tools/card_ids.py index.html`
- Ask before every push. Spec approved before any feature build.
- Later steps (not part of the first build): pictures (`figs/<n>.jpg` + `fig` fields), identification pictures, the body-filling Path, specimens. Follow the 101% Anatomy repo's specs for these.
