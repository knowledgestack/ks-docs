
# DashboardSetSections

Replace the whole layout.

## Properties

Name | Type
------------ | -------------
`op` | string
`sections` | [Array&lt;DashboardSection&gt;](DashboardSection.md)

## Example

```typescript
import type { DashboardSetSections } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "op": null,
  "sections": null,
} satisfies DashboardSetSections

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardSetSections
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


