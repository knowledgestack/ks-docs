# NotificationPreferenceUpdate

One explicit choice. Unknown scopes or channels are rejected here (422).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **str** | &#39;*&#39; for every notification, a category key or a type key | 
**channel** | **str** | Channel key: in_app or email | 
**enabled** | **bool** |  | 

## Example

```python
from ksapi.models.notification_preference_update import NotificationPreferenceUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationPreferenceUpdate from a JSON string
notification_preference_update_instance = NotificationPreferenceUpdate.from_json(json)
# print the JSON string representation of the object
print(NotificationPreferenceUpdate.to_json())

# convert the object into a dict
notification_preference_update_dict = notification_preference_update_instance.to_dict()
# create an instance of NotificationPreferenceUpdate from a dict
notification_preference_update_from_dict = NotificationPreferenceUpdate.from_dict(notification_preference_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


