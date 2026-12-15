# NotificationChannelResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | Channel key: in_app or email | 

## Example

```python
from ksapi.models.notification_channel_response import NotificationChannelResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationChannelResponse from a JSON string
notification_channel_response_instance = NotificationChannelResponse.from_json(json)
# print the JSON string representation of the object
print(NotificationChannelResponse.to_json())

# convert the object into a dict
notification_channel_response_dict = notification_channel_response_instance.to_dict()
# create an instance of NotificationChannelResponse from a dict
notification_channel_response_from_dict = NotificationChannelResponse.from_dict(notification_channel_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


