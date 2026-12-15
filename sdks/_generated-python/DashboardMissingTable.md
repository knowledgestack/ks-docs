# DashboardMissingTable

A table its data source no longer models; its tiles fail for everyone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dataset_id** | **str** |  | 
**data_source_id** | **UUID** |  | 
**table** | **str** |  | 

## Example

```python
from ksapi.models.dashboard_missing_table import DashboardMissingTable

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardMissingTable from a JSON string
dashboard_missing_table_instance = DashboardMissingTable.from_json(json)
# print the JSON string representation of the object
print(DashboardMissingTable.to_json())

# convert the object into a dict
dashboard_missing_table_dict = dashboard_missing_table_instance.to_dict()
# create an instance of DashboardMissingTable from a dict
dashboard_missing_table_from_dict = DashboardMissingTable.from_dict(dashboard_missing_table_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


