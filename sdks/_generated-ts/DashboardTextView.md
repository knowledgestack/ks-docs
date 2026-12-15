
# DashboardTextView

Markdown with ``{{dataset.column}}`` bindings read from row ``row``.

## Properties

Name | Type
------------ | -------------
`type` | string
`markdown` | string
`row` | number

## Example

```typescript
import type { DashboardTextView } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "markdown": null,
  "row": null,
} satisfies DashboardTextView

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardTextView
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


