# DashboardFunnelView

Stages, first to last in the dataset's row order, each sized by its value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'funnel']
**stage** | **str** |  | 
**value** | **str** |  | 
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_funnel_view import DashboardFunnelView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardFunnelView from a JSON string
dashboard_funnel_view_instance = DashboardFunnelView.from_json(json)
# print the JSON string representation of the object
print(DashboardFunnelView.to_json())

# convert the object into a dict
dashboard_funnel_view_dict = dashboard_funnel_view_instance.to_dict()
# create an instance of DashboardFunnelView from a dict
dashboard_funnel_view_from_dict = DashboardFunnelView.from_dict(dashboard_funnel_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


