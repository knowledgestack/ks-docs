# NotificationResponse

One inbox notification, rendered for its reader.  The title, message and link come from the server in the reader's language, so a new notification type needs no client release.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Notification ID | 
**notification_type** | **str** | Notification type key, e.g. workflow_run.completed | 
**subject** | [**NotificationSubjectResponse**](NotificationSubjectResponse.md) |  | 
**title** | **str** | Headline, in the reader&#39;s language | 
**message** | **str** | One line saying what happened | 
**detail** | **str** | Extra context such as an error, when the type has one | [optional] 
**link** | **str** | Where to open the subject in the app | [optional] 
**is_read** | **bool** | Whether the caller has read it. Read and unread are listed alike, so a client styles each row from this. | 
**read_at** | **datetime** | When it was marked read; null while unread | 
**created_at** | **datetime** | When it was delivered | 

## Example

```python
from ksapi.models.notification_response import NotificationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationResponse from a JSON string
notification_response_instance = NotificationResponse.from_json(json)
# print the JSON string representation of the object
print(NotificationResponse.to_json())

# convert the object into a dict
notification_response_dict = notification_response_instance.to_dict()
# create an instance of NotificationResponse from a dict
notification_response_from_dict = NotificationResponse.from_dict(notification_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


