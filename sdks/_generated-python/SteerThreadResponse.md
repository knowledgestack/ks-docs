# SteerThreadResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**turn_id** | **UUID** |  | 
**user_message_id** | **UUID** |  | 

## Example

```python
from ksapi.models.steer_thread_response import SteerThreadResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SteerThreadResponse from a JSON string
steer_thread_response_instance = SteerThreadResponse.from_json(json)
# print the JSON string representation of the object
print(SteerThreadResponse.to_json())

# convert the object into a dict
steer_thread_response_dict = steer_thread_response_instance.to_dict()
# create an instance of SteerThreadResponse from a dict
steer_thread_response_from_dict = SteerThreadResponse.from_dict(steer_thread_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


