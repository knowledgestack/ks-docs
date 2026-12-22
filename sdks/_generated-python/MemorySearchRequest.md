# MemorySearchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**thread_id** | **UUID** |  | 
**message_id** | **UUID** |  | 
**query** | **str** |  | 
**limit** | **int** |  | [optional] [default to 20]
**continuation** | **str** |  | [optional] 

## Example

```python
from ksapi.models.memory_search_request import MemorySearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MemorySearchRequest from a JSON string
memory_search_request_instance = MemorySearchRequest.from_json(json)
# print the JSON string representation of the object
print(MemorySearchRequest.to_json())

# convert the object into a dict
memory_search_request_dict = memory_search_request_instance.to_dict()
# create an instance of MemorySearchRequest from a dict
memory_search_request_from_dict = MemorySearchRequest.from_dict(memory_search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


