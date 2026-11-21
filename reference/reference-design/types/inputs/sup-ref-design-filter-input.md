---
title: "SupRefDesignFilterInput"
url: "https://altiumdeveloper.github.io/octopart-api-docs/reference/reference-design/types/inputs/sup-ref-design-filter-input"
bounded_context: "Reference Design"
kind: "inputs"
experimental: false
deprecated: false
---

# SupRefDesignFilterInput

Input for filtering reference designs by additional conditions.

### Member Of

[`supRefDesigns`](https://altiumdeveloper.github.io/octopart-api-docs/reference/reference-design/operations/queries/sup-ref-designs.md) query

```graphql
input SupRefDesignFilterInput {
  isVerified: Boolean
  hasEvalBoard: Boolean
  applicationIds: [String!]
  categoryIds: [String!]
  publisherIds: [String!]
  tags: [String!]
  types: [SupRefDesignType!]
  statuses: [SupRefDesignStatus!]
  partIds: [String!]
}
```

### Fields

#### `isVerified` · [`Boolean`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/boolean.md) scalar

Filter by verification status if specified.

#### `hasEvalBoard` · [`Boolean`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/boolean.md) scalar

Filter to only include designs that have evaluation boards.

#### `applicationIds` · [`[String!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) list scalar

Filter by a list of application identifiers if specified.

#### `categoryIds` · [`[String!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) list scalar

Filter by a list of category identifiers if specified.

#### `publisherIds` · [`[String!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) list scalar

Filter by a list of publisher (company) identifiers if specified.

#### `tags` · [`[String!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) list scalar

Filter by a list of tags if specified.

#### `types` · [`[SupRefDesignType!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/reference-design/types/enums/sup-ref-design-type.md) list enum

Filter by a list of reference design types if specified.

#### `statuses` · [`[SupRefDesignStatus!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/reference-design/types/enums/sup-ref-design-status.md) list enum

Filter by a list of reference design statuses if specified.

#### `partIds` · [`[String!]`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) list scalar

Filter by primary part IDs, key part IDs or evaluation kit part IDs if specified. At equal relevance, designs using them as a primary part rank first, then as a key part, then as an evaluation kit.
