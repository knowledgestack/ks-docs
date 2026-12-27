# WorkflowRunResponse

Workflow run response.  Doubles as a discriminated-union variant for folder-listing responses so the FE can mix WD/Run entries with regular folders + documents and route based on ``part_type``.  Two-step flow note: a NOT_STARTED run has ``started_at=None`` and ``run_snapshot=None``; both are populated when Start dispatches the run. The flat ``input_path_part_ids`` list carries the currently-pinned KB references so the FE can render them on a NOT_STARTED run (the snapshot's typed list is not available yet).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**part_type** | **str** | Path part type | [optional] [default to 'WORKFLOW_RUN']
**id** | **UUID** |  | 
**path_part_id** | **UUID** | WORKFLOW_RUN path_part of this run | 
**parent_path_part_id** | **UUID** | FOLDER path_part of the containing folder | 
**materialized_path** | **str** | Full materialized path from root | 
**tenant_id** | **UUID** |  | 
**name** | **str** | Run display name; mirrors &#x60;&#x60;path_part.name&#x60;&#x60; (the run&#39;s UUID until a slug feature lands). | 
**workflow_definition_id** | **UUID** |  | 
**triggered_by** | [**UserInfo**](UserInfo.md) |  | 
**execution_state** | [**WorkflowExecutionState**](WorkflowExecutionState.md) |  | 
**approval_state** | [**PathPartApprovalState**](PathPartApprovalState.md) |  | 
**started_at** | **datetime** | When Start dispatched the run. NULL while the run is NOT_STARTED. | 
**completed_at** | **datetime** |  | 
**run_snapshot** | [**WorkflowRunSnapshot**](WorkflowRunSnapshot.md) | Frozen workflow configuration captured at Start time. NULL while the run is NOT_STARTED. | 
**error** | **str** |  | 
**failure_code** | [**RunFailureCode**](RunFailureCode.md) |  | [optional] 
**auto_start** | **bool** | Whether the run dispatches itself once its &#x60;&#x60;inputs/&#x60;&#x60; uploads finish ingesting, with no separate Start call. | 
**auto_start_user_message** | **str** | The note applied when this run auto-starts (set via create / PATCH &#x60;&#x60;user_message&#x60;&#x60;); null when none was supplied. | [optional] 
**publish_path_part_id** | **UUID** | FOLDER path_part this run&#39;s outputs are published into; it started as the workflow&#39;s unless the create request named another, and a later change of the workflow&#39;s leaves it alone. Null when none was set, or the folder was purged: the run then publishes nowhere on its own, whatever folder the workflow has. | 
**auto_publish** | **bool** | Whether the run publishes its outputs into &#x60;&#x60;publish_path_part_id&#x60;&#x60; on its own. | 
**auto_publish_warning** | [**PublishFailureCode**](PublishFailureCode.md) |  | [optional] 
**inputs** | [**RunFolder**](RunFolder.md) |  | 
**outputs** | [**RunFolder**](RunFolder.md) |  | 
**outputs_digest** | **str** | Names the outputs in &#x60;&#x60;outputs.assets&#x60;&#x60; as they are now: each document, the version it serves and that version&#39;s stored metadata (its file, citations and pipeline state), which a write changes without a new version. 64 lowercase hex characters to send back unchanged when approving the run, so an output saved, revised, changed or removed since is not approved unseen. Null only from an API pod older than this field. | [optional] 
**discussions** | [**RunFolderRef**](RunFolderRef.md) |  | 
**excluded_common_files** | [**List[ExcludedCommonFile]**](ExcludedCommonFile.md) | Definition common files that were excluded from this run at Start (deleted or unreadable by the starter). Empty until Start builds the snapshot, and empty for the common happy path. | [optional] 
**run_thread_id** | **UUID** | The run&#39;s primary chat thread (1:1). NULL while NOT_STARTED; set by Start. The FE opens the run by opening this thread. | [optional] 
**owner** | [**UserInfo**](UserInfo.md) | Current owner (creator) of the run, or null if unowned. Usually the same user as &#x60;&#x60;triggered_by&#x60;&#x60; unless ownership was transferred. | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**pinned_at** | **datetime** | When the caller pinned this item; null when they have not. Set by the folder listings (contents, search, /folders), the chat list, /pins and each item&#39;s own GET; null on the per-type listings and on mutation responses | [optional] 
**permissions** | [**ItemPermissions**](ItemPermissions.md) | Caller&#39;s effective rights; null on mutation responses. | [optional] 

## Example

```python
from ksapi.models.workflow_run_response import WorkflowRunResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WorkflowRunResponse from a JSON string
workflow_run_response_instance = WorkflowRunResponse.from_json(json)
# print the JSON string representation of the object
print(WorkflowRunResponse.to_json())

# convert the object into a dict
workflow_run_response_dict = workflow_run_response_instance.to_dict()
# create an instance of WorkflowRunResponse from a dict
workflow_run_response_from_dict = WorkflowRunResponse.from_dict(workflow_run_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


