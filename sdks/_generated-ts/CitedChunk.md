
# CitedChunk

One cited chunk with the source document context for FE rendering.  ``chunk_id`` is the load-bearing field — every reader can use it via ``/v1/chunks/bulk``. When citations are written, the API sets the document fields from the chunk\'s own document and version, whatever the writer sent; they stay ``None`` for a chunk outside any document, such as a mail body. A chunk that no longer exists is dropped at save time rather than persisted with a bare id, so a dead citation never reaches the FE. The doc-info snapshot is captured at save time; later renames or replacements of the source document do not update it.

## Properties

Name | Type
------------ | -------------
`chunkId` | string
`documentId` | string
`documentName` | string
`documentType` | [DocumentType](DocumentType.md)
`documentVersionId` | string
`versionNumber` | number
`sourceState` | [CitationSourceState](CitationSourceState.md)

## Example

```typescript
import type { CitedChunk } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "chunkId": null,
  "documentId": null,
  "documentName": null,
  "documentType": null,
  "documentVersionId": null,
  "versionNumber": null,
  "sourceState": null,
} satisfies CitedChunk

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CitedChunk
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


