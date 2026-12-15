# DashboardDataResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**datasets** | [**Dict[str, DashboardDatasetResult]**](DashboardDatasetResult.md) | Per dataset id: rows, or the reason there are none | 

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


