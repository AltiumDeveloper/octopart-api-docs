---
title: "SupEvalKitStatus"
url: "https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/enums/sup-eval-kit-status"
bounded_context: "Eval Kit"
kind: "enums"
experimental: false
deprecated: false
---

# SupEvalKitStatus

### Member Of

[`SupEvalKit`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/objects/sup-eval-kit.md) object · [`SupEvalKitByRefDesignFilterInput`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-by-ref-design-filter-input.md) input · [`SupEvalKitCreateEvalKitInput`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-create-eval-kit-input.md) input · [`SupEvalKitFilterInput`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-filter-input.md) input · [`SupEvalKitSearchFilterInput`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-search-filter-input.md) input · [`SupEvalKitUpdateEvalKitInput`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-update-eval-kit-input.md) input · [`SupEvalKitUpdateEvalKitStatusInput`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-eval-kit-update-eval-kit-status-input.md) input · [`SupSoftwareProjectCompatibleEvalKitFilterInput`](https://altiumdeveloper.github.io/octopart-api-docs/reference/eval-kit/types/inputs/sup-software-project-compatible-eval-kit-filter-input.md) input

```graphql
enum SupEvalKitStatus {
  DRAFT
  SUBMITTED
  ON_HOLD
  REVIEWING
  REJECTED
  ACTIVE
  INACTIVE
}
```

### Values

#### `DRAFT`

Work in progress, not yet submitted for review.

#### `SUBMITTED`

Evaluation kit data has been submitted and awaits review.

#### `ON_HOLD`

Review or progress is paused pending further action.

#### `REVIEWING`

The evaluation kit is currently under review.

#### `REJECTED`

The evaluation kit was reviewed and rejected.

#### `ACTIVE`

The evaluation kit is approved and published and it has active status.

#### `INACTIVE`

The evaluation kit is not active.
