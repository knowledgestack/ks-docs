
# DashboardFilter


## Properties

Name | Type
------------ | -------------
`id` | string
`label` | string
`kind` | [DashboardFilterKind](DashboardFilterKind.md)
`_default` | any
`options` | Array&lt;string&gt;
`optionsFrom` | [DashboardOptionsSource](DashboardOptionsSource.md)

## Example

```typescript
import type { DashboardFilter } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "label": null,
  "kind": null,
  "_default": null,
  "options": null,
  "optionsFrom": null,
} satisfies DashboardFilter

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardFilter
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


