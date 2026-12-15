
# DashboardPieView


## Properties

Name | Type
------------ | -------------
`type` | string
`category` | string
`value` | string
`donut` | boolean
`format` | [DashboardValueFormat](DashboardValueFormat.md)

## Example

```typescript
import type { DashboardPieView } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "category": null,
  "value": null,
  "donut": null,
  "format": null,
} satisfies DashboardPieView

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardPieView
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


