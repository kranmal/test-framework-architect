# Re-scan: do our tests cover what changed?

Use this when a framework already exists and the application has moved on. It does not repeat the eight phases.

Say something like:

> The app has changed. Check whether our tests cover the changes.

If the skill finds an existing framework it asks once: build a new one, or re-scan the existing one.

## What happens

1. **Starting point.** It uses the "Last scanned at" commit in `docs/coverage-map.md`. If there isn't one it asks: since the first commit, a date, a branch or tag, or the last release. It says the range before it starts.
2. **What changed.** Read-only git. Changes that cannot alter behaviour (comments, formatting, docs, lock files) are skipped, and it tells you so. The rest is grouped into plain-English behaviours, such as "customers can sign up for the newsletter".
3. **What is covered.** Each behaviour is marked **covered**, **partly covered**, **not covered** or **cannot tell**. "Covered" always names the test that would fail if the behaviour broke.
4. **Report.** A table ordered by risk (money, login, data loss and security first), then a short summary.
5. **Your choice.** Create tests for all gaps, pick which ones, or leave it for now. Nothing is written without your yes.
6. **Tests, one gap at a time.** Written in your framework's own style, run, and reviewed by you. It asks before changing existing files, shared helpers or config, and before installing anything.
7. **Proof the test can fail.** With your yes it makes one small temporary change to the app, shows the new test failing, then puts the change back exactly and shows it passing again.
8. **Record.** `docs/coverage-map.md` is updated with every behaviour and a new "Last scanned at" line.

## Example

A real test: the framework covered log on, log-on errors and log off. A later commit added a newsletter sign-up. The re-scan reported:

| Change | Status | Why it matters | Suggested test |
|---|---|---|---|
| Newsletter sign-up with email validation | Not covered | Low risk, but nothing would fail if validation broke | Valid address, plus invalid cases |

After you approve, it wrote a page object, a data file and a spec with five cases, and the whole suite passed (11 of 11). The new feature looked like this when the invalid case ran:

![Newsletter sign-up showing the message "Enter a valid email address"](images/newsletter-validation.png)

The resulting coverage map:

```text
Last scanned at: 46eba5f (2026-11-24)

| Behaviour                                                  | Status  |
|------------------------------------------------------------|---------|
| Customer can log on and see the accounts overview          | Covered |
| Bad log-on shows the right error (4 cases)                 | Covered |
| Logging off returns to the log on page                     | Covered |
| Newsletter sign-up accepts valid email, rejects invalid    | Covered |
```

The full instructions the skill follows are in [`references/rescan.md`](../skills/test-framework-architect/references/rescan.md).
