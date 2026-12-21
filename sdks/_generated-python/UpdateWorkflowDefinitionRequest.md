# UpdateWorkflowDefinitionRequest

Full replacement (PUT semantics).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schedule_cadence** | [**ScheduleCadence**](ScheduleCadence.md) |  | [optional] 
**schedule_start_at** | **datetime** | First occurrence. Read in &#x60;&#x60;schedule_timezone&#x60;&#x60;, so its local wall time, weekday and day of month drive the recurrence. A MONTHLY schedule must land on or before the 28th: Temporal silently skips months that are too short. | [optional] 
**schedule_timezone** | **str** | IANA zone the schedule fires in, e.g. &#x60;&#x60;Asia/Shanghai&#x60;&#x60;. Optional: omit it to inherit the tenant timezone. Only set it to fire in a different zone than the tenant&#39;s. Must be an IANA name, not an ISO offset — an offset stops meaning the same wall clock across DST. | [optional] 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**max_run_duration_seconds** | **int** |  | [optional] [default to 1800]
**instruction_path_part_id** | **UUID** | DOCUMENT path_part of the instruction document. Pass null (or omit) to retain the existing pinned instruction; pass a UUID to replace it. Never nulled out — the column is NOT NULL. | [optional] 
**parent_path_part_id** | **UUID** | FOLDER path_part to move the definition under. Pass null (or omit) to leave it where it is. The move is rejected with 409 while any run of this definition is IN_PROGRESS. | [optional] 
**is_active** | **bool** |  | 
**approval_required** | **bool** |  | 
**selected_skill_ids** | **List[UUID]** | Skill PDO ids force-loaded into every run by default. Retain-on-None PUT semantics: null (or omit) keeps the stored list, [] clears, a list replaces. Each must be a readable SKILL. | [optional] 
**common_file_path_part_ids** | **List[UUID]** | Common files attached to every run (DOCUMENT / FOLDER / DATA_SOURCE / API_CONNECTION path_part ids). Like &#x60;&#x60;instruction_path_part_id&#x60;&#x60;, this is the exception to PUT semantics: null (or omit) retains the stored list; pass [] to clear; pass a list to replace it wholesale. The caller must be able to read each one. | [optional] 
**default_publish_path_part_id** | **UUID** | FOLDER path_part a new run starts with as its &#x60;&#x60;publish_path_part_id&#x60;&#x60;. Omit to keep the stored folder; pass null to clear it. A new folder is checked as on create. Existing runs keep the folder they have. | [optional] 
**auto_publish** | **bool** | Whether runs publish their outputs on their own. Omit (or pass null) to keep the stored setting, or, on an update that sets a folder while none is stored and auto-publish is off (never set, cleared or purged), to take the default: on when runs need no approval. Refused with 422 when the workflow would auto-publish without a folder. | [optional] 

## Example

```python
from ksapi.models.update_workflow_definition_request import UpdateWorkflowDefinitionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateWorkflowDefinitionRequest from a JSON string
update_workflow_definition_request_instance = UpdateWorkflowDefinitionRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateWorkflowDefinitionRequest.to_json())

# convert the object into a dict
update_workflow_definition_request_dict = update_workflow_definition_request_instance.to_dict()
# create an instance of UpdateWorkflowDefinitionRequest from a dict
update_workflow_definition_request_from_dict = UpdateWorkflowDefinitionRequest.from_dict(update_workflow_definition_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


