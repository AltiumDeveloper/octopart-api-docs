---
title: "SupEvalKitTaskStatus"
url: "https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/enums/sup-eval-kit-task-status"
bounded_context: "Eval Kit"
kind: "enums"
experimental: false
deprecated: false
---

# SupEvalKitTaskStatus

The status of a task.

### Member Of

[`SupEvalKitTaskStatusPayload`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/objects/sup-eval-kit-task-status-payload.md) object

```graphql
enum SupEvalKitTaskStatus {
  UNKNOWN
  PENDING
  PROCESSING
  COMPLETED
  WARNING
  ERROR
  ABORTED
  PARTIAL_SUCCESS
}
```

### Values

#### `UNKNOWN`

The status of the task is unknown.

#### `PENDING`

The task is waiting to start.

#### `PROCESSING`

The task is running.

#### `COMPLETED`

The task finished successfully.

#### `WARNING`

The task finished with a warning.

#### `ERROR`

The task failed.

#### `ABORTED`

The task was aborted.

#### `PARTIAL_SUCCESS`

Some parts of the task succeeded and some failed.
