# stroke-order 書き順

**Write one of 80 Japanese kanji with your finger or mouse in brush ink, and get feedback on each stroke's order and direction.**

**[Try it in your browser](https://stroke-order-7cn.pages.dev)** (no install, nothing is uploaded) · [How it works](#how-it-works) · [What it doesn't do](#what-it-doesnt-do) · [Run it yourself](#run-it-yourself) · [Full detail](docs/details.md)

[![stroke-order showing the kanji 森 being written by Show me in red teacher's ink, with numbered strokes over a pale model and a practice grid](docs/demo.gif)](https://stroke-order-7cn.pages.dev)

<sub>A recording of the live app. "Show me" writes 森 (forest) stroke by stroke in red ink, numbered, over the pale model and the 田 practice grid.</sub>

Kanji are the Chinese-derived characters used in Japanese, and the order and direction of their strokes are taught as rules. The set here is the 80 kanji children learn in their first year of school. In a test that simulates sloppy writing, every one of the 80 [is completed](src/jvmTest/kotlin/strokeorder/FullSetTest.kt) (320 of 320 runs), and every skipped stroke (320 of 320) and every stroke drawn backwards (367 of 367) is caught. Those are simulated strokes, not real handwriting.

## What you can do

- **Pick a character** from groups (numbers, nature, people, everyday), or search by meaning (`fire`), reading in romaji or kana (`hi`, `ひ`, `mizu`), or paste the character.
- **Write on the sheet.** The brush is a flat tip held at an angle, so verticals come out broader than horizontals and sweeps taper to a point.
- **Get a specific answer after each stroke**, such as which stroke comes first and where it sits, or that you drew the right stroke the wrong way round.
- **Press Show me** to watch the character written in red, numbered stroke by stroke.
- **Earn the seal.** Write it correctly and a red seal reading 正 ("correct") stamps the sheet. Save the sheet as a PNG, or copy a link to the character.

## How it works

```mermaid
flowchart LR
  A[Your stroke] --> B[Resample to 32 points]
  B --> C[Compare with model strokes]
  C --> D[Check order and direction]
  D --> E[Feedback sentence]
  D --> F[Brush ink and seal]
```

| Step | Code | What it does |
|---|---|---|
| Model | [`SvgPath.kt`](src/commonMain/kotlin/strokeorder/engine/SvgPath.kt) | Reads the stroke paths of the KanjiVG data (an open kanji stroke database) into point lists |
| Compare | [`StrokeMatcher.kt`](src/commonMain/kotlin/strokeorder/engine/StrokeMatcher.kt) | Scores your stroke against each model stroke, forwards and backwards, on position, shape and heading |
| Judge | [`Practice.kt`](src/commonMain/kotlin/strokeorder/engine/Practice.kt) | Decides whether it is the next stroke, an out-of-order one, or the right stroke drawn backwards |
| Ink | [`BrushModel.kt`](src/commonMain/kotlin/strokeorder/ink/BrushModel.kt) | Turns pointer movement into a brush mark: width, slant, taper and dry streaks |

The matching code is plain Kotlin with no browser APIs, in `commonMain`. Only the web app is built here. The method, the full results table and the data are in [docs/details.md](docs/details.md#how-it-works).

## What it doesn't do

- The matching was tuned on simulated strokes, not on a collection of real learners' handwriting. Real writing will surface cases the test does not.
- Some first strokes are ambiguous, because there is nothing written yet to line up with. Keeping the pale model on avoids them.
- It follows one stroke-order tradition, the standard Japanese school order from KanjiVG. Accepted alternatives, and Chinese orders, are not accepted.
- Dots are not judged on direction, and a vertical stroke drawn without its hook is usually accepted.
- Writing needs a mouse, pen or finger. Keyboard users can pick characters and play Show me but cannot write.

The [complete list of limits](docs/details.md#honest-limitations) covers descriptions, the brush model and touch screens.

## Run it yourself

You need Java 21 and Node 22 or later. The first build downloads Gradle, the Kotlin plugin and webpack; the stroke data is committed, so it needs no network afterwards.

```sh
npm run build   # checks data checksums, builds the Kotlin/JS bundle, assembles dist/
npm run serve   # serves dist/ locally with its real headers
npm test        # Kotlin tests on the JVM and JS, data checks, build, browser tests
```

The browser tests need Chrome and write 右 with real mouse events, then 十 by touch at a phone size. More in [docs/details.md](docs/details.md#build-and-test).

## Credits

Stroke order, shapes and directions come from [KanjiVG](https://kanjivg.tagaini.net) by Ulrich Apel, licensed [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Everything under `data/` and the stroke-data file the site loads is CC BY-SA 3.0 too, kept apart from the MIT-licensed code (the MIT license covers the app's own code only; see [`data/LICENSE`](data/LICENSE)). Fonts are Noto Serif JP and Noto Sans under the SIL Open Font License 1.1. Everything third-party is listed in [docs/details.md](docs/details.md#licenses).

The built site ships every third-party licence in `THIRD-PARTY-NOTICES.txt`.

Built by [Ramen Protocol](https://ramenprotokol.pages.dev) with AI agents. [MIT license](LICENSE).
