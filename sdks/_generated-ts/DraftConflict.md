
# DraftConflict

What a dashboard draft refused, so a client can recover without parsing text.

## Properties

Name | Type
------------ | -------------
`reason` | [DraftConflictReason](DraftConflictReason.md)
`expectedRevision` | number
`actualRevision` | number

## Example

```typescript
import type { DraftConflict } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "reason": null,
  "expectedRevision": null,
  "actualRevision": null,
} satisfies DraftConflict

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DraftConflict
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


