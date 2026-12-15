
# DashboardPlaceTiles

Put tiles in section ``section`` (the next index creates it).  A tile placed here leaves wherever it was. ``heading`` and ``text``, when given, replace the section\'s own.

## Properties

Name | Type
------------ | -------------
`op` | string
`section` | number
`heading` | string
`text` | string
`items` | [Array&lt;DashboardPlacement&gt;](DashboardPlacement.md)

## Example

```typescript
import type { DashboardPlaceTiles } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "op": null,
  "section": null,
  "heading": null,
  "text": null,
  "items": null,
} satisfies DashboardPlaceTiles

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardPlaceTiles
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


