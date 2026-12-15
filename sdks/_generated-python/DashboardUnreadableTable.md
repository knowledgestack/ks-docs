# DashboardUnreadableTable

A table behind the dashboard that a recipient could not query.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data_source_id** | **UUID** |  | 
**table** | **str** |  | 
**follows_source_file** | **bool** | True for a table landed from an Excel or CSV file: the recipient needs read access to that file, and no grant on the table or its data source changes that. Otherwise a grant on the table, from an admin or whoever manages access to it, lets them read it. | 

## Example

```python
from ksapi.models.dashboard_unreadable_table import DashboardUnreadableTable

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardUnreadableTable from a JSON string
dashboard_unreadable_table_instance = DashboardUnreadableTable.from_json(json)
# print the JSON string representation of the object
print(DashboardUnreadableTable.to_json())

# convert the object into a dict
dashboard_unreadable_table_dict = dashboard_unreadable_table_instance.to_dict()
# create an instance of DashboardUnreadableTable from a dict
dashboard_unreadable_table_from_dict = DashboardUnreadableTable.from_dict(dashboard_unreadable_table_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


