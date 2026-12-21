# CreateWorkflowDefinitionRequest

Create a new workflow definition.  Inputs are per-run (see ``POST /workflow-definitions/{id}/runs``) so only the instruction lives on the definition. ``instruction_path_part_id`` is a ``DOCUMENT`` path_part.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schedule_cadence** | [**ScheduleCadence**](ScheduleCadence.md) |  | [optional] 
**schedule_start_at** | **datetime** | First occurrence. Read in &#x60;&#x60;schedule_timezone&#x60;&#x60;, so its local wall time, weekday and day of month drive the recurrence. A MONTHLY schedule must land on or before the 28th: Temporal silently skips months that are too short. | [optional] 
**schedule_timezone** | **str** | IANA zone the schedule fires in, e.g. &#x60;&#x60;Asia/Shanghai&#x60;&#x60;. Optional: omit it to inherit the tenant timezone. Only set it to fire in a different zone than the tenant&#39;s. Must be an IANA name, not an ISO offset — an offset stops meaning the same wall clock across DST. | [optional] 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**max_run_duration_seconds** | **int** |  | [optional] [default to 1800]
**parent_path_part_id** | **UUID** | The &#x60;&#x60;path_part_id&#x60;&#x60; of the folder the workflow is created under (the folder&#39;s PathPart id, not the Folder PDO id). The caller needs write access to it; the workflow may live anywhere in the path tree. | 
**instruction_path_part_id** | **UUID** | DOCUMENT path_part of the instruction document. Omit (or pass null) to have the server auto-create an empty instruction.md. | [optional] 
**approval_required** | **bool** |  | 
**is_template** | **bool** | Create a non-runnable template. Templates are excluded from the default list and cannot have runs; users instantiate them into their own runnable workflow. Immutable after creation. | [optional] [default to False]
**selected_skill_ids** | **List[UUID]** | Skill PDO ids force-loaded into every run of this workflow by default (prefill). Each run inherits these and may add more; the agent can still discover others via search. Each must be a SKILL the caller can read. | [optional] 
**common_file_path_part_ids** | **List[UUID]** | Optional path_part ids of common files (DOCUMENT / FOLDER / DATA_SOURCE / API_CONNECTION) attached to every run of this workflow — e.g. an output template. Merged with each run&#39;s own inputs at Start. The caller must be able to read each one. | [optional] 
**default_publish_path_part_id** | **UUID** | FOLDER path_part a new run starts with as its &#x60;&#x60;publish_path_part_id&#x60;&#x60;, where its outputs are published; each run may choose another. The caller needs write access to it. The Shared and Private roots (&#x60;&#x60;/shared&#x60;&#x60;, &#x60;&#x60;/users/{user_id}&#x60;&#x60;) qualify; a folder inside a workflow run, sealed by an approval or otherwise system-managed is refused with 422 &#x60;&#x60;invalid_publish_destination&#x60;&#x60;, and one in a skill or memory tree with 409 &#x60;&#x60;managed_path&#x60;&#x60;. | [optional] 
**auto_publish** | **bool** | Whether runs publish their outputs on their own; each run may override it. Needs &#x60;&#x60;default_publish_path_part_id&#x60;&#x60;. Omit (or pass null) for the default: on when the definition has a folder and its runs need no approval, off otherwise. | [optional] 

## Example

```python
from ksapi.models.create_workflow_definition_request import CreateWorkflowDefinitionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateWorkflowDefinitionRequest from a JSON string
create_workflow_definition_request_instance = CreateWorkflowDefinitionRequest.from_json(json)
# print the JSON string representation of the object
print(CreateWorkflowDefinitionRequest.to_json())

# convert the object into a dict
create_workflow_definition_request_dict = create_workflow_definition_request_instance.to_dict()
# create an instance of CreateWorkflowDefinitionRequest from a dict
create_workflow_definition_request_from_dict = CreateWorkflowDefinitionRequest.from_dict(create_workflow_definition_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


