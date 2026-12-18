# SteerThreadRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expected_turn_id** | **UUID** |  | 
**client_request_id** | **UUID** |  | 
**input_text** | **str** |  | 

## Example

```python
from ksapi.models.steer_thread_request import SteerThreadRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SteerThreadRequest from a JSON string
steer_thread_request_instance = SteerThreadRequest.from_json(json)
# print the JSON string representation of the object
print(SteerThreadRequest.to_json())

# convert the object into a dict
steer_thread_request_dict = steer_thread_request_instance.to_dict()
# create an instance of SteerThreadRequest from a dict
steer_thread_request_from_dict = SteerThreadRequest.from_dict(steer_thread_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


