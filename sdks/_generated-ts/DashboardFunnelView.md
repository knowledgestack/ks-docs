
# DashboardFunnelView

Stages, first to last in the dataset\'s row order, each sized by its value.

## Properties

Name | Type
------------ | -------------
`type` | string
`stage` | string
`value` | string
`format` | [DashboardValueFormat](DashboardValueFormat.md)

## Example

```typescript
import type { DashboardFunnelView } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "stage": null,
  "value": null,
  "format": null,
} satisfies DashboardFunnelView

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardFunnelView
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


