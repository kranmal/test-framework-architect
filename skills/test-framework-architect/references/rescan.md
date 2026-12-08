# Re-scan mode: do our tests cover what changed?

Use this when a framework already exists (look for `docs/decisions.md`, `docs/coverage-map.md` or the test folders) and the user wants to know whether recent changes to the application are covered. It never needs the 8 phases again.

Everything is read-only until the user approves creating tests. Speak in plain English, no jargon.

## 1. Find the starting point
- If `docs/coverage-map.md` exists, use the "Last scanned at" commit or date recorded in it.
- Otherwise ask one question: scan since the first (baseline) commit, since a date, since a branch or tag, or since the last release. If the folder is not a git repo, ask the user to describe what changed, or point at the changed files.
- Say what range you are scanning before you start.

## 2. List what changed
- Read-only git only: `git log`, `git diff --name-status`, `git diff` on the files that matter. Ignore changes that cannot alter behaviour (comments, formatting, docs, lock files) and say you ignored them.
- Group the remaining changes into user-visible behaviours in plain words, for example "customers can now reset their password" or "the transfer API rejects amounts over the limit". One line each, naming the files behind it.

## 3. Check what is already covered
For each behaviour, look in the existing tests (feature files, specs, API tests, page objects) for a test that would fail if that behaviour broke. Judge by what the test checks, not by its name alone.
- **Covered**: name the test and what it checks.
- **Partly covered**: say what is checked and what is missing (for example the happy path but not the error).
- **Not covered**: nothing would fail if it broke.
- **Cannot tell**: say why (for example behaviour depends on data or a service you cannot see) and ask.
Never mark something covered without naming the test that covers it.

## 4. Report and advise
Show a table: change, status, why it matters, suggested test. Order by risk: money, login, data loss and security first. Then a short plain-English summary: how many are covered, partly covered, not covered, and which gaps matter most. If everything is covered, say so and stop.

## 5. Offer the choice
Ask with AskUserQuestion: create tests for all the gaps / let me pick which / not now (record the findings only). Never create tests without a yes.

## 6. Create the tests, one at a time
For each approved gap, follow the framework's existing conventions (its page objects, data layer, naming, language) and the Phase 6 style:
- show the test, run it, show the real pass or fail output;
- if it fails because the app is wrong, report it as a possible bug rather than weakening the test;
- ask "Does this match how you'd actually test this flow? What's missing?" before the next one.
Ask before downloading anything, before changing existing tests, and before changing shared helpers, page objects or config (new files are fine; say which existing files you want to touch and why). If dependencies are not installed, say so and ask before installing them unless the user already approved installs in this framework's Phase 2 (check the Phase 2 approval in `docs/decisions.md`; "no install yet" there only means nothing has been installed, not that installs were refused). If a first run of a new test fails and a re-run passes, do not hide it: re-run it a few times, report the flakiness and the likely cause (for example a slow external script on the page), and record it in `docs/decisions.md`. Do not commit or push without an explicit yes.
- Ask the review question once per gap (one behaviour), even if it needs several test cases. With more than one gap, ask them one at a time, never in a single card.
- **Prove each new test can fail.** After it passes, show that it fails when the behaviour breaks: with the user's yes, make one small temporary change per gap to the app (or its copy), chosen so that every case in that gap's test would notice it where possible (say which cases the change does not exercise), run the test, show it failing, then restore the change exactly and run again to show it passes. If the app cannot be changed safely, say so and mark the test "passes, not proven to fail" in the coverage map.

## 7. Record the result
Write or update `docs/coverage-map.md`: one line per behaviour the framework tests, including behaviours that were already covered before this scan (behaviour, status, test name, date), and a "Last scanned at" line with the commit hash and date. Add a line to `docs/decisions.md` for any new test conventions. Finish by telling the user what is now covered and what they chose to leave open.
