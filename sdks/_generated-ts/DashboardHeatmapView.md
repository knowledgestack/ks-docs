
# DashboardHeatmapView

A grid of two categories, each cell coloured by its value.

## Properties

Name | Type
------------ | -------------
`type` | string
`x` | string
`y` | string
`value` | string
`format` | [DashboardValueFormat](DashboardValueFormat.md)

## Example

```typescript
import type { DashboardHeatmapView } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "x": null,
  "y": null,
  "value": null,
  "format": null,
} satisfies DashboardHeatmapView

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardHeatmapView
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


