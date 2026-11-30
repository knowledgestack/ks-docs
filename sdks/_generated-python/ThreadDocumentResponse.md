# ThreadDocumentResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_id** | **UUID** |  | 
**document_version_id** | **UUID** | Version the thread used: the saved version of an output, the cited version of a source or the version a run input pins; omitted for a plain reference | [optional] 
**name** | **str** | Current document name | 
**document_type** | [**DocumentType**](DocumentType.md) |  | 
**message_id** | **UUID** | Latest message that used the document | 
**used_at** | **datetime** | When that message was written | 

## Example

```python
from ksapi.models.thread_document_response import ThreadDocumentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ThreadDocumentResponse from a JSON string
thread_document_response_instance = ThreadDocumentResponse.from_json(json)
# print the JSON string representation of the object
print(ThreadDocumentResponse.to_json())

# convert the object into a dict
thread_document_response_dict = thread_document_response_instance.to_dict()
# create an instance of ThreadDocumentResponse from a dict
thread_document_response_from_dict = ThreadDocumentResponse.from_dict(thread_document_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


