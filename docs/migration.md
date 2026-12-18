# Moving to `x-lf`: field mapping

Lambda Feedback already sends and reads every field in this repo's
fragments, but not under `vendorExtensions.x-lf` yet. Today they travel
in µEd-api's open (`additionalProperties`) slots. The next shimmy release
adds vendor-extension support, and the fields move to the locations
below.

Paths are relative to the request or response body. `x-lf` is short for
`vendorExtensions.x-lf` at the given location.

## `/evaluate` request

| Field | Today | With `x-lf` |
|---|---|---|
| Evaluation-function parameters | spread flat into `configuration.params` | `configuration.x-lf.gradeParams` |
| Grading cases | `configuration.params.cases` | `configuration.x-lf.cases` |
| Symbols | `configuration.params.symbols` | `configuration.x-lf.symbols` |
| Submission count | `configuration.params.submission_context.submissions_per_student_per_response_area` | `configuration.x-lf.submissionContext.submissionsPerStudentPerResponseArea` |
| Conversational style | `user.preference.tone` (free text; the core field only allows `FORMAL`, `NEUTRAL` or `FRIENDLY`) | `user.x-lf.conversationalStyle` |

Evaluation functions themselves do not change. They still receive one
flat `params` object, because shimmy rebuilds it from
`configuration.x-lf` (`gradeParams` spread, then `cases`, `symbols` and
`submission_context`).

During the move, shimmy accepts both shapes. If a request has both,
`configuration.x-lf` wins.

## `/evaluate` response (each `Feedback` item)

| Field | Today | With `x-lf` |
|---|---|---|
| Matched case | `matchedCase` | `x-lf.matchedCase` |
| Tags | `tags` | `x-lf.tags` |
| Case warnings | `warnings` (when sent) | `x-lf.warnings` |
| Any other key an evaluation function returns | top level of the item | `x-lf.<key>` |
| LaTeX rendering of the response | `responseLatex` | core `response.latex` |
| Simplified response | `responseSimplified` | core `response.sympy` |
| Pre-submission preview | `preSubmissionFeedback.{latex, sympy}` | core `response.{latex, sympy}` |

The last three move to µEd-api's own `Feedback.response` field, not to
`x-lf`.

## `/chat` request

| Field | Today | With `x-lf` |
|---|---|---|
| Conversation summary | `context.summary` | `context.x-lf.summary` |
| Set | `context.set` | `context.x-lf.set` |
| Question | `context.question` | `context.x-lf.question` |
| Conversational style | `user.preference.conversationalStyle` | `user.x-lf.conversationalStyle` |
| Task progress | `user.taskProgress` | `user.taskProgress` (unchanged, core field) |
| Chat-function parameters | top level of the request | `configuration` |

## `/chat` response

| Field | Today | With `x-lf` |
|---|---|---|
| Updated summary | `metadata.summary` | `metadata.x-lf.summary` |
| Conversational style | `metadata.conversationalStyle` | `metadata.x-lf.conversationalStyle` |
| Processing time | `metadata.processingTimeMs` | `metadata.x-lf.processingTimeMs` |

## Reading both shapes

Until every component has moved, readers should check the `x-lf`
location first and fall back to today's location.
