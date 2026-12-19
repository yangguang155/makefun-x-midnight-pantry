# Session note — Midnight Pantry Rescue Recipe Cards

- Contest: "Midnight Pantry Rescue Recipe Cards"
- Slug: `u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9`
- Repo: `yangguang155/makefun-x-midnight-pantry`
- Gate: program writes `/output/entry.txt`, UTF-8, multi-line, 600–950 characters (strict cap 1000).

## Process

Judge criteria, in order: (1) practical midnight pantry rescue card; (2) ingredients, exact ratios, step-by-step method, non-obvious pro tip; (3) single-pass clarity; (4) flavour and usefulness; (5) economy. Quality gate v2/v2.1 practical class: non-textbook technique + quantified result + worked example + failure check, shortest complete version.

Eight drafts (tuna-oil toasted rice, peanut spaghetti, chickpea smash, sardine pasta crumbs, oat congee, ramen carbonara, black bean quesadilla, tomato-egg) plus 3 decoy generic cards were blind-judged pairwise by a judge not involved in writing: ramen carbonara won 10/10, 3-0 against the decoys (judge flagged all 3 decoys as generic filler unprompted). A mutation round rewrote the winner five ways (detail, compress, tip swap, ratio clarity, failure-check) and blind-judged original + variants against the decoys: the detail variant won 8/8, 3-0 against the decoys, and became the final entry (902 characters).

## Why it won

Instant ramen is the canonical midnight staple; every quantity is exact; peas thaw in the noodle water; half a seasoning sachet is the correct salt level once mayo is in; and mayo as emulsion stabiliser is the non-obvious technique that stops the yolk sauce splitting or scrambling. The card carries its own failure checks (grainy sauce, blandness) with ordered fixes.

## Build / verification

Built locally in `~/workspace/makefun/entries/x-midnight-pantry/` with four files: `main.py` (stdlib only, ENTRY constant verbatim, docstring explaining why the card works, asserts 600–950 characters and multi-line, writes `$MAKEFUN_OUTPUT_DIR/entry.txt` defaulting to `/output`, UTF-8, no trailing newline, prints the entry), `README.md` (make.fun badges for this slug and repo, final text, judge criteria, quality-gate record, run instructions), `LICENSE` (MIT), and this `SESSION.md`.

Verified by running `main.py` with `MAKEFUN_OUTPUT_DIR` pointed at a temp directory: output `entry.txt` is byte-identical to the winning card, 902 characters, multi-line, no trailing newline.

- Editor revision 2 (2026-12-19): editor re-ran `main.py` with `MAKEFUN_OUTPUT_DIR` pointed at a temp dir; verified `entry.txt` is 902 characters, 9 lines, no trailing newline, matches the card quoted in `README.md`; entry text and `main.py` logic unchanged.
