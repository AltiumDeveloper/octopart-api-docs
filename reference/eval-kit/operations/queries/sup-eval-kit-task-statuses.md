---
title: "supEvalKitTaskStatuses"
url: "https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/operations/queries/sup-eval-kit-task-statuses"
bounded_context: "Eval Kit"
kind: "queries"
experimental: false
deprecated: false
---

# supEvalKitTaskStatuses

Retrieves the status of tasks, for example the artifact generation started by upserting project sources. Returns one entry per task id, in the same order; the entry is null when the task does not exist.

### Type

#### [`SupEvalKitTaskStatusPayload`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/objects/sup-eval-kit-task-status-payload.md) object

The status of a task, for example the artifact generation of a project source.

```graphql
supEvalKitTaskStatuses(
  taskIds: [String!]!
): [SupEvalKitTaskStatusPayload]!
```

### Arguments

#### `taskIds` · [`[String!]!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) non-null scalar
