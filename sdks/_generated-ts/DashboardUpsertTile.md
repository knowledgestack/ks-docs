
# DashboardUpsertTile


## Properties

Name | Type
------------ | -------------
`op` | string
`id` | string
`tile` | [DashboardTile](DashboardTile.md)

## Example

```typescript
import type { DashboardUpsertTile } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "op": null,
  "id": null,
  "tile": null,
} satisfies DashboardUpsertTile

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardUpsertTile
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


