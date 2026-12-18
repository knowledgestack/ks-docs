# ActiveTurn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** |  | 
**can_steer** | **bool** |  | [optional] [default to False]

## Example

```python
from ksapi.models.active_turn import ActiveTurn

# TODO update the JSON string below
json = "{}"
# create an instance of ActiveTurn from a JSON string
active_turn_instance = ActiveTurn.from_json(json)
# print the JSON string representation of the object
print(ActiveTurn.to_json())

# convert the object into a dict
active_turn_dict = active_turn_instance.to_dict()
# create an instance of ActiveTurn from a dict
active_turn_from_dict = ActiveTurn.from_dict(active_turn_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


