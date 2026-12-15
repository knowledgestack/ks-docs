# LocalizedTextResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**en** | **str** | English text | 
**zh** | **str** | Simplified Chinese text | 

## Example

```python
from ksapi.models.localized_text_response import LocalizedTextResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LocalizedTextResponse from a JSON string
localized_text_response_instance = LocalizedTextResponse.from_json(json)
# print the JSON string representation of the object
print(LocalizedTextResponse.to_json())

# convert the object into a dict
localized_text_response_dict = localized_text_response_instance.to_dict()
# create an instance of LocalizedTextResponse from a dict
localized_text_response_from_dict = LocalizedTextResponse.from_dict(localized_text_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


