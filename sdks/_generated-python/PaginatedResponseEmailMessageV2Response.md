# PaginatedResponseEmailMessageV2Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[EmailMessageV2Response]**](EmailMessageV2Response.md) | List of items | 
**total** | **int** | Total number of items | 
**limit** | **int** | Number of items per page | 
**offset** | **int** | Number of items to skip | 

## Example

```python
from ksapi.models.paginated_response_email_message_v2_response import PaginatedResponseEmailMessageV2Response

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResponseEmailMessageV2Response from a JSON string
paginated_response_email_message_v2_response_instance = PaginatedResponseEmailMessageV2Response.from_json(json)
# print the JSON string representation of the object
print(PaginatedResponseEmailMessageV2Response.to_json())

# convert the object into a dict
paginated_response_email_message_v2_response_dict = paginated_response_email_message_v2_response_instance.to_dict()
# create an instance of PaginatedResponseEmailMessageV2Response from a dict
paginated_response_email_message_v2_response_from_dict = PaginatedResponseEmailMessageV2Response.from_dict(paginated_response_email_message_v2_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


