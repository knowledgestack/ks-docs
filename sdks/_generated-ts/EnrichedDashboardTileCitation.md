
# EnrichedDashboardTileCitation

A dashboard-tile citation the reader may see, with the dashboard\'s name.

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
`dashboardName` | string

## Example

```typescript
import type { EnrichedDashboardTileCitation } from '@knowledge-stack/ksapi'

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
  "dashboardName": null,
} satisfies EnrichedDashboardTileCitation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as EnrichedDashboardTileCitation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


