# DashboardMissingDataSource

A dataset whose data source no longer exists; its tiles fail for everyone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dataset_id** | **str** |  | 
**data_source_id** | **UUID** |  | 

## Example

```python
from ksapi.models.dashboard_missing_data_source import DashboardMissingDataSource

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardMissingDataSource from a JSON string
dashboard_missing_data_source_instance = DashboardMissingDataSource.from_json(json)
# print the JSON string representation of the object
print(DashboardMissingDataSource.to_json())

# convert the object into a dict
dashboard_missing_data_source_dict = dashboard_missing_data_source_instance.to_dict()
# create an instance of DashboardMissingDataSource from a dict
dashboard_missing_data_source_from_dict = DashboardMissingDataSource.from_dict(dashboard_missing_data_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


