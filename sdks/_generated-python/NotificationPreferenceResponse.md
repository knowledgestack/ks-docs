# NotificationPreferenceResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **str** | &#39;*&#39; for every notification, a category key or a type key | 
**channel** | **str** | Channel key: in_app or email | 
**enabled** | **bool** | Whether the channel is on at this scope | 

## Example

```python
from ksapi.models.notification_preference_response import NotificationPreferenceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationPreferenceResponse from a JSON string
notification_preference_response_instance = NotificationPreferenceResponse.from_json(json)
# print the JSON string representation of the object
print(NotificationPreferenceResponse.to_json())

# convert the object into a dict
notification_preference_response_dict = notification_preference_response_instance.to_dict()
# create an instance of NotificationPreferenceResponse from a dict
notification_preference_response_from_dict = NotificationPreferenceResponse.from_dict(notification_preference_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


