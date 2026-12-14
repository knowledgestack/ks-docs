# CitingDocumentResponse

A document whose versions cite the requested document.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_id** | **UUID** | Document ID | 
**name** | **str** | Current document name | 
**materialized_path** | **str** | Current path from root | 
**document_type** | [**DocumentType**](DocumentType.md) |  | 
**citing_version_numbers** | **List[int]** | The citing document&#39;s versions whose citations name the requested document, ascending. | 
**current_version_cites** | **bool** | Whether its active version still cites the requested document. False when a later version, such as a person&#39;s re-upload, carries no such citation. | 

## Example

```python
from ksapi.models.citing_document_response import CitingDocumentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CitingDocumentResponse from a JSON string
citing_document_response_instance = CitingDocumentResponse.from_json(json)
# print the JSON string representation of the object
print(CitingDocumentResponse.to_json())

# convert the object into a dict
citing_document_response_dict = citing_document_response_instance.to_dict()
# create an instance of CitingDocumentResponse from a dict
citing_document_response_from_dict = CitingDocumentResponse.from_dict(citing_document_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


