# MemoryRevision


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** |  | 
**revision** | **int** |  | 
**visibility** | [**MemoryVisibility**](MemoryVisibility.md) |  | 

## Example

```python
from ksapi.models.memory_revision import MemoryRevision

# TODO update the JSON string below
json = "{}"
# create an instance of MemoryRevision from a JSON string
memory_revision_instance = MemoryRevision.from_json(json)
# print the JSON string representation of the object
print(MemoryRevision.to_json())

# convert the object into a dict
memory_revision_dict = memory_revision_instance.to_dict()
# create an instance of MemoryRevision from a dict
memory_revision_from_dict = MemoryRevision.from_dict(memory_revision_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


