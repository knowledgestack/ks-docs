
# DashboardChangedIds

What differs between two specs, for the viewer to refresh.

## Properties

Name | Type
------------ | -------------
`tiles` | Array&lt;string&gt;
`datasets` | Array&lt;string&gt;
`filters` | Array&lt;string&gt;
`layout` | boolean
`meta` | boolean

## Example

```typescript
import type { DashboardChangedIds } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "tiles": null,
  "datasets": null,
  "filters": null,
  "layout": null,
  "meta": null,
} satisfies DashboardChangedIds

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardChangedIds
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


