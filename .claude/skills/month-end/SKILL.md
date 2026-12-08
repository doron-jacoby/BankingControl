---
name: month-end
description: Monthly close of the user's real finances — sync, reconcile card settlements, classify open transfers and charges with the decisions already made, produce the Hebrew report and record what was learned. Use when the user asks for the month-end check, "סגירת חודש", or a month's review (e.g. "חודש ספטמבר").
argument-hint: "[YYYY-MM] (default: last completed month)"
---

# Month-end check

Run once a month, after the month has ended. The goal is a report the user can
trust, with only genuinely new questions left for them. Every run should leave
the next run easier: decisions become rules, and lessons are written down.

Reply to the user in Hebrew. They write abbreviations without the geresh
("חול" is חו״ל).

## Privacy: the repository is public

`doron-jacoby/BankingControl` is a public GitHub repository. Never commit
names of people, account or record IDs, amounts or dates of real movements.
Keep those in the encrypted DB (tag rules and their notes) and in Claude memory.
Merchant overrides in code use business names only, like the existing ones.

## 0. Prepare the code

Several workspaces and branches have produced different numbers from the same DB
before. Run everything from one checkout that holds all fixes:

```sh
git fetch origin
git branch -r --no-merged origin/main   # unmerged fixes? merge them first, or ask
```

The installed runtime carries an old copy of the package, so always point
`PYTHONPATH` at this checkout:

```sh
R="$HOME/Library/Application Support/PersonalFinance/runtime/bin/python3"
fin() { PYTHONPATH="$PWD/src" "$R" -m finance.cli "$@"; }
PYTHONPATH=src "$R" -m unittest discover -s tests   # must pass before touching data
```

`git diff --stat` first: other sessions may be editing the same tree. If
`load_tag_rules` fails with an unexpected keyword, the shared DB has columns
from newer code; merge origin/main.

## 1. Sync and back up

Always sync with this checkout, even if the DB was synced today: a sync by
older code silently drops fields (card billing dates, earlier-purchase
installments), and the next report double counts card settlements.

```sh
fin sync                       # 12 months back, through today
DATA="$HOME/Library/Application Support/PersonalFinance"
cp "$DATA/finance.db" "$DATA/finance-before-month-end-YYYY-MM-$(date -u +%Y%m%dT%H%M%SZ).db"
```

Back up before any DB write in this run (tags, reconcile --apply).

## 2. Review the month

```sh
fin review YYYY-MM > .context/review-YYYY-MM.json   # omit the month for the last completed one
```

It lists `warnings` (must be empty), `coverage` (must be `full`),
`card_settlements_to_reconcile`, `possible_duplicates` (card batches Financy
listed twice; exclude each later copy as `self_transfer` with a priority above
any category rule on it, after checking that only one settlement was paid),
spending per currency and category against the previous month, `to_review`
(each item with id, account_id, name and reasons) and `new_merchants`.

## 3. Card settlements

If `card_settlements_to_reconcile` > 0: `fin reconcile`, check the preview, then
`fin reconcile --apply` (standing approval). Only exact-to-the-agora matches
count. Near misses are noise with hundreds of card rows. When checking a
settlement by hand, compare it with single card charges too, not only per-day
sums. Never tag an unmatched large settlement as expense without the user.

## 4. Apply standing decisions

Read Claude memory before deciding anything: payee decisions, merchant overrides,
open items and month-end lessons (`project-transfer-payee-decisions`,
`project-month-end-lessons` and the rest of `MEMORY.md`).

- **Transfers** (`unresolved_transfer`): the payee is in `name`. If it is empty,
  fetch the raw row live without storing it:
  `FinancyClient(Credentials.load(MacOSKeychain())).transaction_rows(start, end)`,
  matching on the record id. The payee is in `creditorName`/`debtorName` or
  `description.additionalInfo`. A payee with a standing decision gets a
  record-specific rule:
  `fin tag expense --account-id … --record-id … --general-category … --priority 100 --note "Month-end YYYY-MM: …"`
  (or `self_transfer` / `income`). An equal-and-opposite pair between the user's
  own accounts on the same day is `self_transfer`. Tag rules cannot match on
  a payee name, so every month needs new record-specific rules.
- **Refunds** (`unresolved_credit`) of a known expense are tagged `expense`
  with the same category, so they reduce it. Investment movements are never
  for review.
- Anything without a standing decision is a question for the user. Don't guess.

## 5. Check categories

For `new_merchants` and `unclear_charge` items, check that `report_category`
is right. Financy's labels are sometimes wrong. Before claiming a pattern, query
the snapshot for the merchant's full history. When the user confirms what a
merchant is, add a `_xxx_merchant()` override in `src/finance/live.py` checked
early in `_general_category()` (like `_school_merchant`), update the README
paragraph on merchant overrides and add a regression test.

## 6. Report

No confirmation needed. Save where the user looks:

```sh
fin report --output ~/Documents/PersonalFinance/monthly-overview.html
```

Check the figures in the report against `review`. If `card_settlements_to_reconcile`
in the output is above zero, go back to step 3.

## 7. Summary for the user (Hebrew)

1. The month's total, excluding and including overseas travel, against last month,
   and the largest category changes.
2. **Fees and interest, highlighted in their own section** (the user asked for it):
   every item in `review`'s `fees` list (bank fees, card fees and their waivers, FX
   fees, debit interest, minimum-fee top-ups), plus any other charge that looks like
   one, with date and amount and the month's total.
3. What was classified automatically and by which decision.
4. Numbered questions, one per open item: date, amount, name, and what you think it is.
5. Open items carried over from earlier months.
6. Links to the HTML and PDF reports.

The last column of the report is a count of review items, not an amount.
Say so if it appears.

## 8. Learn

After the user answers:

- Apply the answers as tags (backup first), rerun `review` and `report`.
- A decision that will recur (a payee, a merchant, a rule of thumb) goes to Claude
  memory. Update the existing file rather than adding a duplicate.
- Add anything that would have made this run faster or more accurate:
  generic lessons go to the Lessons list below (committed); private ones go to
  the `project-month-end-lessons` memory.
- Code changes: tests pass, commit, push (`git push`; `gh pr create` fails with
  the logged-in work account). Give the compare URL:
  `https://github.com/doron-jacoby/BankingControl/compare/main...<branch>?expand=1`.

## Lessons

- 2026-12 (October and November in one run): the last sync was seven weeks
  old, so check `finance status` first and close every month since the last
  run. Financy listed a whole debit-card batch twice, with billing days a day
  apart, and the bank paid it once; with the settlement it counted three
  times. `review` now reports such batches in `possible_duplicates`.
- 2026-12: when a trip spans two months, apply the foreign-currency-is-travel
  decision to the trip days in the next month too, skipping the year-round
  subscriptions.
- 2026-10: selecting rules to update by words in their note also caught an
  unrelated rule whose note mentioned the same payee. Select by the rule's
  fields (amount, record, category), print the matches and check them before saving.
- 2026-10 (September): the DB had been synced that day by main's code, without
  card billing dates. `reconcile` found no matches and the month's card
  settlements were double counted. Re-syncing with the merged code fixed it;
  `review` now warns about it.
- 2026-10: card charges with no `merchantName` (many abroad) carry the merchant
  in the raw `description.description`; the snapshot now keeps it. Checking-account
  fee and interest lines are kept too and count as bank fees.
- 2026-10: foreign-currency spending during a trip is travel, but the USD
  subscriptions that recur all year are not; check a merchant's months before
  tagging. A foreign-currency debit with no counterpart may be currency sold to
  someone (an exchange, not spending); ask.
- 2026-10 (September): fixes from the previous round sat on five unmerged branches;
  the routine now starts by checking `git branch -r --no-merged origin/main`.
- 2026-10: the installed runtime's package is older than the checkout. Always run
  with `PYTHONPATH` set to the checkout's `src`.
- 2026-09: per-day sums missed an exact match against a single card charge.
  Check single charges too.
- 2026-09: the report's last column was read as an amount; it is a count.
