# DashboardTableColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**column** | **str** |  | 
**label** | **str** |  | [optional] [default to '']
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 
**align** | **str** |  | [optional] [default to 'left']

## Example

```python
from ksapi.models.dashboard_table_column import DashboardTableColumn

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardTableColumn from a JSON string
dashboard_table_column_instance = DashboardTableColumn.from_json(json)
# print the JSON string representation of the object
print(DashboardTableColumn.to_json())

# convert the object into a dict
dashboard_table_column_dict = dashboard_table_column_instance.to_dict()
# create an instance of DashboardTableColumn from a dict
dashboard_table_column_from_dict = DashboardTableColumn.from_dict(dashboard_table_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


