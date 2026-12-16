# SearchDashboardsRequest

Find published dashboards by what they show.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **str** | What the dashboard should show, in any language; at most what the embedder reads of one input | 
**top_k** | **int** | Number of dashboards | [optional] [default to 10]
**score_threshold** | **float** | Minimum similarity score | [optional] [default to 0.0]

## Example

```python
from ksapi.models.search_dashboards_request import SearchDashboardsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SearchDashboardsRequest from a JSON string
search_dashboards_request_instance = SearchDashboardsRequest.from_json(json)
# print the JSON string representation of the object
print(SearchDashboardsRequest.to_json())

# convert the object into a dict
search_dashboards_request_dict = search_dashboards_request_instance.to_dict()
# create an instance of SearchDashboardsRequest from a dict
search_dashboards_request_from_dict = SearchDashboardsRequest.from_dict(search_dashboards_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


