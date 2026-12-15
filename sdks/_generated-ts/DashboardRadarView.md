
# DashboardRadarView

A spoke per row, named by ``axis``; a shape per measure or per series value.

## Properties

Name | Type
------------ | -------------
`type` | string
`axis` | string
`y` | Array&lt;string&gt;
`series` | string
`format` | [DashboardValueFormat](DashboardValueFormat.md)

## Example

```typescript
import type { DashboardRadarView } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "axis": null,
  "y": null,
  "series": null,
  "format": null,
} satisfies DashboardRadarView

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardRadarView
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


