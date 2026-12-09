# AssistantResponseItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_id** | **UUID** |  | 
**content** | [**ThreadMessageContent**](ThreadMessageContent.md) |  | 
**details** | [**ThreadMessageDetails**](ThreadMessageDetails.md) |  | 

## Example

```python
from ksapi.models.assistant_response_item import AssistantResponseItem

# TODO update the JSON string below
json = "{}"
# create an instance of AssistantResponseItem from a JSON string
assistant_response_item_instance = AssistantResponseItem.from_json(json)
# print the JSON string representation of the object
print(AssistantResponseItem.to_json())

# convert the object into a dict
assistant_response_item_dict = assistant_response_item_instance.to_dict()
# create an instance of AssistantResponseItem from a dict
assistant_response_item_from_dict = AssistantResponseItem.from_dict(assistant_response_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


