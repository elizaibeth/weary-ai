# 0007: Verified manual stories from reporting follow auto-publish

**Status:** accepted. Supersedes the "never published live" part of
[ADR 0006](0006-manual-stories-may-draft-from-reporting.md).

## Context

ADR 0006 let a manual story with no readable primary source be drafted from
the reporting article, but always saved it as a draft. The first such story
(the King's 2026 Christmas broadcast, from the BBC) worked, but the editor then
had to find and approve the draft by hand. When the editor picks a story
manually they have already chosen it, and they want it published like any
other edition.

## Decision

- **A manual story drafted from reporting counts as verified when every claim
  passes** the verifier against the reporting, with no house-style issues and
  the relevance check passed. It then follows the auto-publish setting, like
  any other verified story (`WEARY_AUTO_PUBLISH`, and `--local` always drafts).
- **A claim that fails still keeps it a draft**, as for every other story.
- **It is always labelled.** The run log and the Slack message carry "evidence
  is reporting only: … claims were checked against the news report, not the
  original". For a live story Slack shows this under *Notes* rather than
  *Why it's not live*.
- Everything else in ADR 0006 stands: only manual runs fall back to reporting,
  a primary source still wins, and automatic runs are unchanged.

## Consequences

- No human check is needed before a manual reporting-only story goes live. The
  verifier confirms the article matches the reporting, not that the reporting
  is right, so the site's claims for these stories rest on the outlet's
  accuracy.
- `source_urls` for these stories lists the reporting pages only.
- An editor who wants to review first can run with auto-publish off, or check
  the post after it goes live using the Slack note.
