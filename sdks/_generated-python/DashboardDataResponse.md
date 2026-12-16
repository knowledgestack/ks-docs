# DashboardDataResponse

Each requested dataset's outcome; some can have rows while others failed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**datasets** | [**Dict[str, DashboardDatasetResult]**](DashboardDatasetResult.md) | Per dataset id: rows, or the reason there are none. Every dataset asked for has an entry, so check each entry&#39;s status: a 200 does not mean every dataset ran | 

## Example

```python
from ksapi.models.dashboard_data_response import DashboardDataResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardDataResponse from a JSON string
dashboard_data_response_instance = DashboardDataResponse.from_json(json)
# print the JSON string representation of the object
print(DashboardDataResponse.to_json())

# convert the object into a dict
dashboard_data_response_dict = dashboard_data_response_instance.to_dict()
# create an instance of DashboardDataResponse from a dict
dashboard_data_response_from_dict = DashboardDataResponse.from_dict(dashboard_data_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


