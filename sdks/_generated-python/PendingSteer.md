# PendingSteer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** |  | 
**text** | **str** |  | 
**references** | [**List[ResolvedReferenceOutput]**](ResolvedReferenceOutput.md) |  | [optional] 

## Example

```python
from ksapi.models.pending_steer import PendingSteer

# TODO update the JSON string below
json = "{}"
# create an instance of PendingSteer from a JSON string
pending_steer_instance = PendingSteer.from_json(json)
# print the JSON string representation of the object
print(PendingSteer.to_json())

# convert the object into a dict
pending_steer_dict = pending_steer_instance.to_dict()
# create an instance of PendingSteer from a dict
pending_steer_from_dict = PendingSteer.from_dict(pending_steer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


