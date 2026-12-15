# DashboardAreaView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'area']
**x** | **str** |  | 
**y** | **List[str]** |  | 
**series** | **str** |  | [optional] 
**stacked** | **bool** |  | [optional] [default to False]
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_area_view import DashboardAreaView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardAreaView from a JSON string
dashboard_area_view_instance = DashboardAreaView.from_json(json)
# print the JSON string representation of the object
print(DashboardAreaView.to_json())

# convert the object into a dict
dashboard_area_view_dict = dashboard_area_view_instance.to_dict()
# create an instance of DashboardAreaView from a dict
dashboard_area_view_from_dict = DashboardAreaView.from_dict(dashboard_area_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


