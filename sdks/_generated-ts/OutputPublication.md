
# OutputPublication

Where a run output was published, or why its automatic publish failed.  ``published_document_id`` and ``published_path_part_id`` are null when no live copy exists, or the caller cannot read it; ``failure_code`` is set after the plan refused a publish or an automatic publish failed, and is cleared by the next successful one. A refusal is only returned to the caller, not stored, once the output was published (its copy live, or taken down, moved to the trash or purged since) or while this publication holds a failure other than a plan refusal.

## Properties

Name | Type
------------ | -------------
`sourceDocumentId` | string
`publishedDocumentId` | string
`publishedPathPartId` | string
`publishedMaterializedPath` | string
`failureCode` | [PublishFailureCode](PublishFailureCode.md)

## Example

```typescript
import type { OutputPublication } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "sourceDocumentId": null,
  "publishedDocumentId": null,
  "publishedPathPartId": null,
  "publishedMaterializedPath": null,
  "failureCode": null,
} satisfies OutputPublication

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OutputPublication
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


