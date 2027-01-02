# Runtime does not author Target-language content

[Shared ADR 0057](../product-pack/docs/adr/0057-lesson-composition.md) extends composition to interactive Excursions at cutover. Studio owns authored language and its verified position. Davio may select or omit each ask and construct exercises deterministically from approved material. The engine saves the actual lesson plan at start. The current published sequence remains in force until the [learning engine rollout](https://github.com/David-Ernstsson/Davio/issues/1585).

ADR-0002: learner-facing German is owned, pipeline-quality text. This ADR is the companion boundary: **where** that text may be created.

The app may **compose** a Practice Activity at runtime from already-approved Steps, Interactions, and Items (Learner state, Skill need, Destination, exposure, retrieval). It must not send Learner state to a model and expose new Target-language sentences. Story Chapters and Excursions are authored in the content pipeline; retries vary approved Items around a fixed narrative, they do not regenerate the scene.

The rejected alternative is runtime LLM authoring for personalization. It bypasses QA, provenance, and gym-copy, and would make every session an unreviewed draft.

**Consequence:** composition constraints (what may be mixed, what must stay together) are part of quality, not a later optimisation. A legal mix of approved Items can still be a bad sitting if the engine did not encode those constraints.

## Temporary exception: the pairs of a two-gap sentence (12 December 2026)

A sentence with two gaps plays as one answer, each option filling both gaps (Davio #818 round 4). Until Davio-content writes those pairs ([Davio-content #1556](https://github.com/David-Ernstsson/Davio-content/issues/1556)), the app combines them from the published per-gap choices: no new words, only which published choices stand together. It lives in one module and goes when the content ticket lands.
