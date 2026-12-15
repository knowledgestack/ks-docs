# SearchDashboardsResponse

Ranked dashboards the caller can read.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[DashboardSearchResult]**](DashboardSearchResult.md) |  | 

## Example

```python
from ksapi.models.search_dashboards_response import SearchDashboardsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SearchDashboardsResponse from a JSON string
search_dashboards_response_instance = SearchDashboardsResponse.from_json(json)
# print the JSON string representation of the object
print(SearchDashboardsResponse.to_json())

# convert the object into a dict
search_dashboards_response_dict = search_dashboards_response_instance.to_dict()
# create an instance of SearchDashboardsResponse from a dict
search_dashboards_response_from_dict = SearchDashboardsResponse.from_dict(search_dashboards_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


