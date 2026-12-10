# EmailAttachmentV2Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_id** | **UUID** |  | 
**document_version_id** | **UUID** |  | 
**path_part_id** | **UUID** |  | 
**name** | **str** |  | 
**document_type** | [**DocumentType**](DocumentType.md) |  | 
**created_at** | **datetime** |  | 

## Example

```python
from ksapi.models.email_attachment_v2_response import EmailAttachmentV2Response

# TODO update the JSON string below
json = "{}"
# create an instance of EmailAttachmentV2Response from a JSON string
email_attachment_v2_response_instance = EmailAttachmentV2Response.from_json(json)
# print the JSON string representation of the object
print(EmailAttachmentV2Response.to_json())

# convert the object into a dict
email_attachment_v2_response_dict = email_attachment_v2_response_instance.to_dict()
# create an instance of EmailAttachmentV2Response from a dict
email_attachment_v2_response_from_dict = EmailAttachmentV2Response.from_dict(email_attachment_v2_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


