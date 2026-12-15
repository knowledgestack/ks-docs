# MarkAllNotificationsReadResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**updated** | **int** | Notifications newly marked read | 

## Example

```python
from ksapi.models.mark_all_notifications_read_response import MarkAllNotificationsReadResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MarkAllNotificationsReadResponse from a JSON string
mark_all_notifications_read_response_instance = MarkAllNotificationsReadResponse.from_json(json)
# print the JSON string representation of the object
print(MarkAllNotificationsReadResponse.to_json())

# convert the object into a dict
mark_all_notifications_read_response_dict = mark_all_notifications_read_response_instance.to_dict()
# create an instance of MarkAllNotificationsReadResponse from a dict
mark_all_notifications_read_response_from_dict = MarkAllNotificationsReadResponse.from_dict(mark_all_notifications_read_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


