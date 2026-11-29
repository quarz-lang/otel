# Working on otel

A cog of Quarz (github.com/quarz-lang/quarz): its rules apply here.
Code, comments, commit messages and the docs are in English.

## Layout

- `Cog.toml` (`module = "OTel"`), `src/` (declarations only), `test/*_test.qz`
  (`require "test"`, Test::Case), README.md, LICENSE.
- Written in Quarz over its standard library only (`trace`, `http`,
  `json`, `crypto`, `time`): a subscriber of the standard `Trace` module
  that exports traces over OTLP/HTTP as JSON (W3C `traceparent`, a
  sampler, a bounded queue and a batch exporter). The design and its
  decisions are in quarz-lang/quarz#1213 (its plan notes and the
  maintainer's comments there).
- What leaves the process is deliberate: the libraries' attributes as
  mapped in one table, an exception's class and never its message, the
  OTLP headers (an API key) never in `inspect` or a message.

## Before committing

```sh
quarz check
quarz test              # interpreted
quarz test --release    # compiled
quarz test --doc        # the doc comments' examples
quarz doc --check
```

Use a `quarz` built from Quarz's main (`cargo build --release` there).
The tests run against an `HTTP::Server` stand-in on port 0 that takes
the place of a collector; the OTLP JSON is pinned against the
specification's example (`test/fixtures/otlp/`, with its source and
license). Trying the cog against a real collector is described in the
README and is never run in CI.

Long commands and waits (tests, builds, CI): follow the `long-jobs`
skill (run them with `run_in_background`, keep the log and `exit=$?`,
never use `pgrep -f` with a plain pattern).

- Work on a branch and open a pull request (below); stage files by explicit path.
- Have the branch's diff reviewed by an agent other than its author
  before the pull request leaves draft (commits on a draft are fine
  without it): a fresh subagent, or another session that reviews the pull
  request. One such review is enough; the pull request says which it was.
  Fix what it finds that needs no decision.
- Never print secrets (an OTLP header's API key); tests use made-up
  values.
- Do not put a `Claude-Session:` line in commit messages, nor a Claude
  session URL in pull request descriptions.

## Pull requests

- Open a draft pull request as soon as the branch has its first commit,
  while the local checks run: CI then runs in parallel with `quarz test`.
- Force-pushing after the review or the local checks changed
  the commits is fine at any stage (amend or rebase as needed, onto
  main too): the merge names the head commit it was approved on.
- A rebase onto main that applied without conflicts needs no local rerun
  of the full suite: CI runs it on the new head. Rerun the affected tests
  locally when the rebase resolved a conflict or main changed a path the
  branch touches.
- Mark it ready for review only when the subagent review of the branch's
  diff and every local check above have passed; from then on
  review every change, added or rewritten, before pushing it.
- The description says what was verified.

## Issues

- Open work lives in GitHub issues of the repository that owns the code,
  one per defect or change. The title is a sentence in the commit-message
  style, saying what is wrong or what is wanted.
- The body has the headings **Symptom**, **Reproducer**, **Cause** (when
  known; say when it is a guess), **Direction** (`Decided (date): ...`,
  or the options with a recommendation) and **Found in** (the pull
  request or review that found it).
- Labels: `bug`, `enhancement`, `documentation`; `soundness` when a
  guarantee of the type or ownership system breaks (the highest
  priority); `performance`; `design` when a language or API decision is
  needed; `needs-decision` while it waits for the maintainer;
  `after-0.1.0`.
- A bug found while implementing or reviewing that is outside the pull
  request's scope is filed as an issue that says which pull request
  found it, not fixed in that pull request nor left in a comment.
- A pull request that fixes an issue says `Closes #N` in its description.
  A decision taken about an issue is recorded as a comment on it.
