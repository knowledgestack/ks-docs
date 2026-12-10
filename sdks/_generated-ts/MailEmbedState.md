
# MailEmbedState

Where a mail\'s body stands with respect to being findable.  The rows commit before the embedding is even started, so a mail can be stored, read correctly and be invisible to search. Written by whoever hands the embedding off and settled by the workflow that does it.  ``HANDED_OFF`` is deliberately **not** a problem: the embedding is in flight, and treating it as one would have the sync diff offer the mail back while its workflow was still running. Only ``FAILED`` says the point will not appear — the hand-off itself was refused, or the workflow ran and gave up. A hand-off that is accepted and then never run by anybody stays ``HANDED_OFF``: nothing fires when something does not happen, so that one belongs to queue monitoring rather than to this column.  Null means no embedding was ever handed off for this mail — a row stored with no body.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { MailEmbedState } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
} satisfies MailEmbedState

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as MailEmbedState
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


