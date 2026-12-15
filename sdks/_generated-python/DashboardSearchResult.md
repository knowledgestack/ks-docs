# DashboardSearchResult

A published dashboard matched by search, readable by the caller.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dashboard_id** | **UUID** |  | 
**name** | **str** |  | 
**description** | **str** |  | 
**materialized_path** | **str** |  | 
**score** | **float** |  | 

## Example

```python
from ksapi.models.dashboard_search_result import DashboardSearchResult

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardSearchResult from a JSON string
dashboard_search_result_instance = DashboardSearchResult.from_json(json)
# print the JSON string representation of the object
print(DashboardSearchResult.to_json())

# convert the object into a dict
dashboard_search_result_dict = dashboard_search_result_instance.to_dict()
# create an instance of DashboardSearchResult from a dict
dashboard_search_result_from_dict = DashboardSearchResult.from_dict(dashboard_search_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


