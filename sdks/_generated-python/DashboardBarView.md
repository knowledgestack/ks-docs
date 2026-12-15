# DashboardBarView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'bar']
**x** | **str** |  | 
**y** | **List[str]** |  | 
**series** | **str** |  | [optional] 
**stacked** | **bool** |  | [optional] [default to False]
**horizontal** | **bool** |  | [optional] [default to False]
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_bar_view import DashboardBarView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardBarView from a JSON string
dashboard_bar_view_instance = DashboardBarView.from_json(json)
# print the JSON string representation of the object
print(DashboardBarView.to_json())

# convert the object into a dict
dashboard_bar_view_dict = dashboard_bar_view_instance.to_dict()
# create an instance of DashboardBarView from a dict
dashboard_bar_view_from_dict = DashboardBarView.from_dict(dashboard_bar_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


