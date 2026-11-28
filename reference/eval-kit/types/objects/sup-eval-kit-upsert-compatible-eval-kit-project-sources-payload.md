---
title: "SupEvalKitUpsertCompatibleEvalKitProjectSourcesPayload"
url: "https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/objects/sup-eval-kit-upsert-compatible-eval-kit-project-sources-payload"
bounded_context: "Eval Kit"
kind: "objects"
experimental: false
deprecated: false
---

# SupEvalKitUpsertCompatibleEvalKitProjectSourcesPayload

Payload returned after inserting or updating project sources.

### Returned By

[`supEvalKitUpsertCompatibleEvalKitProjectSources`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/operations/mutations/sup-eval-kit-upsert-compatible-eval-kit-project-sources.md) mutation

```graphql
type SupEvalKitUpsertCompatibleEvalKitProjectSourcesPayload {
  projectSources: [SupEvalKitUpsertedCompatibleEvalKitProjectSource!]
  success: Boolean
  errors: [SupEvalKitUpsertCompatibleEvalKitProjectSourcesError!]
}
```

### Fields

#### `projectSources` · [`[SupEvalKitUpsertedCompatibleEvalKitProjectSource!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/objects/sup-eval-kit-upserted-compatible-eval-kit-project-source.md) list object

One result per project source of the request, in request order.

#### `success` · [`Boolean`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/boolean.md) scalar

Return true if operation succeeded.

#### `errors` · [`[SupEvalKitUpsertCompatibleEvalKitProjectSourcesError!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/unions/sup-eval-kit-upsert-compatible-eval-kit-project-sources-error.md) list union
