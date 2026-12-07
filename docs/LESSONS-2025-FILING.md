# Lessons learned: first full filing run (tax year 2025)

Generic and PII-free by design (AGENTS.md Rule 4). Figures, names and IDs stay in gitignored `analysis/` and `my-tax-docs/`. Rules and checks that came out of this run live elsewhere: [KNOWN-PITFALLS.md](KNOWN-PITFALLS.md) (pitfalls 15-18), [PRIVATE-DATA.md](PRIVATE-DATA.md) (tax-ID exposure) and `AGENTS.md` (workpapers and decision log).

## What worked
- **Per-entity workpapers first, software second.** Building the return by form and by property in Python, then entering it in tax software and comparing line by line, exposed errors that a "looks complete" review screen did not.
- **Python for every number, and a check after each unit entered.**
- **Written decision log:** every judgment call dated, so later sessions did not re-litigate.
- **Independent review of the extraction and the audit scripts** caught real script bugs before use.

## What went wrong, and the fix
1. **Software-imported prior-year data can be wrong** (see KNOWN-PITFALLS 15).
2. **Totals mean nothing until payments are entered** (see KNOWN-PITFALLS 16). Estimated and extension payments live on the federal screen, even for a state payment; Topic Search from a state screen redirects to federal.
3. **Browser automation is fragile:** the extension disconnects, tabs freeze, coordinates shift after each click. Re-screenshot before every click; use element lookup for dropdowns; avoid ctrl+A in some fields (it appended text instead of replacing); never batch past a screen whose layout can change.
4. **Reviewer expectations.** The software's "expert" is a generalist. Ask them to open a page and read it aloud; do not ask "is this right?". Keep rental, partnership and election questions for your own sources.
5. **Avoidable mistakes:** presenting a guess about a cause as likely; running an audit with inputs in the wrong fields (see KNOWN-PITFALLS 18); answering an eligibility-threshold question without checking the measure the program uses. All were caught because numbers were re-verified in Python.

## Records to have at the time, not after
- Mileage logs behind every mileage deduction entered.
- Hours logs behind any rental safe-harbor claim.
- Written confirmation of each K-1 participation answer from the entity's accountant.
- Confirmation that each election statement actually prints on the filed return, seen on a page rather than reported by a reviewer.
- Possible separate state late-payment penalty and interest billing.
