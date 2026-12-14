<!-- Keep this short: a reviewer should get the point in 30 seconds. Use short, plain bullet points a non-engineer can follow. Delete sections that don't apply. -->

*TL;DR:*
<!-- One or two plain sentences: what changed and why it matters to a user or reviewer. No file names, no jargon. -->

## What and why

<!-- 1 to 3 lines. Link the Linear ticket if there is one. -->

## Blast radius

<!-- What this can affect (pages, endpoints, data, deploy), then one line on rollback. -->

## Before / after

<!-- UI: screenshots at mobile and desktop widths. Behaviour: the command and its output. -->

| Before | After |
| ------ | ----- |
|        |       |

## How to review

<!-- Where to start, the one decision worth checking, what to skip (generated or moved code). -->

1. Start at
2. Check
3. Skip

## Evidence

- [ ] `npm run build` passes (astro check + static build). The repo has no CI, so paste the result
- [ ] Changed pages checked in a browser at mobile and desktop widths, no sideways scroll
- [ ] Links, images and alt text on changed pages work
- [ ] Docs updated for anything this change made stale (or listed below under Stale docs)
- [ ] No secrets or private contact details; nothing deployed from this PR

## Stale docs

<!-- Docs you found out of date but did not fix in this PR. Delete if none. -->

## AI models

<!-- e.g. Orchestrated by Opus 5.5 medium effort / Implemented by Sonnet 5.5 -->
