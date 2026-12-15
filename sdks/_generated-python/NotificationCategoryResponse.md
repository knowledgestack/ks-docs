# NotificationCategoryResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | Category key and preference scope | 
**label** | [**LocalizedTextResponse**](LocalizedTextResponse.md) |  | 
**types** | [**List[NotificationTypeResponse]**](NotificationTypeResponse.md) |  | 

## Example

```python
from ksapi.models.notification_category_response import NotificationCategoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationCategoryResponse from a JSON string
notification_category_response_instance = NotificationCategoryResponse.from_json(json)
# print the JSON string representation of the object
print(NotificationCategoryResponse.to_json())

# convert the object into a dict
notification_category_response_dict = notification_category_response_instance.to_dict()
# create an instance of NotificationCategoryResponse from a dict
notification_category_response_from_dict = NotificationCategoryResponse.from_dict(notification_category_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


