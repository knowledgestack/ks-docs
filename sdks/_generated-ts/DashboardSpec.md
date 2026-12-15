
# DashboardSpec


## Properties

Name | Type
------------ | -------------
`schemaVersion` | number
`kind` | string
`description` | string
`style` | string
`palette` | Array&lt;string&gt;
`filters` | [Array&lt;DashboardFilter&gt;](DashboardFilter.md)
`datasets` | [Array&lt;DashboardDataset&gt;](DashboardDataset.md)
`tiles` | [{ [key: string]: DashboardTile; }](DashboardTile.md)
`layout` | [DashboardLayout](DashboardLayout.md)

## Example

```typescript
import type { DashboardSpec } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "schemaVersion": null,
  "kind": null,
  "description": null,
  "style": null,
  "palette": null,
  "filters": null,
  "datasets": null,
  "tiles": null,
  "layout": null,
} satisfies DashboardSpec

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardSpec
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


