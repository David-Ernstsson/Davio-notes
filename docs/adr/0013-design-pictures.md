# Design pictures move to a private bucket

Owner decision, 15 December 2026 ([#1121](https://github.com/David-Ernstsson/Davio/issues/1121)). Follow the [design bench](../product-experience/mockups/README.md) to review or publish a round.

At the decision, each full checkout included 1,458 learner mockup PNGs (about 496 MB). Redrawing a screen adds almost the whole picture again to Git history. Reviewing one screen should only need the pictures for that review.

## What goes where

Design pictures in Davio's `docs/product-experience/mockups` and Davio-content's `docs/image-authoring`, `docs/studio-mockups` and `docs/design-archive` will share one private Cloudflare R2 design bucket. Keep it separate from Studio's Authoring buckets and the buckets that serve published content. App and runtime assets and explicit test fixtures stay tracked in Git.

Store each distinct file once under the SHA-256 of its bytes. Never overwrite it. Each repository keeps a manifest mapping the paths in each set and round to hashes, byte sizes and media types. Identical pictures can appear in many rounds at the cost of one upload. Verify the upload before committing the reference. Git keeps the review notes, approvals, HTML, CSS, JavaScript, JSON and other source files.

This follows the storage pattern in [Davio-content ADR 0050](https://github.com/David-Ernstsson/Davio-content/blob/master/docs/adr/0050-studio-media-lives-in-a-bucket-git-keeps-the-record.md) and [#1148](https://github.com/David-Ernstsson/Davio-content/issues/1148). Studio's expiry rules do not apply. Keep every round, including rejected and superseded pictures. Any pruning requires both a proven backup and restore and a new owner decision.

## Opening a review

The same store holds learner app [review screenshots](../../src/app/evidence/README.md) under `src/app/evidence`. Reviewers can open the exact capture from a round without copying all prior screenshots into each checkout. Keep evidence notes in Git. Keep runtime assets and test fixtures outside the screenshot directory and available offline.

Screen and review records will link to a local viewer by set and round. An approval must still open the exact picture approved after later rounds arrive. The viewer reads the checkout's manifest, fetches only the selected set's missing pictures and checks their hashes. Worktrees share a disposable local cache keyed by hash. Keep credentials and temporary download URLs out of Git.

## Before removing pictures from a checkout

1. Inventory the existing sets and their links in both repositories. Upload every round, verify each file against the manifest and prove a restore from an independent backup by comparing hashes.
2. Update the skills and checks that expect committed pictures to use the manifests and viewer. From a fresh checkout with an empty cache, verify the links from screen and review records, the approved pictures and the sets' own pages.
3. Only after those checks pass, remove the migrated pictures from the current tree. Leave Git history intact, including old mockups and the archived web playable. Full clones still download that history. Future rounds stop adding picture bytes to it.
