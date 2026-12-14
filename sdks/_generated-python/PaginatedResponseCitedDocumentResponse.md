# PaginatedResponseCitedDocumentResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[CitedDocumentResponse]**](CitedDocumentResponse.md) | List of items | 
**total** | **int** | Total number of items | 
**limit** | **int** | Number of items per page | 
**offset** | **int** | Number of items to skip | 

## Example

```python
from ksapi.models.paginated_response_cited_document_response import PaginatedResponseCitedDocumentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResponseCitedDocumentResponse from a JSON string
paginated_response_cited_document_response_instance = PaginatedResponseCitedDocumentResponse.from_json(json)
# print the JSON string representation of the object
print(PaginatedResponseCitedDocumentResponse.to_json())

# convert the object into a dict
paginated_response_cited_document_response_dict = paginated_response_cited_document_response_instance.to_dict()
# create an instance of PaginatedResponseCitedDocumentResponse from a dict
paginated_response_cited_document_response_from_dict = PaginatedResponseCitedDocumentResponse.from_dict(paginated_response_cited_document_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


