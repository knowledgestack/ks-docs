# DashboardResponse

A dashboard at one published version.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | The dashboard&#39;s document id | 
**path_part_id** | **UUID** |  | 
**name** | **str** |  | 
**version_id** | **UUID** | The version whose spec this is | 
**version** | **int** | That version&#39;s number | 
**spec** | [**DashboardSpec**](DashboardSpec.md) |  | 
**can_write** | **bool** |  | 
**draft_revision** | **int** | Revision of the unpublished draft; null when there is none or the caller cannot write | 

## Example

```python
from ksapi.models.dashboard_response import DashboardResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardResponse from a JSON string
dashboard_response_instance = DashboardResponse.from_json(json)
# print the JSON string representation of the object
print(DashboardResponse.to_json())

# convert the object into a dict
dashboard_response_dict = dashboard_response_instance.to_dict()
# create an instance of DashboardResponse from a dict
dashboard_response_from_dict = DashboardResponse.from_dict(dashboard_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


