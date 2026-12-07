# De Minimis Safe Harbor Election (Tangible Property)

## Source
- 26 CFR §1.263(a)-1(f), eCFR current text as of the 2026-09-28 issue date (local copy at `reference/Raw/cfr-1-263a-1.xml`, retrieved via the eCFR API). Cited as [26 CFR §1.263(a)-1(f)(x)].
- IRS Notice 2015-82 (local copy at `reference/Raw/n-15-82.pdf`), pp. 1–5. Cited as [Notice 2015-82, p. X].
- Pub 527 (2025), p. 7 (confirms the election exists for rental activities; does not state a dollar limit). See `schedule-e-guide.md`.

## Applicable To
- **Forms:** Schedule E Part I, line 19 (deductible de minimis amounts); the election statement attached to the return (there is no form)
- **Workflow Steps:** Schedule E expense review; repairs vs. improvements; `/tax-audit`

---

## Rules

### What the election does
- A taxpayer who elects "may not capitalize under § 1.263(a)-2(d)(1) or § 1.263(a)-3(d) any amount paid in the taxable year for the acquisition or production of a unit of tangible property nor treat as a material or supply ... any amount paid in the taxable year for tangible property" that meets the conditions below. [26 CFR §1.263(a)-1(f)(1)]
- Section 1.263(a)-3(d) is the general rule requiring capitalization of improvements, so the safe harbor can reach small improvement costs. Notice 2015-82 says the safe harbor is "an administrative convenience whereby a taxpayer is permitted to deduct small dollar expenditures for the acquisition or production of new property or for the improvement of existing property, which otherwise must be capitalized under § 263(a)." [Notice 2015-82, pp. 2–3]
- Qualifying amounts "may be deducted under § 1.162-1 in the taxable year the amount is paid provided the amount otherwise constitutes an ordinary and necessary expense incurred in carrying on a trade or business." [26 CFR §1.263(a)-1(f)(3)(iv)]
- The safe harbor "does not limit a taxpayer's ability to deduct otherwise deductible repair or maintenance costs that exceed the amount subject to the safe harbor." [Notice 2015-82, p. 3]

### Taxpayer without an applicable financial statement (AFS) — conditions
All of the following [26 CFR §1.263(a)-1(f)(1)(ii)]:
- (A) No applicable financial statement (defined in (f)(4)).
- (B) At the **beginning of the taxable year**, accounting procedures treating as an expense for non-tax purposes amounts paid for property costing less than a specified dollar amount (or with an economic useful life of 12 months or less). No written procedure is required by this text for a taxpayer without an AFS (written procedures are required in (f)(1)(i)(B) for an AFS taxpayer).
- (C) The taxpayer **treats the amount paid as an expense on its books and records** in accordance with those procedures.
- (D) The amount paid does not exceed the per-invoice limit.

### Dollar limit
- The regulation text says **$500 per invoice (or per item as substantiated by the invoice)** for a taxpayer without an AFS, "or other amount as identified in published guidance." [26 CFR §1.263(a)-1(f)(1)(ii)(D)]
- Notice 2015-82 increased that limit **from $500 to $2,500**, effective for costs incurred during taxable years beginning on or after January 1, 2016. [Notice 2015-82, pp. 4–5]
- With an AFS the limit is $5,000 per invoice or item. [26 CFR §1.263(a)-1(f)(1)(i)(D)]
- The test is per invoice or per item substantiated by the invoice, not per QuickBooks line or per building class. A single invoice or check split across buildings is still tested at the invoice level. (Reading of the "per invoice" language; no IRS text in `reference/Raw/` addresses class splits.)

### Additional costs on the same invoice
- Additional costs such as delivery fees, installation services, or similar costs that appear on the same invoice as the property must be included in the cost of the property. If an invoice covers multiple properties with additional invoice costs, allocate them by a reasonable method (specific identification, pro rata, or weighted average), and each property including allocable labor must meet the limit. [26 CFR §1.263(a)-1(f)(3)(i)]

### Exceptions
- The safe harbor does not apply to inventory, land, or rotable, temporary and standby emergency spare parts. [26 CFR §1.263(a)-1(f)(2)]
- Section 263A may still require capitalization where amounts are direct or allocable indirect costs of property produced by the taxpayer or acquired for resale. [26 CFR §1.263(a)-1(f)(3)(v)]
- Property to which the safe harbor is applied "is not treated upon sale or other disposition as a capital asset under section 1221 or as property used in the trade or business under section 1231." [26 CFR §1.263(a)-1(f)(3)(iii)]

### All-or-nothing and materials and supplies
- The election must be made "for all amounts paid during the taxable year for property described in paragraph (f)(1) ... and meeting the requirements" of (f)(1)(i) or (ii). [26 CFR §1.263(a)-1(f)(5)]
- If the taxpayer elects, it must also apply the safe harbor to all materials and supplies that meet the requirements. [26 CFR §1.263(a)-1(f)(3)(ii)]
- Consequence: qualifying items cannot be selectively capitalized while the election is in effect for that year.

### How to make the election
- Attach a statement to the taxpayer's **timely filed original** federal return (including extensions) for the year the amounts are paid. [26 CFR §1.263(a)-1(f)(5)]
- Title: **"Section 1.263(a)-1(f) de minimis safe harbor election"**. Include the taxpayer's name, address, taxpayer identification number, and a statement that the taxpayer is making the de minimis safe harbor election under § 1.263(a)-1(f). [26 CFR §1.263(a)-1(f)(5)]
- It is not made on Form 3115, and it "may not be made ... before obtaining the Commissioner's consent to make a late election, by filing an amended Federal tax return." [26 CFR §1.263(a)-1(f)(5)]
- "A taxpayer may not revoke an election made under this paragraph (f)." [26 CFR §1.263(a)-1(f)(5)]
- For a partnership, the election is made by the partnership, not by the partners. [26 CFR §1.263(a)-1(f)(5)]
- Anti-abuse: manipulating transactions to avoid the limits allows the IRS to recharacterize. [26 CFR §1.263(a)-1(f)(6)]

---

## Your Situation Notes
- **Who elects:** Cloudbase Holdings LLC is a disregarded entity (user-stated), so the election is on the owner's Form 1040 for 2025. Gatsby Homes LLC is a partnership and makes (or doesn't make) its own election on its Form 1065.
- **Deadline:** the extended due date (10-15-2026 per the user's extension) is the last day for the original return carrying the statement. A late election by amended return needs the Commissioner's consent first.
- **Books:** condition (C) needs qualifying amounts expensed in QuickBooks. NuCoast (2 invoices) and F&J (1 invoice) items are under $2,500 per invoice but were booked to `Building renovations`; to use the election they should be treated as expenses on the books.
