# DashboardShareCheckResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recipients** | [**List[DashboardShareRecipient]**](DashboardShareRecipient.md) |  | 
**missing_data_sources** | [**List[DashboardMissingDataSource]**](DashboardMissingDataSource.md) | Datasets whose data source was deleted; nobody can be checked against those, and their tiles fail for every viewer | 
**missing_tables** | [**List[DashboardMissingTable]**](DashboardMissingTable.md) | Tables datasets read that their data source no longer models; nobody can query those, and their tiles fail for every viewer | 

## Example

```python
from ksapi.models.dashboard_share_check_response import DashboardShareCheckResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardShareCheckResponse from a JSON string
dashboard_share_check_response_instance = DashboardShareCheckResponse.from_json(json)
# print the JSON string representation of the object
print(DashboardShareCheckResponse.to_json())

# convert the object into a dict
dashboard_share_check_response_dict = dashboard_share_check_response_instance.to_dict()
# create an instance of DashboardShareCheckResponse from a dict
dashboard_share_check_response_from_dict = DashboardShareCheckResponse.from_dict(dashboard_share_check_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


