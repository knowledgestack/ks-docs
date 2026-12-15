
# DashboardTableColumn


## Properties

Name | Type
------------ | -------------
`column` | string
`label` | string
`format` | [DashboardValueFormat](DashboardValueFormat.md)
`align` | string

## Example

```typescript
import type { DashboardTableColumn } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "column": null,
  "label": null,
  "format": null,
  "align": null,
} satisfies DashboardTableColumn

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardTableColumn
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


