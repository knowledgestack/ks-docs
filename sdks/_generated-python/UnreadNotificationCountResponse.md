# UnreadNotificationCountResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Unread notifications in the inbox | 

## Example

```python
from ksapi.models.unread_notification_count_response import UnreadNotificationCountResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UnreadNotificationCountResponse from a JSON string
unread_notification_count_response_instance = UnreadNotificationCountResponse.from_json(json)
# print the JSON string representation of the object
print(UnreadNotificationCountResponse.to_json())

# convert the object into a dict
unread_notification_count_response_dict = unread_notification_count_response_instance.to_dict()
# create an instance of UnreadNotificationCountResponse from a dict
unread_notification_count_response_from_dict = UnreadNotificationCountResponse.from_dict(unread_notification_count_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


