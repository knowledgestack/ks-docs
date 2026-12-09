# FinalizeChatTurnRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_message_id** | **UUID** |  | 
**outcome** | **str** |  | 
**output_language** | [**SupportedLanguage**](SupportedLanguage.md) |  | [optional] 
**workflow_run_id** | **UUID** |  | [optional] 

## Example

```python
from ksapi.models.finalize_chat_turn_request import FinalizeChatTurnRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FinalizeChatTurnRequest from a JSON string
finalize_chat_turn_request_instance = FinalizeChatTurnRequest.from_json(json)
# print the JSON string representation of the object
print(FinalizeChatTurnRequest.to_json())

# convert the object into a dict
finalize_chat_turn_request_dict = finalize_chat_turn_request_instance.to_dict()
# create an instance of FinalizeChatTurnRequest from a dict
finalize_chat_turn_request_from_dict = FinalizeChatTurnRequest.from_dict(finalize_chat_turn_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


