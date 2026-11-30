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

## What to load, and when

The rules about commits, pull requests and issues are the same in every
Quarz repository and are in skills: load the skill before the activity,
every time. The bullets after the table are the rules that cannot wait
for a skill to be loaded; they do not replace one.

| When | Skill |
|---|---|
| a branch's first commit; opening, describing or updating a pull request (a rebase, a force-push, a changed body); asking for a review, doing one or receiving its findings; marking a pull request ready; after one is merged or closed | `pull-requests` |
| filing an issue; recording a decision on one; finding a bug outside the pull request's scope | `issues` |
| starting or waiting for a long command (tests, builds, CI) | `long-jobs` |

- Work on a branch. Every pull request opens as a draft, as soon as the
  branch has its first commit, and its diff is reviewed by an agent
  other than its author before it leaves draft; it leaves draft only
  when that review, every local check above and CI have passed, and
  from then on every change is reviewed before it is pushed. Fix the
  findings that need no decision from the user; keep the ones that do,
  go on, and ask about them together when the work is done. When two
  review rounds of one pull request have each found a soundness hole,
  stop patching and report the holes and the options to the user.
- A bug found while implementing or reviewing that is outside the pull
  request's scope is filed as an issue that says which pull request
  found it, not fixed in that pull request nor left in a comment.
- Stage files by explicit path. A commit message says what changed and
  why. No `Claude-Session:` line in a commit message, no Claude session
  URL in a pull request's description.
- When a pull request is merged or closed, remove what it left behind at
  once (its worktree, its branches, the scratch directories):
  `pull-requests`, section 6.
- Never print secrets (an OTLP header's API key); tests use made-up
  values.
  Leave credential commands to the user (`! command`) unless they ask.
- The cog defines no version constant (`Foo::VERSION`): its version is
  `Cog.toml`'s, and a fetched cog's is its tag's (Quarz's docs/10).
