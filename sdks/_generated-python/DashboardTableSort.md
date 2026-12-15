# DashboardTableSort


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**column** | **str** |  | 
**descending** | **bool** |  | [optional] [default to False]

## Example

```python
from ksapi.models.dashboard_table_sort import DashboardTableSort

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardTableSort from a JSON string
dashboard_table_sort_instance = DashboardTableSort.from_json(json)
# print the JSON string representation of the object
print(DashboardTableSort.to_json())

# convert the object into a dict
dashboard_table_sort_dict = dashboard_table_sort_instance.to_dict()
# create an instance of DashboardTableSort from a dict
dashboard_table_sort_from_dict = DashboardTableSort.from_dict(dashboard_table_sort_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


