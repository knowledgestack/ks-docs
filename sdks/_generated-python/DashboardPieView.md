# DashboardPieView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'pie']
**category** | **str** |  | 
**value** | **str** |  | 
**donut** | **bool** |  | [optional] [default to False]
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_pie_view import DashboardPieView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardPieView from a JSON string
dashboard_pie_view_instance = DashboardPieView.from_json(json)
# print the JSON string representation of the object
print(DashboardPieView.to_json())

# convert the object into a dict
dashboard_pie_view_dict = dashboard_pie_view_instance.to_dict()
# create an instance of DashboardPieView from a dict
dashboard_pie_view_from_dict = DashboardPieView.from_dict(dashboard_pie_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


