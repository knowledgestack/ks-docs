# WorkflowDefinitionResponse

Workflow definition response.  Doubles as a discriminated-union variant for folder-listing responses. The ``part_type`` literal is the discriminator: when the FE walks a folder tree it sees this shape mixed in with ``FolderResponse`` / ``DocumentResponse`` and can route to the dedicated workflow page based on ``part_type``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**part_type** | **str** | Path part type | [optional] [default to 'WORKFLOW_DEFINITION']
**id** | **UUID** |  | 
**path_part_id** | **UUID** | WORKFLOW_DEFINITION path_part of this definition | 
**parent_path_part_id** | **UUID** | FOLDER path_part of the containing folder | 
**materialized_path** | **str** | Full materialized path from root | 
**tenant_id** | **UUID** |  | 
**name** | **str** |  | 
**description** | **str** |  | 
**max_run_duration_seconds** | **int** |  | 
**instruction_path_part_id** | **UUID** | DOCUMENT path_part of the instruction document | 
**is_active** | **bool** |  | 
**approval_required** | **bool** |  | 
**is_template** | **bool** | Whether this definition is a non-runnable template | 
**selected_skill_ids** | **List[UUID]** | Skill PDO ids force-loaded into every run by default. The FE prefills these as the run&#39;s selected skills. | [optional] 
**common_file_path_part_ids** | **List[UUID]** | Common files attached to every run (path_part ids). The FE renders these as &#39;attached to every run&#39; on the workflow page. | [optional] 
**default_publish_path_part_id** | **UUID** | FOLDER path_part a new run starts with as its &#x60;&#x60;publish_path_part_id&#x60;&#x60;; null when none is set, or the folder was purged. | [optional] 
**auto_publish** | **bool** | Whether a new run publishes its outputs on its own by default. A purged folder leaves it as stored, for a folder set later, but while &#x60;&#x60;default_publish_path_part_id&#x60;&#x60; is null runs that omit their own &#x60;&#x60;auto_publish&#x60;&#x60; (and scheduled runs) get false. Clients should show it off and disabled while &#x60;&#x60;default_publish_path_part_id&#x60;&#x60; is null. A run made before the purge keeps its own value, and each of its outputs records &#x60;&#x60;DESTINATION_MISSING&#x60;&#x60; if that was its folder too. | 
**created_from_id** | **UUID** | Source definition this workflow was copied from (a template or any other workflow); null if hand-authored. | 
**copy_count** | **int** | Number of workflows copied from this definition. | [optional] [default to 0]
**last_run** | [**LastRunSummary**](LastRunSummary.md) | The definition&#39;s most recent run, or null if never run. | [optional] 
**pending_approval_count** | **int** | Number of this definition&#39;s runs awaiting approval. | [optional] [default to 0]
**approval_state** | [**PathPartApprovalState**](PathPartApprovalState.md) |  | 
**owner** | [**UserInfo**](UserInfo.md) | Current owner (creator) of the workflow, or null if unowned. | [optional] 
**schedule_cadence** | [**ScheduleCadence**](ScheduleCadence.md) |  | [optional] 
**schedule_start_at** | **datetime** | First occurrence, read in &#x60;&#x60;schedule_timezone&#x60;&#x60;. | [optional] 
**schedule_timezone** | **str** | IANA zone the schedule fires in, e.g. &#x60;&#x60;Asia/Shanghai&#x60;&#x60;. Resolved at arm time: the tenant timezone unless the caller overrode it. Null only when unscheduled. | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**pinned_at** | **datetime** | When the caller pinned this item; null when they have not. Set by the folder listings (contents, search, /folders), the chat list, /pins and each item&#39;s own GET; null on the per-type listings and on mutation responses | [optional] 
**permissions** | [**ItemPermissions**](ItemPermissions.md) | Caller&#39;s effective rights; null on mutation responses. | [optional] 

## Example

```python
from ksapi.models.workflow_definition_response import WorkflowDefinitionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WorkflowDefinitionResponse from a JSON string
workflow_definition_response_instance = WorkflowDefinitionResponse.from_json(json)
# print the JSON string representation of the object
print(WorkflowDefinitionResponse.to_json())

# convert the object into a dict
workflow_definition_response_dict = workflow_definition_response_instance.to_dict()
# create an instance of WorkflowDefinitionResponse from a dict
workflow_definition_response_from_dict = WorkflowDefinitionResponse.from_dict(workflow_definition_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


