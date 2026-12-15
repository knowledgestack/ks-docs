
# DashboardMoveSection

Move section ``section``, with its heading, text and tiles, to index ``to``.

## Properties

Name | Type
------------ | -------------
`op` | string
`section` | number
`to` | number

## Example

```typescript
import type { DashboardMoveSection } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "op": null,
  "section": null,
  "to": null,
} satisfies DashboardMoveSection

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardMoveSection
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


