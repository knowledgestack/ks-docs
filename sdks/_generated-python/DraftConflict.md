# DraftConflict

What a dashboard draft refused, so a client can recover without parsing text.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | [**DraftConflictReason**](DraftConflictReason.md) |  | 
**expected_revision** | **int** | The revision the request named: set on &#39;revision_mismatch&#39;. | [optional] 
**actual_revision** | **int** | The draft&#39;s revision now, 0 when there is no draft: set on &#39;revision_mismatch&#39;. | [optional] 

## Example

```python
from ksapi.models.draft_conflict import DraftConflict

# TODO update the JSON string below
json = "{}"
# create an instance of DraftConflict from a JSON string
draft_conflict_instance = DraftConflict.from_json(json)
# print the JSON string representation of the object
print(DraftConflict.to_json())

# convert the object into a dict
draft_conflict_dict = draft_conflict_instance.to_dict()
# create an instance of DraftConflict from a dict
draft_conflict_from_dict = DraftConflict.from_dict(draft_conflict_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


