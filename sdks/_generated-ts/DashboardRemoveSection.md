
# DashboardRemoveSection

Remove an empty section; arrange its tiles elsewhere or remove them first.

## Properties

Name | Type
------------ | -------------
`op` | string
`section` | number

## Example

```typescript
import type { DashboardRemoveSection } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "op": null,
  "section": null,
} satisfies DashboardRemoveSection

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardRemoveSection
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


