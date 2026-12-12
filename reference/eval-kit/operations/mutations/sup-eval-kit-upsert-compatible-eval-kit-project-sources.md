---
title: "supEvalKitUpsertCompatibleEvalKitProjectSources"
url: "https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/operations/mutations/sup-eval-kit-upsert-compatible-eval-kit-project-sources"
bounded_context: "Eval Kit"
kind: "mutations"
experimental: false
deprecated: false
---

# supEvalKitUpsertCompatibleEvalKitProjectSources

Insert or update project sources of a software project compatible evaluation kit. A project source is identified by type, device family, toolchain, toolchain version and framework (CMAKE and RASCCMAKE count as the same type); a match is updated, otherwise a new project source is added. SDM generation is started for every project source. With replace existing, the upload is always added as a new project source, and every current project source is removed once its SDM generation finishes.

### Type

#### [`SupEvalKitUpsertCompatibleEvalKitProjectSourcesPayload`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/objects/sup-eval-kit-upsert-compatible-eval-kit-project-sources-payload.md) object

Payload returned after inserting or updating project sources.

```graphql
supEvalKitUpsertCompatibleEvalKitProjectSources(
  input: SupEvalKitUpsertCompatibleEvalKitProjectSourcesInput!
): SupEvalKitUpsertCompatibleEvalKitProjectSourcesPayload!
```

### Arguments

#### `input` · [`SupEvalKitUpsertCompatibleEvalKitProjectSourcesInput!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-upsert-compatible-eval-kit-project-sources-input.md) non-null input
