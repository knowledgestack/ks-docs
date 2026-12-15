# DashboardGaugeView

The first row's value on a dial from ``min`` to ``max``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'gauge']
**value** | **str** |  | 
**min** | **float** |  | [optional] [default to 0]
**max** | **float** |  | [optional] [default to 100]
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_gauge_view import DashboardGaugeView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardGaugeView from a JSON string
dashboard_gauge_view_instance = DashboardGaugeView.from_json(json)
# print the JSON string representation of the object
print(DashboardGaugeView.to_json())

# convert the object into a dict
dashboard_gauge_view_dict = dashboard_gauge_view_instance.to_dict()
# create an instance of DashboardGaugeView from a dict
dashboard_gauge_view_from_dict = DashboardGaugeView.from_dict(dashboard_gauge_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


