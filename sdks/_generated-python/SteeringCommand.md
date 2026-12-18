# SteeringCommand


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**turn_id** | **UUID** |  | 
**user_message_id** | **UUID** |  | 
**execution_id** | **UUID** |  | 
**action** | **str** |  | 
**message_ids** | **List[UUID]** |  | [optional] 

## Example

```python
from ksapi.models.steering_command import SteeringCommand

# TODO update the JSON string below
json = "{}"
# create an instance of SteeringCommand from a JSON string
steering_command_instance = SteeringCommand.from_json(json)
# print the JSON string representation of the object
print(SteeringCommand.to_json())

# convert the object into a dict
steering_command_dict = steering_command_instance.to_dict()
# create an instance of SteeringCommand from a dict
steering_command_from_dict = SteeringCommand.from_dict(steering_command_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


