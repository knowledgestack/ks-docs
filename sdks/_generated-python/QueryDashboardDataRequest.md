# QueryDashboardDataRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**draft** | **bool** | Query the unpublished draft instead; needs write access | [optional] [default to False]
**version_id** | **UUID** | A specific version; the active one when omitted | [optional] 
**filter_values** | **Dict[str, object]** | A value per filter id: text or number, a list for a multi-select, {start, end} for a range. A filter left out takes its default | [optional] 
**dataset_ids** | **List[str]** | Only these datasets, each named once; all when omitted or null, none when empty | [optional] 

## Example

```python
from ksapi.models.query_dashboard_data_request import QueryDashboardDataRequest

# TODO update the JSON string below
json = "{}"
# create an instance of QueryDashboardDataRequest from a JSON string
query_dashboard_data_request_instance = QueryDashboardDataRequest.from_json(json)
# print the JSON string representation of the object
print(QueryDashboardDataRequest.to_json())

# convert the object into a dict
query_dashboard_data_request_dict = query_dashboard_data_request_instance.to_dict()
# create an instance of QueryDashboardDataRequest from a dict
query_dashboard_data_request_from_dict = QueryDashboardDataRequest.from_dict(query_dashboard_data_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


