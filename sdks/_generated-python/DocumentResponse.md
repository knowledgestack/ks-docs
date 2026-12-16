# DocumentResponse

Document response model.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**part_type** | **str** | Path part type | 
**id** | **UUID** | Document ID | 
**path_part_id** | **UUID** | PathPart ID | 
**name** | **str** | Document name | 
**parent_path_part_id** | **UUID** | Parent PathPart ID | 
**document_type** | [**DocumentType**](DocumentType.md) |  | 
**document_origin** | [**DocumentOrigin**](DocumentOrigin.md) |  | 
**active_version_id** | **UUID** | Active version ID | 
**active_version** | [**DocumentVersionResponse**](DocumentVersionResponse.md) |  | 
**materialized_path** | **str** | Full materialized path from root | 
**system_managed** | **bool** | Whether this document is system-managed | 
**approval_state** | [**PathPartApprovalState**](PathPartApprovalState.md) |  | 
**exclude_from_qdrant** | **bool** | Direct exclusion flag on this document&#39;s path part only. The effective exclusion also applies when any ancestor folder has the flag set — fetch the ancestry to determine effective state. | 
**tenant_id** | **UUID** | Tenant ID | 
**owner** | [**UserInfo**](UserInfo.md) | Current owner (creator) of the document, or null if unowned. Transferable via PATCH by the current owner or an ADMIN/OWNER. | [optional] 
**created_at** | **datetime** | Creation timestamp | 
**updated_at** | **datetime** | Last update timestamp | 
**tags** | [**List[TagResponse]**](TagResponse.md) | Tags attached to this document | [optional] 
**pinned_at** | **datetime** | When the caller pinned this item; null when they have not. Set by the folder listings (contents, search, /folders), the chat list, /pins and each item&#39;s own GET; null on the per-type listings and on mutation responses | [optional] 
**permissions** | [**ItemPermissions**](ItemPermissions.md) | Caller&#39;s effective rights; null on mutation responses. | [optional] 
**checkout** | [**DocumentCheckoutResponse**](DocumentCheckoutResponse.md) | Active write-lock state. Null when no checkout is held. Populated on detail endpoints (GET /v1/documents/{id}). Any tenant member with read access may observe this state. | [optional] 
**published_from** | [**PublicationLink**](PublicationLink.md) | The run output this copy was published from. Populated on detail endpoints (GET /v1/documents/{id}); null elsewhere, when this is not a published copy, or no longer one: taken down, moved to the trash (a restore does not link it again), or its output permanently deleted. | [optional] 
**published_to** | [**PublicationLink**](PublicationLink.md) | The live copy this run output was published as. Populated on detail endpoints (GET /v1/documents/{id}); null elsewhere or when it has no live copy. | [optional] 
**approval** | [**DocumentApproval**](DocumentApproval.md) | Who last moved this document&#39;s approval, and when. Populated on detail endpoints (GET /v1/documents/{id}); null elsewhere or when its approval never changed. A published copy carries its output&#39;s. | [optional] 

## Example

```python
from ksapi.models.document_response import DocumentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentResponse from a JSON string
document_response_instance = DocumentResponse.from_json(json)
# print the JSON string representation of the object
print(DocumentResponse.to_json())

# convert the object into a dict
document_response_dict = document_response_instance.to_dict()
# create an instance of DocumentResponse from a dict
document_response_from_dict = DocumentResponse.from_dict(document_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


