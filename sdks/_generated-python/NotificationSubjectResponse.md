# NotificationSubjectResponse

What a notification is about, in one shape for every kind of subject.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**PartType**](PartType.md) |  | 
**id** | **UUID** | The subject&#39;s own ID (document, folder, run…), as used in app routes | 
**name** | **str** | Current subject name | 
**is_trashed** | **bool** | Whether the subject is in the trash (e.g. a deleted document) | 

## Example

```python
from ksapi.models.notification_subject_response import NotificationSubjectResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationSubjectResponse from a JSON string
notification_subject_response_instance = NotificationSubjectResponse.from_json(json)
# print the JSON string representation of the object
print(NotificationSubjectResponse.to_json())

# convert the object into a dict
notification_subject_response_dict = notification_subject_response_instance.to_dict()
# create an instance of NotificationSubjectResponse from a dict
notification_subject_response_from_dict = NotificationSubjectResponse.from_dict(notification_subject_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


