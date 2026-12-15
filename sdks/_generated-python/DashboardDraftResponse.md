# DashboardDraftResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revision** | **int** |  | 
**base_version_id** | **UUID** |  | 
**spec** | [**DashboardSpec**](DashboardSpec.md) |  | 
**changed** | [**DashboardChangedIds**](DashboardChangedIds.md) | What the edit changed; null when the draft is only read | 
**run_report** | [**List[DashboardDatasetRun]**](DashboardDatasetRun.md) | How each dataset the edit touched ran; empty for a read | 

## Example

```python
from ksapi.models.dashboard_draft_response import DashboardDraftResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardDraftResponse from a JSON string
dashboard_draft_response_instance = DashboardDraftResponse.from_json(json)
# print the JSON string representation of the object
print(DashboardDraftResponse.to_json())

# convert the object into a dict
dashboard_draft_response_dict = dashboard_draft_response_instance.to_dict()
# create an instance of DashboardDraftResponse from a dict
dashboard_draft_response_from_dict = DashboardDraftResponse.from_dict(dashboard_draft_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


