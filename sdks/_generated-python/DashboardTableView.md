# DashboardTableView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'table']
**columns** | [**List[DashboardTableColumn]**](DashboardTableColumn.md) |  | 
**sort** | [**DashboardTableSort**](DashboardTableSort.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_table_view import DashboardTableView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardTableView from a JSON string
dashboard_table_view_instance = DashboardTableView.from_json(json)
# print the JSON string representation of the object
print(DashboardTableView.to_json())

# convert the object into a dict
dashboard_table_view_dict = dashboard_table_view_instance.to_dict()
# create an instance of DashboardTableView from a dict
dashboard_table_view_from_dict = DashboardTableView.from_dict(dashboard_table_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


