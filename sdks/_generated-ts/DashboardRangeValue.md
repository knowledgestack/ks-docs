
# DashboardRangeValue

A date or number range; a missing end is open.

## Properties

Name | Type
------------ | -------------
`start` | any
`end` | any

## Example

```typescript
import type { DashboardRangeValue } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "start": null,
  "end": null,
} satisfies DashboardRangeValue

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardRangeValue
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


