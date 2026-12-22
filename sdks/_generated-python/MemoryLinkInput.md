# MemoryLinkInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**path_part_id** | **UUID** |  | 
**version_id** | **UUID** |  | [optional] 

## Example

```python
from ksapi.models.memory_link_input import MemoryLinkInput

# TODO update the JSON string below
json = "{}"
# create an instance of MemoryLinkInput from a JSON string
memory_link_input_instance = MemoryLinkInput.from_json(json)
# print the JSON string representation of the object
print(MemoryLinkInput.to_json())

# convert the object into a dict
memory_link_input_dict = memory_link_input_instance.to_dict()
# create an instance of MemoryLinkInput from a dict
memory_link_input_from_dict = MemoryLinkInput.from_dict(memory_link_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


