# Persian edition of lshort 7 — work status

Source of truth for the English text: `../src` (upstream lshort 7.x, merged from oetiker/lshort).
This directory holds the Persian edition (XeLaTeX + xepersian). Files that exist
here override the ones in `../src` (see `TEXINPUTS` in the Makefile target `persian`);
**a chapter missing here silently falls back to the English file**, so check
that every `\include`d file exists in this directory before releasing.

## Build
`make persian` (see top-level Makefile) → `lshort-persian.pdf`.
Needs: xelatex, biber, makeindex, TeX Live fonts (Latin Modern), a Persian text
font (XB Niloofar, falls back to Vazirmatn, then Amiri), optionally IranNastaliq
(title only), and `--shell-escape` (standalone examples are compiled by lualatex).

## Differences from upstream engineering (see `lshort.sty`)
* XeLaTeX + `xepersian` instead of LuaLaTeX + polyglossia.
* `minted` replaced by `listings` (no Python/pygments needed). Shims: `minted` env,
  `\mintinline`, `\ltx`, `\inputminted`, `listing` float.
* `lshortexample.sty` copied and wrapped in `latin` (examples stay English/LTR).
* TeX Live 2026: `array` 2026/06 vs `bidi` 0.8 mismatch → stock array macros are
  restored (`\setRTLtable` has no effect; tables are LTR column order).
* `listings` + bidi: `\normalcolor` removed from `\lst@DeInit`.

## Chapter status
All chapters of lshort 7 are translated and `make persian` builds cleanly (318 pages).
| file | status |
|------|--------|
| title, copyright, contrib, transpreface, overview | done |
| basics, realworld, math, bibliography, spec, graphic, custom, appendix, deprecated | done |
| license | English GPL text on purpose, wrapped in `latin` |

## Known limitations
* Examples needing polyglossia/biber/beamer/minted-only features are `standalone`
  examples compiled by lualatex (or shown as source only via `lstltr`); outputs of these
  were not all inspected visually.
* Fonts missing from TeX Live (Source Serif/Sans/Code, EB Garamond) were replaced by TeX Gyre
  fonts in the `custom` chapter examples; the `nd` unit row was dropped (XeTeX has no `nd`).
* Index: `makeindex` is not UTF-8 aware, so `persian/lshort.ist` has no group headings
  and Persian entries are sorted by UTF-8 byte order (not alphabetical).
* Listings use CMU Typewriter (needed for Cyrillic/Greek in examples); 3 harmless
  `Missing character U+200F` warnings remain (`\tracinglostchars=2`).
* `transpreface.tex` statements were not re-checked against the final chapter list.

## Conventions
* Latin words in running text: `\lr{...}`. Example/code bodies stay untouched.
* Keep `\label`, `\index`, `\csi`, `\pai`, … exactly as upstream.
* ZWNJ (U+200C) in می‌, ‌ها‌ etc.
* Terms: command = فرمان، environment = محیط، package = بسته، document class = کلاس
  نوشتار (old edition: «طبقهٔ نوشتار»), preamble = مقدمه (preamble), typeset =
  حروف‌چینی کردن، bibliography = کتاب‌نامه، footnote = پانوشت، index = نمایه،
  figure = شکل، table = جدول، list = فهرست، section = بخش، chapter = فصل.
