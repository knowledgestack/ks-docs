# DashboardComboView

Bars on the left axis, lines on a second axis.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'combo']
**x** | **str** |  | 
**bars** | **List[str]** |  | 
**lines** | **List[str]** |  | 
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 
**line_format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_combo_view import DashboardComboView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardComboView from a JSON string
dashboard_combo_view_instance = DashboardComboView.from_json(json)
# print the JSON string representation of the object
print(DashboardComboView.to_json())

# convert the object into a dict
dashboard_combo_view_dict = dashboard_combo_view_instance.to_dict()
# create an instance of DashboardComboView from a dict
dashboard_combo_view_from_dict = DashboardComboView.from_dict(dashboard_combo_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


