# CitedDocumentResponse

A document the requested version cites, and whether it has changed since.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_id** | **UUID** | Document ID | 
**name** | **str** | Current document name | 
**materialized_path** | **str** | Current path from root | 
**document_type** | [**DocumentType**](DocumentType.md) |  | 
**citation_count** | **int** | How many of the version&#39;s citations name it | 
**newer_version_available** | **bool** | Whether its active version is none of the versions cited: the source has been replaced since it was cited. | 
**cited_text_edited** | **bool** | Whether a cited passage&#39;s text was edited, or removed by re-ingestion, after this version was created. Metadata edits do not count. | 

## Example

```python
from ksapi.models.cited_document_response import CitedDocumentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CitedDocumentResponse from a JSON string
cited_document_response_instance = CitedDocumentResponse.from_json(json)
# print the JSON string representation of the object
print(CitedDocumentResponse.to_json())

# convert the object into a dict
cited_document_response_dict = cited_document_response_instance.to_dict()
# create an instance of CitedDocumentResponse from a dict
cited_document_response_from_dict = CitedDocumentResponse.from_dict(cited_document_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


