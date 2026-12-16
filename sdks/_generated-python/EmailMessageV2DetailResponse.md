# EmailMessageV2DetailResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**part_type** | **str** | Path part type | [optional] [default to 'EMAIL_MESSAGE_V2']
**id** | **UUID** |  | 
**path_part_id** | **UUID** |  | 
**parent_path_part_id** | **UUID** |  | 
**materialized_path** | **str** |  | 
**tenant_id** | **UUID** |  | 
**name** | **str** | PathPart name — this PDO&#39;s own UUID, shared by every folder-listing variant. Render &#x60;&#x60;title&#x60;&#x60; instead; the name exists so path-based callers can treat the listing union uniformly. | 
**external_message_id** | **str** |  | 
**external_source_folder** | **str** |  | 
**sent_at** | **datetime** |  | 
**received_at** | **datetime** |  | 
**preview** | **str** | The opening of this mail&#39;s own words, as one line with the markup taken out — for a row in a list, so a list does not need a body fetch per row. Null for a mail stored without a body | [optional] 
**ingestion_state** | [**MailIngestionState**](MailIngestionState.md) | The body&#39;s ingestion pipeline state (read-only). | [optional] [readonly] 
**title** | **str** |  | 
**sender** | **str** |  | 
**recipients** | **List[str]** |  | 
**cc_recipients** | **List[str]** |  | 
**bcc_recipients** | **List[str]** |  | 
**attachments** | [**List[EmailAttachmentV2Response]**](EmailAttachmentV2Response.md) | The files under this mail, when the caller asked for them. A listing without &#x60;&#x60;include_attachments&#x60;&#x60; carries an empty list; the paperclip is whether this list is empty. | [optional] 
**owner** | [**UserInfo**](UserInfo.md) |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**pinned_at** | **datetime** | When the caller pinned this item; null when they have not. Set by the folder listings (contents, search, /folders), the chat list, /pins and each item&#39;s own GET; null on the per-type listings and on mutation responses | [optional] 
**content** | **str** | This message&#39;s own words as text, without the conversation it quotes. This is also what retrieval reads. Empty for a mail stored without a body at all. | 

## Example

```python
from ksapi.models.email_message_v2_detail_response import EmailMessageV2DetailResponse

# TODO update the JSON string below
json = "{}"
# create an instance of EmailMessageV2DetailResponse from a JSON string
email_message_v2_detail_response_instance = EmailMessageV2DetailResponse.from_json(json)
# print the JSON string representation of the object
print(EmailMessageV2DetailResponse.to_json())

# convert the object into a dict
email_message_v2_detail_response_dict = email_message_v2_detail_response_instance.to_dict()
# create an instance of EmailMessageV2DetailResponse from a dict
email_message_v2_detail_response_from_dict = EmailMessageV2DetailResponse.from_dict(email_message_v2_detail_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


