
# DashboardSection

A heading and narrative text, then tiles on a 12-column grid.

## Properties

Name | Type
------------ | -------------
`heading` | string
`text` | string
`items` | [Array&lt;DashboardPlacement&gt;](DashboardPlacement.md)

## Example

```typescript
import type { DashboardSection } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "heading": null,
  "text": null,
  "items": null,
} satisfies DashboardSection

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardSection
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


