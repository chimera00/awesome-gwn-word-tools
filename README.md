# awesome-gwn-word-tools

> A curated list of word-game, puzzle, dictionary, and AI tools built by the
> [Grande Web Network](https://grandewebnetwork.com/). All free to use in a
> browser; most work offline after first load.

[![awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

## Why this list exists

If you're building a Scrabble/Wordle helper, puzzle app, ESL learning tool, or
anything that consumes dictionary-style data, the GWN family covers the full
stack: 15+ deployed tools, 11-language dictionaries, a real-time multiplayer
game server, and several open-schema APIs. This repo is a hand-maintained index
so you can find the right tool (or data source) in one place.

## Contents

- [Word Finders](#word-finders)
- [Games & Puzzles](#games---puzzles)
- [Reference & Dictionaries](#reference---dictionaries)
- [Fun & Niche](#fun---niche)
- [AI & Tooling](#ai---tooling)

---

## Word Finders

- **[A2Z Word Finder](https://a2zwordfinder.com/)** — Scrabble word finder, anagram solver, and word unscrambler in 11 languages. The GWN flagship.  
  `scrabble` · `anagram` · `unscrambler` · `multilang`
- **[A2Z Words](https://a2zwords.com/)** — Wordle blog + companion tools updated daily.  
  `wordle` · `blog` · `hints`
- **[iWord Finder](https://iwordfinder.com/)** — Satellite word-finder tool — quick lookups, no clutter.  
  `wordfinder` · `lite`
- **[Letters Into Words](https://lettersintowords.com/)** — Unscramble letters into all possible words; pattern and length filters.  
  `unscrambler` · `pattern`
- **[Word Unscrambler.ai](https://wordunscrambler.ai/)** — AI-assisted unscrambler with contextual suggestions.  
  `unscrambler` · `ai`

## Games & Puzzles

- **[Puzz.com](https://puzz.com/)** — Real-time multiplayer Scrabble variants + AI opponent. 12 SEO silo pages, live rooms.  
  `multiplayer` · `scrabble` · `games`
- **[Puzzle Depot](https://puzzledepot.com/)** — Crosswords, word-search, sudoku, trivia. Deep puzzle archive.  
  `crossword` · `wordsearch` · `sudoku` · `trivia`
- **[Wordle Wonk](https://wordlewonk.com/)** — Wordle helper + 1,100+ Lingle variant pages (themed Wordle-likes).  
  `wordle` · `lingle` · `variants`
- **[A2Z Arcade](https://a2zarcade.com/)** — 25+ HTML5 mini-games — play instantly, no install.  
  `html5` · `arcade`
- **[CrossBingo](https://crossbingo.com/)** — Bingo finder hub with crossword overlap patterns.  
  `bingo` · `crossword`
- **[All IQ Tests](https://alliqtests.com/)** — Six categories of IQ / cognition tests, shareable results.  
  `iq` · `quiz`
- **[A2Z Thingstodo](https://a2zthingstodo.com/)** — 50-city activity guides + a deep NYC directory.  
  `localguides` · `activities`

## Reference & Dictionaries

- **[A2Z Dictionary](https://a2zdictionary.com/)** — Straight-forward word definitions with cross-references.  
  `dictionary`
- **[Llexi](https://llexi.com/)** — ESL hub: learn English through word puzzles in 7 source languages.  
  `esl` · `multilang` · `education`
- **[iFind Wines](https://ifindwines.com/)** — AI-powered wine pairing and varietal discovery. Curated by an expert sommelier.  
  `wine` · `ai` · `pairing`

## Fun & Niche

- **[A2Z Dad Jokes](https://a2zdadjokes.com/)** — 365 daily jokes + searchable archive. Family-safe humor.  
  `humor` · `daily`
- **[A2Z eZines](https://a2zezines.com/)** — Seven vertical eZines on DIY, games, trivia, word play.  
  `ezine` · `content`

## AI & Tooling

- **[AI A2Z](https://aia2z.ai/)** — AI-adjacent explainers + tool launches.  
  `ai` · `content`
- **[No AI Fear](https://noaifear.ai/)** — Demystifying AI for the cautious — plain-English walkthroughs.  
  `ai` · `education`
- **[Grande Web Network](https://grandewebnetwork.com/)** — Corporate hub — about, membership, developer reference.  
  `corporate` · `about`


---

## Technical notes for developers

### Dictionary access

Most GWN dictionaries ship as edge-served JSON. You can GET any of the public
endpoints anonymously for low-volume use. For heavy use, [grab a membership](https://members.grandewebnetwork.com/)
to lift rate limits.

```bash
# Quick anagram lookup from the AWF backend
curl "https://a2zwordfinder.com/api/v1/anagrams?letters=TESTING&lang=en&limit=20"
```

### Multiplayer Scrabble protocol

The Puzz.com multiplayer server exposes a Colyseus-based room protocol; see
[puzz.com/dev](https://puzz.com/) for the schema (room types, tile state, scoring
hooks).

## Contributing

Found a bug or missing tool? Open an issue. This list is auto-regenerated from
a canonical registry; PRs to README.md directly will be overwritten. To add a
tool or fix a description, edit `TOOLS` in `github-readme-sync.py` in the
[gwn-backlink-automation skill](https://github.com/chimera00/awesome-gwn-word-tools#technical-notes-for-developers)
and open a PR against that.

## License

[CC0 1.0](LICENSE) — do whatever you want with the list.

---

_Last auto-regenerated: 2026-04-21_ · _Tool registry hash: `de8928143fa8`_
