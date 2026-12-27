# SetApprovalStateRequest

Body for ``POST /v1/path-parts/{path_part_id}/approval``.  Single endpoint covers every transition in the state machine:  * ``{state: \"pending\"}`` — request approval (from ``not_required``),   request it again (from ``rejected``) OR unapprove (from ``approved``).   Server dispatches on current state. * ``{state: \"approved\", reason?, version_id?}`` — approve. For folders,   fails 409 if any descendant is still ``pending`` or ``rejected``.   ``reason`` is an optional reviewer note persisted on the audit row;   ``version_id`` names the document version reviewed. * ``{state: \"rejected\", reason, version_id?}`` — request changes (from   ``pending``, or again from ``rejected``), with the reason the changes   are needed. * ``{state: \"not_required\", reason?}`` — withdraw the review (from   ``pending`` or ``rejected``); not for agents.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** | Target approval state. &#x60;&#x60;pending&#x60;&#x60; means &#39;request approval&#39; (from not_required, or again from rejected) or &#39;unapprove&#39; (from approved) — server dispatches on current state. &#x60;&#x60;rejected&#x60;&#x60; requests changes, shown as &#39;Changes requested&#39;: from pending, or again from rejected, on any item but a workflow run, with a &#x60;&#x60;reason&#x60;&#x60;. &#x60;&#x60;not_required&#x60;&#x60; withdraws the review, from pending or rejected: not for an agent (403), a run, or an item under a run that is pending or approved (409 &#x60;&#x60;approval_required_by_workflow&#x60;&#x60;), nor an item below a folder in review (409 &#x60;&#x60;conflict&#x60;&#x60;). | 
**reason** | **str** | Reviewer note attached to the decision; optional except with &#x60;&#x60;rejected&#x60;&#x60;, which needs one that is not blank (it is stored trimmed). | [optional] 
**version_id** | **UUID** | With &#x60;&#x60;approved&#x60;&#x60; or &#x60;&#x60;rejected&#x60;&#x60;, on a document: the version reviewed. If it is not the document&#39;s active version when the decision is made, the call is refused with 409 &#x60;&#x60;approval_version_mismatch&#x60;&#x60;, naming the current one, and nothing changes. Without it the decision covers the active version. 400 on any item but a document; with &#x60;&#x60;pending&#x60;&#x60; or &#x60;&#x60;not_required&#x60;&#x60; the body is invalid (422). | [optional] 

## Example

```python
from ksapi.models.set_approval_state_request import SetApprovalStateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SetApprovalStateRequest from a JSON string
set_approval_state_request_instance = SetApprovalStateRequest.from_json(json)
# print the JSON string representation of the object
print(SetApprovalStateRequest.to_json())

# convert the object into a dict
set_approval_state_request_dict = set_approval_state_request_instance.to_dict()
# create an instance of SetApprovalStateRequest from a dict
set_approval_state_request_from_dict = SetApprovalStateRequest.from_dict(set_approval_state_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


