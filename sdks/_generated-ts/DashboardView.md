
# DashboardView


## Properties

Name | Type
------------ | -------------
`type` | string
`value` | string
`comparison` | string
`format` | [DashboardValueFormat](DashboardValueFormat.md)
`x` | string
`y` | Array&lt;string&gt;
`series` | string
`stacked` | boolean
`horizontal` | boolean
`bars` | Array&lt;string&gt;
`lines` | Array&lt;string&gt;
`lineFormat` | [DashboardValueFormat](DashboardValueFormat.md)
`category` | string
`donut` | boolean
`size` | string
`stage` | string
`min` | number
`max` | number
`axis` | string
`columns` | [Array&lt;DashboardTableColumn&gt;](DashboardTableColumn.md)
`sort` | [DashboardTableSort](DashboardTableSort.md)
`markdown` | string
`row` | number
`mermaid` | string

## Example

```typescript
import type { DashboardView } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "value": null,
  "comparison": null,
  "format": null,
  "x": null,
  "y": null,
  "series": null,
  "stacked": null,
  "horizontal": null,
  "bars": null,
  "lines": null,
  "lineFormat": null,
  "category": null,
  "donut": null,
  "size": null,
  "stage": null,
  "min": null,
  "max": null,
  "axis": null,
  "columns": null,
  "sort": null,
  "markdown": null,
  "row": null,
  "mermaid": null,
} satisfies DashboardView

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardView
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


