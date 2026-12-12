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
  force: Boolean!
  replaceExisting: Boolean!
}
```

### Fields

#### `softwareProjectId` · [`ID!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/id.md) non-null scalar

The unique identifier of the software project.

#### `evalKitId` · [`ID!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/id.md) non-null scalar

The unique identifier of the evaluation kit.

#### `projectSources` · [`[SupEvalKitUpsertCompatibleEvalKitProjectSourceInput!]!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-upsert-compatible-eval-kit-project-source-input.md) non-null input

The project source to insert or update. Exactly one project source is required.

#### `force` · [`Boolean!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/boolean.md) non-null scalar

When false (default) and an artifact generation task is already pending or running for a project source, no new task is created for it and that task is returned with deduplicated=true. When true, a new task is created for every project source and runs alongside the existing one.

#### `replaceExisting` · [`Boolean!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/boolean.md) non-null scalar

Replace the existing project sources if enabled, default to false. When true, the uploaded project source is always added as a new project source, whatever its type, device family or toolchain, and a new artifact generation task is created. Every current project source of the software project and evaluation kit is removed once that task finishes. Force has no effect when this is true.
