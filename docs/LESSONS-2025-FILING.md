# Lessons learned: first full filing run (tax year 2025)

Generic and PII-free by design (CLAUDE.md Rule 4). Figures, names and IDs stay in gitignored `analysis/` and `my-tax-docs/`.

## What worked
- **Per-entity workpapers first, software second.** Building the return by form and by property in Python, then entering it in TurboTax and comparing line by line, exposed three software errors that a "looks complete" review screen did not.
- **Python for every number, and a check after each unit entered.** Per-property nets matched the workpaper within whole-dollar rounding.
- **Written decision log** (`analysis/<client>-source-review.md`): every judgment call dated, so later sessions did not re-litigate.
- **Independent review of the extraction and the audit scripts** caught real script bugs before use.

## What went wrong, and the fix
1. **Software-imported prior-year data was wrong.** The online account carried stale carryovers (an invented QBI loss, a passive loss, prior depreciation) that did not match the filed prior return. One cost several hundred dollars of tax. *Fix:* before trusting a carryover screen, compare it to the filed prior-year forms. Search the software's topic list for each carryover type (QBI, NOL, passive, capital loss, depreciation).
2. **A refund/balance-due figure is meaningless until payments are entered.** The extension payment was missing, so "owe $5k" was really a refund. Enter payments before interpreting totals.
3. **Estimated and extension payments live on the federal screen**, even for a state payment. Topic Search from a state screen redirects to federal.
4. **Whole-dollar rounding** in the software produces small, expected differences from exact workpapers. Set the audit tolerance for that, not for errors.
5. **Browser automation is fragile:** the extension disconnects, tabs freeze, coordinates shift after each click. Re-screenshot before every click; use element lookup for dropdowns; avoid ctrl+A in some fields (it appended text instead of replacing); never batch past a screen whose layout can change.
6. **Do not print or screenshot the software's forms views:** they display tax IDs on screen. Read figures from summary screens or your own Python.
7. **Reviewer expectations.** The software's "expert" is a generalist. Ask them to open a page and read it aloud; do not ask "is this right?". Keep rental, partnership and election questions for your own sources.
8. **I made three avoidable mistakes:** presenting a guess about a cause as likely; running an audit with inputs in the wrong fields (it reported false failures); and answering a question about eligibility thresholds without checking the measure the program uses. All three were caught because numbers were re-verified in Python.

## Outstanding at filing
- Mileage for a spouse's vehicle was entered as directed but had no log behind it.
- Hours logs for the rental safe harbor were accepted on the owner's word.
- Active-participant answer for a partnership K-1 was a No while the K-1 says general partner; unresolved with the partnership's accountant.
- Whether both election statements print on the e-filed return was confirmed by a reviewer, not seen on a page.
- Georgia late-payment penalty and interest may be billed separately.
- Acceptance of the federal and state e-files is pending (not accepted as of 2026-10-01).

## Next steps
1. Confirm federal and state acceptance; save the filed PDFs to `my-tax-docs/` (gitignored).
2. Run `/tax-advisor` for 2026 planning (see time-sensitive items below).
3. Keep 2026 records so the rental safe-harbor hours and mileage logs exist at the time, not after.
4. Open PR for the two untracked curated references (`de-minimis-safe-harbor.md`, `rental-elections-and-safe-harbors.md`).

## Time-sensitive planning items
- 2026 fourth-quarter estimated payment (due in January) and the prior-year safe-harbor test.
- Extension and election statements for the next year need to be planned before the return, not at it.
- Possible extended time abroad: needs a preparer experienced in expat returns before the move.
