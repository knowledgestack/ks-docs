# DashboardScatterView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'scatter']
**x** | **str** |  | 
**y** | **str** |  | 
**size** | **str** |  | [optional] 
**series** | **str** |  | [optional] 

## Example

```python
from ksapi.models.dashboard_scatter_view import DashboardScatterView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardScatterView from a JSON string
dashboard_scatter_view_instance = DashboardScatterView.from_json(json)
# print the JSON string representation of the object
print(DashboardScatterView.to_json())

# convert the object into a dict
dashboard_scatter_view_dict = dashboard_scatter_view_instance.to_dict()
# create an instance of DashboardScatterView from a dict
dashboard_scatter_view_from_dict = DashboardScatterView.from_dict(dashboard_scatter_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


