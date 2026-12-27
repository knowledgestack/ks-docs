# WorkflowRunAsset

One input or output file/reference of a run, actionable in one call.  ``id`` is the PDO id (``path_part.metadata_obj_id``); ``path_part_id`` is the underlying path part (kept for approval-state / path-part lookups). Route on ``part_type`` to pick the API that takes ``id``: ``DOCUMENT`` → download_document / bulk-download (active version), or get_dashboard when its ``document_type`` is ``DASHBOARD``; ``DOCUMENT_VERSION`` → download_document_version (a version-pinned input, e.g. a cloned run's inputs); ``FOLDER`` / ``DATA_SOURCE`` / ``API_CONNECTION`` → list/query via that type's endpoint. Output assets are always ``DOCUMENT``.  ``origin`` tags an input's provenance. A ``DEFINITION_COMMON`` document is surfaced as a ``DOCUMENT`` (resolved from its pinned version to the parent document) so it routes to the doc page like a run-picked reference.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | PDO id accepted by the download / list-contents APIs | 
**path_part_id** | **UUID** |  | 
**name** | **str** |  | 
**part_type** | [**PartType**](PartType.md) |  | 
**document_type** | [**DocumentType**](DocumentType.md) |  | [optional] 
**materialized_path** | **str** |  | 
**approval_state** | [**PathPartApprovalState**](PathPartApprovalState.md) |  | 
**active_version_id** | **UUID** | A &#x60;&#x60;DOCUMENT&#x60;&#x60; asset&#39;s active version: what a download serves and what an approval now covers. &#x60;&#x60;null&#x60;&#x60; on other part types. | [optional] 
**reviewed_version_id** | **UUID** | The document version the current approval decision covers. &#x60;&#x60;null&#x60;&#x60; while pending, when no decision was made, and for decisions recorded before versions were. | [optional] 
**origin** | [**InputOrigin**](InputOrigin.md) |  | [optional] 
**publication** | [**OutputPublication**](OutputPublication.md) | Where an output was published, or why its automatic publish failed. &#x60;&#x60;null&#x60;&#x60; when it has no live copy and no failure, and on input assets. The copy&#39;s ids and path are null when the caller cannot read it. | [optional] 
**status** | [**OutputStatus**](OutputStatus.md) |  | [optional] 
**publishes_on_approval** | **bool** | Whether approving this output now also publishes it on its own: it is &#x60;&#x60;PENDING_APPROVAL&#x60;&#x60; or &#x60;&#x60;CHANGES_REQUESTED&#x60;&#x60; in a &#x60;&#x60;COMPLETED&#x60;&#x60; run with &#x60;&#x60;auto_publish&#x60;&#x60; and a publish folder, and was neither published nor refused since it was last unapproved. The folder itself is not checked, so the publish may still fail with a &#x60;&#x60;publication.failure_code&#x60;&#x60;. False on input assets. | [optional] [default to False]

## Example

```python
from ksapi.models.workflow_run_asset import WorkflowRunAsset

# TODO update the JSON string below
json = "{}"
# create an instance of WorkflowRunAsset from a JSON string
workflow_run_asset_instance = WorkflowRunAsset.from_json(json)
# print the JSON string representation of the object
print(WorkflowRunAsset.to_json())

# convert the object into a dict
workflow_run_asset_dict = workflow_run_asset_instance.to_dict()
# create an instance of WorkflowRunAsset from a dict
workflow_run_asset_from_dict = WorkflowRunAsset.from_dict(workflow_run_asset_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


