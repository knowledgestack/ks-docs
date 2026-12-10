# MailIngestionState

What became of a mail body's embedding.  A mail row commits before a full pipeline run exists: it has no document version above it and no pipeline stages, so this records only the embedding hand-off rather than the shared pipeline state a document version carries.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**embed_state** | [**MailEmbedState**](MailEmbedState.md) |  | [optional] 
**embed_error** | **str** |  | [optional] 

## Example

```python
from ksapi.models.mail_ingestion_state import MailIngestionState

# TODO update the JSON string below
json = "{}"
# create an instance of MailIngestionState from a JSON string
mail_ingestion_state_instance = MailIngestionState.from_json(json)
# print the JSON string representation of the object
print(MailIngestionState.to_json())

# convert the object into a dict
mail_ingestion_state_dict = mail_ingestion_state_instance.to_dict()
# create an instance of MailIngestionState from a dict
mail_ingestion_state_from_dict = MailIngestionState.from_dict(mail_ingestion_state_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


