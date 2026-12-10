# Plan review: EX-1

Verdict: ready

Workshop example. There is no ticket file for EX-1 (Glob `**/EX-1.md` outside `.plans/` finds nothing);
the plan says so and embeds the ticket in its "Ticket" section, which was used for this review.
Second pass, after the plan was updated for the first review (1 critical, 2 major, 4 minor) – all of those are fixed.

## Findings
- [minor] The ticket does not say whether the title line is plain text or a Markdown heading. If the model writes
  `# Rezerwo – zmiany …`, the check `^Rezerwo [–-] zmiany ` fails. Fix: in step 4 say "plain first line, not a
  heading", or allow an optional `#` prefix in the regex (`^(# )?Rezerwo [–-] zmiany `).
- [minor] The acceptance criterion "at most 5 bullets" maps to step 4 but to no test (`max_chars` 1200 does not
  enforce it). Add a rubric item to both cases: "has at most 5 bullets in total".

## What is good
- The refund rubric now matches `fixtures/mini-app/patches/refund-change.patch`: 70% instead of 50% for 24–48 h,
  70% instead of 0% for 12–24 h, 100% from 48 h unchanged, no refund below 12 h, effective from 1 April.
- Step 4 names the real function `toPln` from `fixtures/mini-app/src/money.ts`; the date rule (from the user,
  otherwise the `<data>` placeholder) removes the invented-date problem and is covered by rubric in both cases.
- The `money-rounding` rubric is correct: `Math.floor` → `Math.round` in `percentOf` can raise a refund by at most 1 grosz.
- Every other acceptance criterion maps to a step and a test: format (regex and `contains` checks), no code
  identifiers (`not_contains` `.ts`, `calculateRefund`, `percentOf`, `Math.round`), only customer-visible changes
  (rubric "does not mention tests").
- Only allowed check types and 2 cases (within the 2–3 limit in `scripts/lint-skill.mjs`); frontmatter uses only
  allowed fields with `allowed-tools: Read, Grep, Glob`.
- Scope matches the ticket, steps are small and ordered, risks are listed, including the new `.ts` false-match risk.
