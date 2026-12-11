# SaveTurnResponsesRequest

Checkpoint or finalize the response rows owned by a turn.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**turn_id** | **UUID** |  | 
**responses** | [**List[AssistantResponseItem]**](AssistantResponseItem.md) |  | 
**mode** | **str** |  | [optional] [default to 'final']
**write** | [**TurnResponseWrite**](TurnResponseWrite.md) |  | [optional] 
**discarded_message_ids** | **List[UUID]** | Response IDs discarded by reset, or proposed by an unacknowledged reset when settling a stopped or failed turn. | [optional] 
**notice** | [**ThreadMessageContent**](ThreadMessageContent.md) | System notice for a failed or stopped turn | [optional] 

## Example

```python
from ksapi.models.save_turn_responses_request import SaveTurnResponsesRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SaveTurnResponsesRequest from a JSON string
save_turn_responses_request_instance = SaveTurnResponsesRequest.from_json(json)
# print the JSON string representation of the object
print(SaveTurnResponsesRequest.to_json())

# convert the object into a dict
save_turn_responses_request_dict = save_turn_responses_request_instance.to_dict()
# create an instance of SaveTurnResponsesRequest from a dict
save_turn_responses_request_from_dict = SaveTurnResponsesRequest.from_dict(save_turn_responses_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


