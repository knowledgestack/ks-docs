# MemorySource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**path_part_id** | **UUID** |  | 
**object_id** | **UUID** |  | 
**document_id** | **UUID** |  | [optional] 
**version_id** | **UUID** |  | [optional] 
**verified_version_id** | **UUID** | The version that last supported the memory, when it still exists and the caller can read it. | [optional] 
**needs_verification** | **bool** |  | [optional] [default to False]

## Example

```python
from ksapi.models.memory_source import MemorySource

# TODO update the JSON string below
json = "{}"
# create an instance of MemorySource from a JSON string
memory_source_instance = MemorySource.from_json(json)
# print the JSON string representation of the object
print(MemorySource.to_json())

# convert the object into a dict
memory_source_dict = memory_source_instance.to_dict()
# create an instance of MemorySource from a dict
memory_source_from_dict = MemorySource.from_dict(memory_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


