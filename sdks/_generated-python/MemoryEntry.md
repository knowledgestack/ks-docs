# MemoryEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** |  | 
**revision** | **int** |  | 
**visibility** | [**MemoryVisibility**](MemoryVisibility.md) |  | 
**text** | **str** |  | 
**needs_verification** | **bool** |  | 
**sources** | [**List[MemorySource]**](MemorySource.md) |  | 

## Example

```python
from ksapi.models.memory_entry import MemoryEntry

# TODO update the JSON string below
json = "{}"
# create an instance of MemoryEntry from a JSON string
memory_entry_instance = MemoryEntry.from_json(json)
# print the JSON string representation of the object
print(MemoryEntry.to_json())

# convert the object into a dict
memory_entry_dict = memory_entry_instance.to_dict()
# create an instance of MemoryEntry from a dict
memory_entry_from_dict = MemoryEntry.from_dict(memory_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


