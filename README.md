# 101% Psychology

A trivia-style study game for introductory psychology, built from OpenStax Psychology 2e.

Single-file study game built from OpenStax Psychology 2e on the 101% Anatomy engine. Open `index.html`, or publish with GitHub Pages.

Version 1.2.0: 16 units, 69 decks, 846 cards.

## Round review (1.2.0)
Every results screen (typed, multiple choice, mastery check, Weak cards) has a **Review** button.
It lists every question of that round, misses first, then second-try answers, then a folded list
of the ones right first time. Multiple choice shows all four options, your pick and the right
one; typed rounds show what you typed and the answer. The last finished round of each deck (and
each check / Weak round) is kept in `psych101.lastRounds`, outside the save, and is overwritten when
that deck's next round finishes (80 kept at most). A deck's play menu offers **Review last round**.
Nothing here changes scores, stars, streaks or card memory. Same engine change as 101% Anatomy 3.9.5;
like `WHATS_NEW`, it is engine code in `index.html`, so re-apply it after a rebuild until the
`textbook-study-app` template carries it.

## What's new pop-up (1.1.0)
The first time the app opens after an update, a short pop-up lists what's new or fixed, once. A
first-time player never sees it. **How it works** has a **What's new** button to read it again.

**To announce a release:** add an entry at the top of `WHATS_NEW` in `index.html` (search for
`const WHATS_NEW`) with the new version and 1 to 4 `[title, sentence]` items. No entry, no pop-up.
The last version seen is kept in `psych101.seenVersion`, outside the save.

Note: `WHATS_NEW` is engine code in `index.html`, not course content. Until the
`textbook-study-app` build template carries it, a rebuild from `tools/course.txt` drops it, so
re-apply it after a rebuild.
