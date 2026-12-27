# SetWorkflowRunApprovalRequest

Body for ``POST /v1/workflow-runs/{run_id}/approval``.  ``approved`` approves a completed run in one call: its outputs under ``outputs/`` (see ``outputs_digest``), then the run folder. ``pending`` takes an approved run's approval back, with its approved outputs', and moves each live published copy to the trash and unlinks it. ``reason`` is an optional reviewer note persisted on each approval audit row or unapproval event.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** |  | 
**reason** | **str** | Optional reviewer note attached to the decision. | [optional] 
**outputs_digest** | **str** | With &#x60;&#x60;approved&#x60;&#x60;: the run&#39;s &#x60;&#x60;outputs_digest&#x60;&#x60; as the reviewer saw it. If its outputs differ when the run is approved (one was saved, revised, changed or removed), the call is refused with 409 &#x60;&#x60;approval_outputs_changed&#x60;&#x60;, giving the digest now, and nothing changes. A match approves every output it covers, those not yet put up for review included. Without it only the outputs pending review are approved. Either way an output approved on another version is approved on the one it serves, and an output with changes requested refuses the approval (409 &#x60;&#x60;conflict&#x60;&#x60;, naming it) until it is approved. | [optional] 

## Example

```python
from ksapi.models.set_workflow_run_approval_request import SetWorkflowRunApprovalRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SetWorkflowRunApprovalRequest from a JSON string
set_workflow_run_approval_request_instance = SetWorkflowRunApprovalRequest.from_json(json)
# print the JSON string representation of the object
print(SetWorkflowRunApprovalRequest.to_json())

# convert the object into a dict
set_workflow_run_approval_request_dict = set_workflow_run_approval_request_instance.to_dict()
# create an instance of SetWorkflowRunApprovalRequest from a dict
set_workflow_run_approval_request_from_dict = SetWorkflowRunApprovalRequest.from_dict(set_workflow_run_approval_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


