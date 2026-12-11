# TurnResponseWrite


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_message_id** | **UUID** |  | 
**execution_id** | **UUID** |  | 
**attempt** | **int** |  | 
**position** | **int** |  | 

## Example

```python
from ksapi.models.turn_response_write import TurnResponseWrite

# TODO update the JSON string below
json = "{}"
# create an instance of TurnResponseWrite from a JSON string
turn_response_write_instance = TurnResponseWrite.from_json(json)
# print the JSON string representation of the object
print(TurnResponseWrite.to_json())

# convert the object into a dict
turn_response_write_dict = turn_response_write_instance.to_dict()
# create an instance of TurnResponseWrite from a dict
turn_response_write_from_dict = TurnResponseWrite.from_dict(turn_response_write_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


