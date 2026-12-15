
# DashboardOperation


## Properties

Name | Type
------------ | -------------
`op` | string
`description` | string
`style` | string
`palette` | Array&lt;string&gt;
`filter` | [DashboardFilter](DashboardFilter.md)
`id` | string
`dataset` | [DashboardDataset](DashboardDataset.md)
`tile` | [DashboardTile](DashboardTile.md)
`section` | number
`heading` | string
`text` | string
`items` | [Array&lt;DashboardTileSize&gt;](DashboardTileSize.md)
`sections` | [Array&lt;DashboardSection&gt;](DashboardSection.md)
`to` | number

## Example

```typescript
import type { DashboardOperation } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "op": null,
  "description": null,
  "style": null,
  "palette": null,
  "filter": null,
  "id": null,
  "dataset": null,
  "tile": null,
  "section": null,
  "heading": null,
  "text": null,
  "items": null,
  "sections": null,
  "to": null,
} satisfies DashboardOperation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardOperation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


