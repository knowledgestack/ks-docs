# DashboardHeatmapView

A grid of two categories, each cell coloured by its value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'heatmap']
**x** | **str** |  | 
**y** | **str** |  | 
**value** | **str** |  | 
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_heatmap_view import DashboardHeatmapView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardHeatmapView from a JSON string
dashboard_heatmap_view_instance = DashboardHeatmapView.from_json(json)
# print the JSON string representation of the object
print(DashboardHeatmapView.to_json())

# convert the object into a dict
dashboard_heatmap_view_dict = dashboard_heatmap_view_instance.to_dict()
# create an instance of DashboardHeatmapView from a dict
dashboard_heatmap_view_from_dict = DashboardHeatmapView.from_dict(dashboard_heatmap_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


