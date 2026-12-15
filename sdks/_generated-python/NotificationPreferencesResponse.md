# NotificationPreferencesResponse

The settings catalog and the caller's effective choices.  A channel delivers a notification only when it is on at ``'*'``, at the type's category and at the type. ``channels`` lists only channels this deployment can deliver. Labels come in every supported language, so a new type or category needs no client change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channels** | [**List[NotificationChannelResponse]**](NotificationChannelResponse.md) |  | 
**categories** | [**List[NotificationCategoryResponse]**](NotificationCategoryResponse.md) |  | 
**preferences** | [**List[NotificationPreferenceResponse]**](NotificationPreferenceResponse.md) | One entry per scope and channel, defaults filled in | 

## Example

```python
from ksapi.models.notification_preferences_response import NotificationPreferencesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationPreferencesResponse from a JSON string
notification_preferences_response_instance = NotificationPreferencesResponse.from_json(json)
# print the JSON string representation of the object
print(NotificationPreferencesResponse.to_json())

# convert the object into a dict
notification_preferences_response_dict = notification_preferences_response_instance.to_dict()
# create an instance of NotificationPreferencesResponse from a dict
notification_preferences_response_from_dict = NotificationPreferencesResponse.from_dict(notification_preferences_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


