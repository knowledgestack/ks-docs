# DashboardFilter


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**label** | **str** |  | 
**kind** | [**DashboardFilterKind**](DashboardFilterKind.md) |  | 
**default** | **object** | Text or a number, a list of text for a multi-select, or {start, end} for a range; null when the filter starts unset | [optional] 
**options** | **List[str]** |  | [optional] 
**options_from** | [**DashboardOptionsSource**](DashboardOptionsSource.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_filter import DashboardFilter

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardFilter from a JSON string
dashboard_filter_instance = DashboardFilter.from_json(json)
# print the JSON string representation of the object
print(DashboardFilter.to_json())

# convert the object into a dict
dashboard_filter_dict = dashboard_filter_instance.to_dict()
# create an instance of DashboardFilter from a dict
dashboard_filter_from_dict = DashboardFilter.from_dict(dashboard_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


