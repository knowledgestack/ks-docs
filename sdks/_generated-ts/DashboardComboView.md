
# DashboardComboView

Bars on the left axis, lines on a second axis.

## Properties

Name | Type
------------ | -------------
`type` | string
`x` | string
`bars` | Array&lt;string&gt;
`lines` | Array&lt;string&gt;
`format` | [DashboardValueFormat](DashboardValueFormat.md)
`lineFormat` | [DashboardValueFormat](DashboardValueFormat.md)

## Example

```typescript
import type { DashboardComboView } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "x": null,
  "bars": null,
  "lines": null,
  "format": null,
  "lineFormat": null,
} satisfies DashboardComboView

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardComboView
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


