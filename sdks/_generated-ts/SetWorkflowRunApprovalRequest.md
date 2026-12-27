
# SetWorkflowRunApprovalRequest

Body for ``POST /v1/workflow-runs/{run_id}/approval``.  ``approved`` approves a completed run in one call: its outputs under ``outputs/`` (see ``outputs_digest``), then the run folder. ``pending`` takes an approved run\'s approval back, with its approved outputs\', and moves each live published copy to the trash and unlinks it. ``reason`` is an optional reviewer note persisted on each approval audit row or unapproval event.

## Properties

Name | Type
------------ | -------------
`state` | string
`reason` | string
`outputsDigest` | string

## Example

```typescript
import type { SetWorkflowRunApprovalRequest } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "state": null,
  "reason": null,
  "outputsDigest": null,
} satisfies SetWorkflowRunApprovalRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SetWorkflowRunApprovalRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


