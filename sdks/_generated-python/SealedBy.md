# SealedBy

The approved item (folder, document or workflow run) sealing the request.  Or the run output whose live published copy seals it; unpublishing that output lifts the seal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Its name; unapproving it (unpublishing an output) lifts the seal. | 
**path_part_id** | **UUID** | Its path part, to open and unapprove it. | 

## Example

```python
from ksapi.models.sealed_by import SealedBy

# TODO update the JSON string below
json = "{}"
# create an instance of SealedBy from a JSON string
sealed_by_instance = SealedBy.from_json(json)
# print the JSON string representation of the object
print(SealedBy.to_json())

# convert the object into a dict
sealed_by_dict = sealed_by_instance.to_dict()
# create an instance of SealedBy from a dict
sealed_by_from_dict = SealedBy.from_dict(sealed_by_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


