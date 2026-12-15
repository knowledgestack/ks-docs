# DashboardShareCheckRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_ids** | **List[UUID]** | Tenant members the dashboard is about to be shared with | 

## Example

```python
from ksapi.models.dashboard_share_check_request import DashboardShareCheckRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardShareCheckRequest from a JSON string
dashboard_share_check_request_instance = DashboardShareCheckRequest.from_json(json)
# print the JSON string representation of the object
print(DashboardShareCheckRequest.to_json())

# convert the object into a dict
dashboard_share_check_request_dict = dashboard_share_check_request_instance.to_dict()
# create an instance of DashboardShareCheckRequest from a dict
dashboard_share_check_request_from_dict = DashboardShareCheckRequest.from_dict(dashboard_share_check_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


