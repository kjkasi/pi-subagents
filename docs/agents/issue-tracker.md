# Issue tracker: Local Markdown

Issues and specs for this repo live as Markdown files in `.scratch/`.

## Conventions

- One feature per directory: `.scratch/<feature-slug>/`
- The spec is `.scratch/<feature-slug>/spec.md`.
- Implementation issues are individual files at
  `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01`.
- Record triage state in a `Status:` line near the top of each issue;
  see `triage-labels.md` for the role strings.
- Append conversation history under `## Comments`.

## Publish and fetch

When asked to publish, create a file under `.scratch/<feature-slug>/`,
creating directories as needed. To fetch a ticket, read its referenced path.

## Wayfinding operations

- Map: `.scratch/<effort>/map.md`.
- Child tickets: `.scratch/<effort>/issues/NN-<slug>.md`, with a `Type:`
  of `research`, `prototype`, `grilling`, or `task`, and a `Status:`.
- Blocking: list dependencies in `Blocked by: NN, NN`; a ticket is unblocked
  when all listed tickets are resolved.
- Frontier: scan for open, unblocked, unclaimed tickets; take the lowest number.
- Claim: set `Status: claimed` and save before working.
- Resolve: append the answer under `## Answer`, set `Status: resolved`, and add
  a summary and link to the map's Decisions-so-far.
