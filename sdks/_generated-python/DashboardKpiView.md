# DashboardKpiView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'kpi']
**value** | **str** |  | 
**comparison** | **str** |  | [optional] 
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_kpi_view import DashboardKpiView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardKpiView from a JSON string
dashboard_kpi_view_instance = DashboardKpiView.from_json(json)
# print the JSON string representation of the object
print(DashboardKpiView.to_json())

# convert the object into a dict
dashboard_kpi_view_dict = dashboard_kpi_view_instance.to_dict()
# create an instance of DashboardKpiView from a dict
dashboard_kpi_view_from_dict = DashboardKpiView.from_dict(dashboard_kpi_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


