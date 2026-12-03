---
title: "SupEvalKitFilterInput"
url: "https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-filter-input"
bounded_context: "Eval Kit"
kind: "inputs"
experimental: false
deprecated: false
---

# SupEvalKitFilterInput

Input for filtering evaluation kits by additional conditions.

### Member Of

[`supEvalKits`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/operations/queries/sup-eval-kits.md) query

```graphql
input SupEvalKitFilterInput {
  statuses: [SupEvalKitStatus!]
  publisherIds: [String!]
}
```

### Fields

#### `statuses` · [`[SupEvalKitStatus!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/enums/sup-eval-kit-status.md) list enum

Filter by evaluation kit statuses. Defaults to \[ACTIVE] when omitted. Provide a list to filter by those statuses, or an empty list or null to include all statuses.

#### `publisherIds` · [`[String!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) list scalar

Filter by a list of publisher (company) identifiers if specified.
