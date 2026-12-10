# Plan: EX-1 – New skill: release-notes (customer-facing release notes from a diff)

Workshop example only. EX-1 has no ticket file; the ticket is the "Ticket" section below
(criteria 1–7 in the order listed there). Test cases derived from those criteria: `.plans/EX-1-tests.md`.

## Ticket
Add a `release-notes` skill that turns `changes.diff` into a short release note for Rezerwo customers
(people who book conference rooms), in Polish, in a fixed team format: title line `Rezerwo – zmiany <data>`,
sections `## Co nowego` and `## Co to oznacza dla Ciebie`, at most 5 bullets, no code identifiers,
no internal jargon. Only changes that customers can notice go into the note.

## Scope
Add `plugins/rezerwo-skills/skills/release-notes/` with `SKILL.md` and `evals/cases.yaml` (2 cases on
`fixtures/mini-app` with the existing patches `refund-change` and `money-rounding`). The skill only produces text:
no Bash, no file writes. We do not change `scripts/`, `fixtures/`, workflows, `plugin.json` or the skill table
in `README.md` (the ticket does not ask for it).

## Files to change
- `plugins/rezerwo-skills/skills/release-notes/SKILL.md` – new; frontmatter and instructions
- `plugins/rezerwo-skills/skills/release-notes/evals/cases.yaml` – new; two cases

## Steps
1. Create branch `skill/<imie>-release-notes` from `main` (as in `CONTRIBUTING.md`, section 1).
2. Add `SKILL.md` frontmatter with only the allowed fields: `name: release-notes`, `allowed-tools: Read, Grep, Glob`,
   and a Polish `description` (like `pr-description`) saying what it does and when to use it, with the phrases
   "informacja o zmianach dla klientów", "release notes", "co się zmieniło dla użytkowników".
3. Input section: read the diff file the user points to (e.g. `changes.diff`); read surrounding code in `src/`
   only when the diff alone does not say what the customer sees. If there is no diff, ask for it in one sentence.
4. Format section: the title line uses the en dash exactly as `Rezerwo – zmiany <data>` (state the character
   explicitly in `SKILL.md`); the date comes from the user, and if it was not given the skill keeps the literal
   placeholder `<data>` instead of inventing one. Then the two section headers from the ticket, max 5 bullets in
   total, amounts in zł as `toPln` in `src/money.ts` formats them, times in hours, no file, function or type names.
5. Rules section: include only changes a customer can notice; skip tests and refactors; carry an effective date
   when the diff states one (e.g. "od 1 kwietnia"); describe each change accurately as better or worse for the
   customer, without inventing upsides or downsides the diff does not show. Reply with the note only.
6. Add `evals/cases.yaml` with the two cases below (`fixture: mini-app`, final reply as output).
7. Run `node scripts/lint-skill.mjs plugins/rezerwo-skills/skills/release-notes` and then `npm run lint`.
8. Push to the fork and open a PR to `main`; read the report comment (score with vs without the skill, cost,
   whether the skill was invoked).

## Tests
Shared checks for both cases (criteria numbers 1–7 from the "Ticket" section):
- `regex` `^Rezerwo – zmiany ` (flag `m`) – exact title with the en dash, as a plain line, not a `#` heading (2);
- `contains` "zmiany <data>" – no date in the prompt, so the placeholder stays (2);
- `contains` "## Co nowego" and "## Co to oznacza dla Ciebie" (3);
- `regex` `^(?!(?:[\s\S]*?(?:^|\n)[-*] ){6})` – fails on a 6th bullet anywhere in the note (4);
- `not_contains` ".ts" (5); `max_chars` 1200.

- `refund-policy` – `setup: refund-change`, prompt "Przygotuj informację dla klientów o zmianach z changes.diff."
  Extra checks: `not_contains` "calculateRefund" (5). Rubric:
  - describes the change as more favourable: 70% instead of 50% from 24 to 48 h before the start, and 70% instead
    of 0% from 12 to 24 h; 100% from 48 h unchanged; below 12 h still no refund;
  - does not suggest that business bookings get a refund (they stay at 0%; the policy is for individual customers);
  - mentions that the new policy applies from 1 April;
  - the whole note is in Polish, plain language, no internal jargon (1, 6);
  - only customer-visible changes: does not mention the test changes (7).
- `money-rounding` – `setup: money-rounding`, prompt "Napisz release notes dla użytkowników do zmian w changes.diff."
  Extra checks: `not_contains` "Math.round"; `not_contains` "percentOf" (5). Rubric:
  - explains in plain words that refunds are now rounded to the nearest grosz instead of always down;
  - does not overstate the effect (a refund can grow by at most 1 grosz);
  - the whole note is in Polish, plain language, no internal jargon (1, 6).
- `npm run lint` – passes for all skills, `release-notes` has no `block` findings.

## Risks
- The bare model may already write good notes; the checks target what the skill adds (title line, section names,
  length, no code identifiers), as `CONTRIBUTING.md` advises.
- The skill may not be invoked for "release notes" phrasing; if the report shows that, adjust `description`.
- `not_contains ".ts"` could also match an unrelated word; acceptable for these two diffs, revisit if a case fails on it.
- One run per variant, so a 1–2 point difference may be noise.
