
# DashboardArrangeTiles

Lay out section ``section`` from tile ids in reading order.  The tiles named come first, in the order given, then the section\'s other tiles in their present order. Each tile takes the next place in its row and starts a new row, below the tallest tile of the last one, when it does not fit the 12 columns. A tile keeps its size unless ``w`` or ``h`` is given; one never placed takes its view\'s usual size. A tile named from another section moves here. The next index creates a section, and ``heading`` and ``text``, when given, replace the section\'s own. With no items the section is packed again as it is, which closes the gaps a removed tile left.

## Properties

Name | Type
------------ | -------------
`op` | string
`section` | number
`heading` | string
`text` | string
`items` | [Array&lt;DashboardTileSize&gt;](DashboardTileSize.md)

## Example

```typescript
import type { DashboardArrangeTiles } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "op": null,
  "section": null,
  "heading": null,
  "text": null,
  "items": null,
} satisfies DashboardArrangeTiles

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardArrangeTiles
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


