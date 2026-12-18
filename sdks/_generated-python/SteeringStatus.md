# SteeringStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**turn_id** | **UUID** |  | 
**status** | **str** |  | 
**reason** | [**SteeringFailureReason**](SteeringFailureReason.md) |  | [optional] 

## Example

```python
from ksapi.models.steering_status import SteeringStatus

# TODO update the JSON string below
json = "{}"
# create an instance of SteeringStatus from a JSON string
steering_status_instance = SteeringStatus.from_json(json)
# print the JSON string representation of the object
print(SteeringStatus.to_json())

# convert the object into a dict
steering_status_dict = steering_status_instance.to_dict()
# create an instance of SteeringStatus from a dict
steering_status_from_dict = SteeringStatus.from_dict(steering_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


