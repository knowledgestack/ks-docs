
# DashboardAreaView


## Properties

Name | Type
------------ | -------------
`type` | string
`x` | string
`y` | Array&lt;string&gt;
`series` | string
`stacked` | boolean
`format` | [DashboardValueFormat](DashboardValueFormat.md)

## Example

```typescript
import type { DashboardAreaView } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "x": null,
  "y": null,
  "series": null,
  "stacked": null,
  "format": null,
} satisfies DashboardAreaView

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardAreaView
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


