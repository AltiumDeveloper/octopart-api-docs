---
title: "SupEvalKitSearchFilterInput"
url: "https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-search-filter-input"
bounded_context: "Eval Kit"
kind: "inputs"
experimental: false
deprecated: false
---

# SupEvalKitSearchFilterInput

Represents the filter for searching evaluation kits.

### Member Of

[`supEvalKitSearch`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/operations/queries/sup-eval-kit-search.md) query

```graphql
input SupEvalKitSearchFilterInput {
  statuses: [SupEvalKitStatus!]
  ids: [ID!]
  q: String
  title: String
  description: String
  partIds: [String!]
  refDesignIds: [ID!]
  hasRefDesigns: Boolean
  hasCompatibleSoftwareProjects: Boolean
}
```

### Fields

#### `statuses` · [`[SupEvalKitStatus!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/enums/sup-eval-kit-status.md) list enum

Filter by evaluation kit statuses. Defaults to \[ACTIVE] when omitted. Provide a list to filter by those statuses, or an empty list or null to include all statuses.

#### `ids` · [`[ID!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/id.md) list scalar

Searches by evaluation kit identifiers.

#### `q` · [`String`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) scalar

Searches by important fields (title, description).

#### `title` · [`String`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) scalar

Searches by title.

#### `description` · [`String`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) scalar

Searches by description.

#### `partIds` · [`[String!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) list scalar

Searches by part identifiers.

#### `refDesignIds` · [`[ID!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/id.md) list scalar

Searches by reference design identifiers.

#### `hasRefDesigns` · [`Boolean`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/boolean.md) scalar

Filter for evaluation kit that have any valid reference design associated if specified.

#### `hasCompatibleSoftwareProjects` · [`Boolean`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/boolean.md) scalar

Filter for evaluation kit that have any compatible software project associated if specified.
