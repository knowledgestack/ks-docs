
# WorkflowRunAsset

One input or output file/reference of a run, actionable in one call.  ``id`` is the PDO id (``path_part.metadata_obj_id``); ``path_part_id`` is the underlying path part (kept for approval-state / path-part lookups). Route on ``part_type`` to pick the API that takes ``id``: ``DOCUMENT`` → download_document / bulk-download (active version), or get_dashboard when its ``document_type`` is ``DASHBOARD``; ``DOCUMENT_VERSION`` → download_document_version (a version-pinned input, e.g. a cloned run\'s inputs); ``FOLDER`` / ``DATA_SOURCE`` / ``API_CONNECTION`` → list/query via that type\'s endpoint. Output assets are always ``DOCUMENT``.  ``origin`` tags an input\'s provenance. A ``DEFINITION_COMMON`` document is surfaced as a ``DOCUMENT`` (resolved from its pinned version to the parent document) so it routes to the doc page like a run-picked reference.

## Properties

Name | Type
------------ | -------------
`id` | string
`pathPartId` | string
`name` | string
`partType` | [PartType](PartType.md)
`documentType` | [DocumentType](DocumentType.md)
`materializedPath` | string
`approvalState` | [PathPartApprovalState](PathPartApprovalState.md)
`activeVersionId` | string
`reviewedVersionId` | string
`origin` | [InputOrigin](InputOrigin.md)
`publication` | [OutputPublication](OutputPublication.md)
`status` | [OutputStatus](OutputStatus.md)
`publishesOnApproval` | boolean

## Example

```typescript
import type { WorkflowRunAsset } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "pathPartId": null,
  "name": null,
  "partType": null,
  "documentType": null,
  "materializedPath": null,
  "approvalState": null,
  "activeVersionId": null,
  "reviewedVersionId": null,
  "origin": null,
  "publication": null,
  "status": null,
  "publishesOnApproval": null,
} satisfies WorkflowRunAsset

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WorkflowRunAsset
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


