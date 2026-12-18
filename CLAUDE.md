# Project rules for Claude

## What this is

TenDigitPrimeCalculatorJava solves the Google billboard puzzle: it finds the first ten digit prime in
the decimal expansion of Euler's number `e`, in Java. It is an IntelliJ IDEA project. `README.md`
holds the references and the expected result (`7427466391`).

- `src/com/tendigitprimecalc/`: `TenDigitPrimeCalculator.java` with the logic and `Main.java` as the
  entry point.
- `TenDigitPrimeCalculatorJava.iml`: the IntelliJ module file.

## Building and running

Open in IntelliJ, or compile with a JDK:

```bash
javac -d out/production/TenDigitPrimeCalculatorJava src/com/tendigitprimecalc/*.java
```

Sibling repositories solve the same puzzle in Python and in Scala, the results have to match.

## Known quirks

- **Compiled classes are checked in.** `out/production/**/*.class` is tracked. That is the existing
  state, do not delete it as an unrelated cleanup, and do not expect it to match a fresh build.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.2.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.2`, `1.0.1`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
