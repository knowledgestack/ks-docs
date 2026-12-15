# DashboardOptionsSource

A select filter's choices, read from a dataset column.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dataset_id** | **str** |  | 
**column** | **str** |  | 

## Example

```python
from ksapi.models.dashboard_options_source import DashboardOptionsSource

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardOptionsSource from a JSON string
dashboard_options_source_instance = DashboardOptionsSource.from_json(json)
# print the JSON string representation of the object
print(DashboardOptionsSource.to_json())

# convert the object into a dict
dashboard_options_source_dict = dashboard_options_source_instance.to_dict()
# create an instance of DashboardOptionsSource from a dict
dashboard_options_source_from_dict = DashboardOptionsSource.from_dict(dashboard_options_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


