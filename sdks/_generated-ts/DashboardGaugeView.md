
# DashboardGaugeView

The first row\'s value on a dial from ``min`` to ``max``.

## Properties

Name | Type
------------ | -------------
`type` | string
`value` | string
`min` | number
`max` | number
`format` | [DashboardValueFormat](DashboardValueFormat.md)

## Example

```typescript
import type { DashboardGaugeView } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "value": null,
  "min": null,
  "max": null,
  "format": null,
} satisfies DashboardGaugeView

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardGaugeView
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


