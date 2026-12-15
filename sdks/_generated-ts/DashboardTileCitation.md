
# DashboardTileCitation

What one dashboard tile showed when the agent queried it.  Dashboard data is live, so this records what was true at ``queried_at``, not what the tile shows now. It is a type of its own, listed beside the chunk and Excel ``Citation`` entries rather than among them, so a client that predates it reads those unchanged and never meets an entry it cannot interpret.

## Properties

Name | Type
------------ | -------------
`receiptId` | string
`dashboardId` | string
`versionId` | string
`version` | number
`tileId` | string
`tileTitle` | string
`filterValues` | { [key: string]: any; }
`queriedAt` | Date
`quote` | string

## Example

```typescript
import type { DashboardTileCitation } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "receiptId": null,
  "dashboardId": null,
  "versionId": null,
  "version": null,
  "tileId": null,
  "tileTitle": null,
  "filterValues": null,
  "queriedAt": null,
  "quote": null,
} satisfies DashboardTileCitation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardTileCitation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


