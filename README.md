# mued-vendor-spec

Lambda Feedback's own vendor-extension schema fragments for the
`x-lf` namespace, as used with [µEd-api](https://github.com/mued-api/spec)'s
`vendorExtensions` mechanism.

## What this is

µEd-api defines a generic, open-ended extension point —
`vendorExtensions` — attached to `ChatRequest.context`,
`ChatRequest.configuration`, `EvaluateRequest.configuration` and `User` on
requests, and to each `Feedback` item and `ChatResponse.metadata` on
responses.
Vendors namespace their own fields under a single top-level key,
`x-<platform-slug>`, inside `vendorExtensions` (OpenAPI Specification
Extensions style). µEd-api does not define, host, or validate any
vendor's fields under that key — each vendor owns and documents its own
schema fragment in its own repository. See µEd-api's
[`VENDOR_EXTENSIONS.md`](https://github.com/mued-api/spec/blob/main/VENDOR_EXTENSIONS.md)
for the namespace registry and the full rules.

This repository is Lambda Feedback's own answer to "what does `x-lf`
contain". It is the **target** contract for the next shimmy release, which
adds vendor-extension support across Lambda Feedback: the fields that
Lambda Feedback's platform, shimmy, the evaluation-function layer and chat
functions will send and expect under the `x-lf` namespace.

## Status

**No Lambda Feedback component sends or reads `vendorExtensions.x-lf`
yet.** Today the same data travels in µEd's open (`additionalProperties`)
slots instead, for example a flat `configuration.params`, top-level
`Feedback` keys, `context.summary` / `context.question` and
`user.preference.conversationalStyle`. [`docs/migration.md`](docs/migration.md)
maps each field from where it goes today to where it goes in `x-lf`.

This repo does not modify or fork µEd-api's spec. It is a standalone
companion describing one vendor's namespace contents.

## Schemas

All fragments live in [`schemas/`](schemas/), one file per logical
concept, in the same style as µEd-api's own `paths/**/schemas/*.yml`
(standalone YAML files, relative `$ref` between siblings, no
`components:`/internal refs).

| Fragment | Attaches to | Side |
|---|---|---|
| `EvaluateConfigurationXLf.yml` (+ `EvaluateCase.yml`, `EvaluateSymbol.yml`) | `EvaluateRequest.configuration.vendorExtensions.x-lf` | request |
| `FeedbackXLf.yml` | a `Feedback` item's `vendorExtensions.x-lf` (LaTeX, simplified and preview renderings go in core `Feedback.response` instead) | response |
| `ChatContextXLf.yml` (+ `ChatQuestion.yml`, `ChatQuestionPart.yml`, `ChatResponseArea.yml`, `ChatSection.yml`) | `ChatRequest.context.vendorExtensions.x-lf` | request |
| `UserXLf.yml` | `User.vendorExtensions.x-lf` (on both `/chat` and `/evaluate`) | request |
| `ChatTaskProgress.yml` (+ `ChatTaskProgressPart.yml`) | core `User.taskProgress` (not under `x-lf`: µEd already has this open field) | request |
| `ChatMetadataXLf.yml` | `ChatResponse.metadata.vendorExtensions.x-lf` | response |

## Current limitations

Known gaps in the target contract, left as they are:

1. **Multiple historical protocol generations.** LF's ecosystem has
   accumulated three overlapping generations of field names for
   conceptually the same data (e.g. `matched_case` vs. `matchedCase`,
   `is_correct` vs. `awardedPoints`). This repo models only the µEd
   generation, as it will look once it moves to `x-lf`. Older
   generations are out of scope here.
2. **No stable cross-wire IDs.** Modules, sets, and questions are
   identified only by positional array index/number today — there is
   no stable ID that survives reordering or edits. This repo documents
   that as a known limitation of the current shape, not something to
   design around here.

## Versioning

This repo has no formal versioning scheme yet. Once the shimmy release
that adds vendor-extension support ships, tag a release of this repo
that matches it.

## Composed spec: µEd-api + x-lf, all in one document

[`composed/openapi.yml`](composed/openapi.yml) is a generated,
single-file OpenAPI document: µEd-api's full bundled spec with these
fragments spliced into every `vendorExtensions` attachment point, and
LF's shape for the core `User.taskProgress` field. It's
a demo/preview artifact, not part of µEd-api's canonical spec — µEd-api itself can never bake in one vendor's
shape, since `vendorExtensions` has to stay generic for every vendor.
Open it in Swagger UI, Redocly, or Stoplight to see the full
"µEd-api + Lambda Feedback" contract in one place. It also adds four
named request/response examples (`chatWithLfExtensions`,
`chatWithLfExtensionsResponse`, `withLfExtensions`,
`exampleResponseWithLfExtensions`) alongside mEd-api's existing generic
ones, showing a full `/chat` and `/evaluate` request/response with
`x-lf` populated — each reusing its schema fragment's own `examples[0]`
rather than duplicating the content.

It's produced by [`scripts/compose.mjs`](scripts/compose.mjs), which:

1. reads a bundled `mued-api/spec` `openapi.yml` (produce one with
   `npm run bundle` in a checkout of that repo, or point `MUED_SPEC_PATH`
   at an existing one),
2. loads every fragment in `schemas/`,
3. adds them to the spec's `components.schemas`, and
4. splices an `x-lf` reference into each known `vendorExtensions` site,
   and `ChatTaskProgress` into `User.taskProgress` (erroring out if the
   upstream shape it expects has moved, rather than silently producing
   something wrong).

### Regenerating locally

```bash
npm install
MUED_SPEC_PATH=../spec/dist/openapi.yml npm run compose   # or omit the env var if mued-api/spec is checked out as a ../spec sibling
npm run lint:composed
```

### Keeping it current in CI

[`.github/workflows/compose.yml`](.github/workflows/compose.yml)
regenerates and lints `composed/openapi.yml` and commits it back to the
repo when it changes. It runs on pushes that touch `schemas/`,
`scripts/compose.mjs`, or the compose tooling's own config, plus a daily
schedule (and manual `workflow_dispatch`) to pick up upstream
`mued-api/spec` changes, since a push to that separate repo doesn't
otherwise trigger this workflow.

## License

[MIT](LICENSE).
