# PublishDashboardRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revision** | **int** | The draft revision being published | 
**change_note** | **str** |  | 

## Example

```python
from ksapi.models.publish_dashboard_request import PublishDashboardRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PublishDashboardRequest from a JSON string
publish_dashboard_request_instance = PublishDashboardRequest.from_json(json)
# print the JSON string representation of the object
print(PublishDashboardRequest.to_json())

# convert the object into a dict
publish_dashboard_request_dict = publish_dashboard_request_instance.to_dict()
# create an instance of PublishDashboardRequest from a dict
publish_dashboard_request_from_dict = PublishDashboardRequest.from_dict(publish_dashboard_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


