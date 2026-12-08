# Example run

A real end-to-end run of the skill: a Playwright + TypeScript framework (with a minimal login smoke test, data-driven error tests and a log-off test) for a small static banking demo app, using GitHub Actions for CI. Nothing was pushed or created on GitHub; the repository was only read.

## The app under test

![A demo bank log on page](images/app-under-test.png)

## What the skill produced

```text
.github/workflows/    CI pipeline
config/               environment settings
data/                 test data (log-on error cases)
src/                  page objects, fixtures, utilities
tests/smoke/          the quick check run on every pull request
tests/regression/     the fuller suite
docs/                 decisions, requirements, architecture, owner's guide, coverage map
README.md             clone-and-run in under five minutes
```

## The results

After the last phase the six tests pass and the HTML report is generated:

![Playwright HTML report showing 6 passed, 0 failed](images/html-report.png)

Phase 6 also adds one deliberate failing test to prove that a failure leaves a screenshot, a trace, a JUnit failure entry and an HTML report, then deletes it and re-runs everything.

## The moments that matter

- **Intake** ends with the "What your choices mean" note, for example: *"Web: you can test what people see and do in a browser. You cannot test things that only exist on the server unless you also choose API."*
- **Reality check.** The answers said the app was a single-page app. After reading the real repo the skill saw it was a static single file, said so, and asked what to change. The earlier answers and `docs/decisions.md` were corrected.
- **Hand-offs.** Each phase ended with the exact line, "Ready to move to Phase N+1? Or would you like to adjust anything?" and the final one with "Ready to write the final README? Or would you like to adjust anything?".

## What was not proven

The GitHub Actions pipeline was never run on a real GitHub runner, because nothing was pushed. It is checked for valid YAML only. The skill says this plainly in Phase 7.
