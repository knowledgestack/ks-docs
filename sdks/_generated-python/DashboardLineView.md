# DashboardLineView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'line']
**x** | **str** |  | 
**y** | **List[str]** |  | 
**series** | **str** |  | [optional] 
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_line_view import DashboardLineView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardLineView from a JSON string
dashboard_line_view_instance = DashboardLineView.from_json(json)
# print the JSON string representation of the object
print(DashboardLineView.to_json())

# convert the object into a dict
dashboard_line_view_dict = dashboard_line_view_instance.to_dict()
# create an instance of DashboardLineView from a dict
dashboard_line_view_from_dict = DashboardLineView.from_dict(dashboard_line_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


