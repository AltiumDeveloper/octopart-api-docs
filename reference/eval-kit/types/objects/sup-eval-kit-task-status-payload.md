---
title: "SupEvalKitTaskStatusPayload"
url: "https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/objects/sup-eval-kit-task-status-payload"
bounded_context: "Eval Kit"
kind: "objects"
experimental: false
deprecated: false
---

# SupEvalKitTaskStatusPayload

The status of a task, for example the artifact generation of a project source.

### Returned By

[`supEvalKitTaskStatuses`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/operations/queries/sup-eval-kit-task-statuses.md) query

```graphql
type SupEvalKitTaskStatusPayload {
  id: String!
  status: SupEvalKitTaskStatus!
  createdAt: DateTime!
  updatedAt: DateTime!
}
```

### Fields

#### `id` · [`String!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/string.md) non-null scalar

The identifier of the task.

#### `status` · [`SupEvalKitTaskStatus!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/enums/sup-eval-kit-task-status.md) non-null enum

The status of the task.

#### `createdAt` · [`DateTime!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/date-time.md) non-null scalar

When the task was created.

#### `updatedAt` · [`DateTime!`](https://altiumdeveloper.github.io/octopart-api-docs/reference/common/types/scalars/date-time.md) non-null scalar

When the task was last updated.
