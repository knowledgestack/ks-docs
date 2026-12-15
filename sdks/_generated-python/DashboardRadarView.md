# DashboardRadarView

A spoke per row, named by ``axis``; a shape per measure or per series value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'radar']
**axis** | **str** |  | 
**y** | **List[str]** |  | 
**series** | **str** |  | [optional] 
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_radar_view import DashboardRadarView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardRadarView from a JSON string
dashboard_radar_view_instance = DashboardRadarView.from_json(json)
# print the JSON string representation of the object
print(DashboardRadarView.to_json())

# convert the object into a dict
dashboard_radar_view_dict = dashboard_radar_view_instance.to_dict()
# create an instance of DashboardRadarView from a dict
dashboard_radar_view_from_dict = DashboardRadarView.from_dict(dashboard_radar_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


