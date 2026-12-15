# DashboardRemoveFilter


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**id** | **str** |  | 

## Example

```python
from ksapi.models.dashboard_remove_filter import DashboardRemoveFilter

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardRemoveFilter from a JSON string
dashboard_remove_filter_instance = DashboardRemoveFilter.from_json(json)
# print the JSON string representation of the object
print(DashboardRemoveFilter.to_json())

# convert the object into a dict
dashboard_remove_filter_dict = dashboard_remove_filter_instance.to_dict()
# create an instance of DashboardRemoveFilter from a dict
dashboard_remove_filter_from_dict = DashboardRemoveFilter.from_dict(dashboard_remove_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


