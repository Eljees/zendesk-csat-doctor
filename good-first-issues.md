# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Add --since and --until date filtering

Title: Add --since and --until date filters

Description: Add `--since YYYY-MM-DD` and `--until
YYYY-MM-DD` flags that keep only ratings whose
created date falls in the range, so a team can audit
one month at a time without editing the export. Both
bounds are inclusive, and a rating exactly on a bound
counts. The header block prints the active filter
when one is set, and the date range line reflects the
filtered rows. All checks run on the filtered rows
only.

Difficulty: Easy

Acceptance criteria: with `--since 2026-12-01 --until
2026-12-05` the sample file reports 22 rows read and
CSAT 71.43 percent; with `--since 2026-12-06` it
reports 7 rows read; a test checks both counts and
that a rating exactly on a bound is kept; the clean
file is unchanged without the flags; README documents
the flags.

## 2. Add a per-week CSAT trend table

Title: Print a per-week CSAT trend table

Description: Add a per-week table after the headline,
one row per ISO week that has at least one rated
ticket, with the week starting Monday, rated, good,
bad, CSAT percent, and response rate percent, in week
order. Weeks with no rated tickets are omitted. The
table uses the same deduped ratings as the rest of
the report, so a duplicate ticket counts once.

Difficulty: Easy

Acceptance criteria: the sample file shows the week
starting 2026-11-30 with 25 rated, 18 good, 7 bad,
and CSAT 72.00 percent, the week starting 2026-12-07
with 2 rated, 2 good, 0 bad, and CSAT 100.00 percent,
and the week starting 2026-11-16 with 1 rated, 0
good, 1 bad, and CSAT 0.00 percent; the clean file
shows the week starting 2026-11-30 with CSAT 90.00
percent and the week starting 2026-12-07 with CSAT
100.00 percent; JSON output gains a `by_week`
list with the same rows; a test checks both files.

## 3. Add --reason-map to normalize free-text reasons

Title: Add --reason-map to normalize free-text reasons

Description: Add a `--reason-map` flag that takes a
mapping like "slow:Slow response,late:Slow response"
and rewrites matching bad-rating reasons to a
canonical label before the reasons table is built, so
"slow", "Slow", and "took too long" all land in one
row. Matching is case-insensitive and trims
whitespace; a reason that matches no key is left
unchanged. The bad-without-reason check is unaffected,
because it only cares whether a reason is present.

Difficulty: Easy

Acceptance criteria: with `--reason-map
"took too long:Slow response"` the sample reasons
table is unchanged, still totaling 6 bad ratings
with a reason and showing Slow response 4, because
no sample reason matches the key; a test builds its
own CSV with one bad rating reasoned "took too long"
and one reasoned "Slow response" and checks they
merge into Slow response 2; a reason of "SLOW" maps
to "Slow response" when the key is "slow"; README
documents the flag and the matching rules.

## 4. Add --locale for non-English score labels

Title: Add --locale for non-English score labels

Description: Add a `--locale` flag that accepts a
small built-in set of non-English score labels, so
exports from a Zendesk instance localized in another
language can be audited without editing the CSV.
Start with German (`gut`, `schlecht`, `angeboten`,
`nicht angeboten`) and French (`bon`, `mauvais`,
`propose`, `non propose`), each mapping to good,
bad, offered, and unoffered. Matching stays
case-insensitive with whitespace trimmed, and an
unknown locale exits 2 naming the supported ones.
Numeric scores still need --scale-map.

Difficulty: Easy

Acceptance criteria: a CSV with scores `gut`,
`schlecht`, and `angeboten` audits cleanly with
`--locale de` and reports CSAT 50.00 percent for one
good and one bad rating; the same file without the
flag reports two invalid-score errors; `--locale xx`
exits 2; a test checks all three; README documents
the supported locales and their labels.
