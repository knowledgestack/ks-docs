
# MailIngestionState

What became of a mail body\'s embedding.  A mail row commits before a full pipeline run exists: it has no document version above it and no pipeline stages, so this records only the embedding hand-off rather than the shared pipeline state a document version carries.

## Properties

Name | Type
------------ | -------------
`embedState` | [MailEmbedState](MailEmbedState.md)
`embedError` | string

## Example

```typescript
import type { MailIngestionState } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "embedState": null,
  "embedError": null,
} satisfies MailIngestionState

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as MailIngestionState
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


