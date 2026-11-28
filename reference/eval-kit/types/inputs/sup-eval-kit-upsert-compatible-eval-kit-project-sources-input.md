---
title: "SupEvalKitUpsertCompatibleEvalKitProjectSourcesInput"
url: "https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-upsert-compatible-eval-kit-project-sources-input"
bounded_context: "Eval Kit"
kind: "inputs"
experimental: false
deprecated: false
---

# SupEvalKitUpsertCompatibleEvalKitProjectSourcesInput

Input for inserting or updating project sources of a software project compatible evaluation kit.

### Member Of

[`supEvalKitUpsertCompatibleEvalKitProjectSources`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/operations/mutations/sup-eval-kit-upsert-compatible-eval-kit-project-sources.md) mutation

```graphql
input SupEvalKitUpsertCompatibleEvalKitProjectSourcesInput {
  softwareProjectId: ID!
  evalKitId: ID!
  projectSources: [SupEvalKitUpsertCompatibleEvalKitProjectSourceInput!]!
}
```

### Fields

#### `softwareProjectId` · [`ID!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/id.md) non-null scalar

The unique identifier of the software project.

#### `evalKitId` · [`ID!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/id.md) non-null scalar

The unique identifier of the evaluation kit.

#### `projectSources` · [`[SupEvalKitUpsertCompatibleEvalKitProjectSourceInput!]!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-upsert-compatible-eval-kit-project-source-input.md) non-null input

The project sources to insert or update. Results are returned in the same order.
