# DocumentVersionResponse

DocumentVersion response model.  Shared schema for DocumentVersion responses, used by Document endpoints and DocumentVersion endpoints.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | DocumentVersion ID | 
**path_part_id** | **UUID** | PathPart ID | 
**version** | **int** | Version number (0, 1, 2...) | 
**name** | **str** | Auto-generated name from path_part (v0, v1, ...) | 
**parent_path_id** | **UUID** | Document&#39;s PathPart ID | 
**document_id** | **UUID** | Readable parent document ID on a version detail lookup. | [optional] 
**materialized_path** | **str** | Full materialized path from root | 
**system_managed** | **bool** | Whether this version is system-managed | 
**tenant_id** | **UUID** | Tenant ID | 
**uploader** | [**UserInfo**](UserInfo.md) |  | 
**created_at** | **datetime** | Creation timestamp | 
**updated_at** | **datetime** | Last update timestamp | 
**asset_s3_url** | **str** | Presigned URL to download the source document (6-hour validity) | [optional] 
**searchable_preview_url** | **str** | Presigned PDF preview URL (6-hour validity) with an invisible OCR text layer on scanned pages when available. Use asset_s3_url if null. | [optional] 
**cited_asset_s3_url** | **str** | Presigned URL (6-hour validity) to the agent&#39;s cited copy of the source, with KS Citation comments intact; null unless one was stored. For the agent edit round-trip only. Use asset_s3_url to download the clean source. | [optional] 
**fast_plaintext_url** | **str** | Presigned URL to download the fast plaintext export (6-hour validity) | [optional] 
**transcript_url** | **str** | Presigned URL (6-hour validity) to the ASR transcript JSON with per-segment start_ms/end_ms/text; null for non-media. Chunks pack many segments into one, so this is what a client reads to follow a recording line by line. | [optional] 
**page_screenshot_urls** | **List[str]** | Presigned URLs (6-hour validity) to per-page WEBP screenshots in page order: index 0 is page 1, index N-1 is page N. Populated only when the request includes include_page_screenshots&#x3D;true; null otherwise. | [optional] 
**system_metadata** | [**DocumentVersionMetadata**](DocumentVersionMetadata.md) |  | [optional] 
**usable_as_run_input** | **bool** | For a workflow run&#39;s output: whether later runs may use this version as an input. True once it is the output&#39;s active version, its file is ready, its run completed, and the output is approved for this version or needs no approval; a dashboard also needs a published version and no unpublished changes. Pinning plays no part. Populated on GET /v1/document_versions/{version_id} and on GET /v1/documents/{document_id}&#39;s active_version, and null on every other response, so null there says nothing. On those two it is null for a version that is no draft at all: one outside every run&#39;s outputs, an output ingested in full, or a file output with no pipeline state; later runs take those as any input. | [optional] 

## Example

```python
from ksapi.models.document_version_response import DocumentVersionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentVersionResponse from a JSON string
document_version_response_instance = DocumentVersionResponse.from_json(json)
# print the JSON string representation of the object
print(DocumentVersionResponse.to_json())

# convert the object into a dict
document_version_response_dict = document_version_response_instance.to_dict()
# create an instance of DocumentVersionResponse from a dict
document_version_response_from_dict = DocumentVersionResponse.from_dict(document_version_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


