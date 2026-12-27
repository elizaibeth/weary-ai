# 0006: Manual stories may be drafted from reporting, never published live

**Status:** accepted; the "never published live" rule is superseded by
[ADR 0007](0007-verified-manual-stories-from-reporting-publish.md)

## Context

A manual run (`story_url` in the Daily edition workflow, `--url` locally)
skipped discovery and ranking but kept every evidence rule. A story with no
primary source the pipeline can read stopped with `no_primary_source` before
any writing.

On 25 December 2026 the King's Christmas broadcast warned about AI. The BBC
reported it, but the only primary source is the speech on royal.uk, which
sits behind a Cloudflare browser challenge and refuses every automated
client. The editor picked the story by hand and could check it against the
broadcast, but the pipeline could not draft it.

## Decision

- **Only manual runs fall back to reporting.** `packet.gather` keeps the
  reporting pages it fetches for their links. With `reporting_fallback=True`
  (set by `daily` only when `story_url` is given) and no primary source
  found, those pages become the evidence. Each is still checked for the
  headline's subject and relevance, its passages are selected and
  quarantined like any other source, and the source limit applies. The
  source's provenance is `reporting`, which the writer sees on every
  passage, and the packet outcome is `reporting_only`.
- **A primary source still wins.** The fallback is used only when no
  primary source was found after following the article's links and the
  usual searches.
- **Such a draft is never verified.** The verifier and repairer still run
  against the reporting, but `_write_and_verify` reports the candidate as
  unverified with the issue "drafted from reporting only", first in the
  list. `run` therefore saves it as a draft whatever the auto-publish
  setting, and the Slack message and run log say why.
- **The editor publishes it.** After checking each claim against the
  original sources, the editor sets `draft: false`.
- **Automatic runs are unchanged.** Discovery candidates without a primary
  source are still skipped.

## Consequences

- A hand-picked story can reach a draft when its primary source is
  unreadable to automation (browser challenges, paywalled documents, video
  only).
- "Checked against its sources" means, for these stories, checked by the
  verifier against reporting and then by the editor against the original.
  The editor is responsible for the second check; nothing enforces it.
- The draft's `source_urls` lists the reporting pages, not a primary source.
  The editor may add the primary source by hand before publishing.
- The verifier can confirm a draft matches the reporting, not that the
  reporting is right.
