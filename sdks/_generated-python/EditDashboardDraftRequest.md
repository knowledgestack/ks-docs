# EditDashboardDraftRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revision** | **int** | The draft revision these edits were based on; 0 with no draft | 
**operations** | [**List[DashboardOperation]**](DashboardOperation.md) |  | 

## Example

```python
from ksapi.models.edit_dashboard_draft_request import EditDashboardDraftRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EditDashboardDraftRequest from a JSON string
edit_dashboard_draft_request_instance = EditDashboardDraftRequest.from_json(json)
# print the JSON string representation of the object
print(EditDashboardDraftRequest.to_json())

# convert the object into a dict
edit_dashboard_draft_request_dict = edit_dashboard_draft_request_instance.to_dict()
# create an instance of EditDashboardDraftRequest from a dict
edit_dashboard_draft_request_from_dict = EditDashboardDraftRequest.from_dict(edit_dashboard_draft_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


