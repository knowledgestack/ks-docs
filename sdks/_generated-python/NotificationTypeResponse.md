# NotificationTypeResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | Type key and preference scope | 
**label** | [**LocalizedTextResponse**](LocalizedTextResponse.md) |  | 

## Example

```python
from ksapi.models.notification_type_response import NotificationTypeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationTypeResponse from a JSON string
notification_type_response_instance = NotificationTypeResponse.from_json(json)
# print the JSON string representation of the object
print(NotificationTypeResponse.to_json())

# convert the object into a dict
notification_type_response_dict = notification_type_response_instance.to_dict()
# create an instance of NotificationTypeResponse from a dict
notification_type_response_from_dict = NotificationTypeResponse.from_dict(notification_type_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


