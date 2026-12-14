# PublishedCopy

A live published copy of a run output that a permanent delete would cut loose.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_id** | **UUID** | The copy&#39;s document. | 
**name** | **str** | The copy&#39;s name. | 
**folder_path** | **str** | The path of the folder holding the copy. | 
**output_name** | **str** | The run output it was published from. | 

## Example

```python
from ksapi.models.published_copy import PublishedCopy

# TODO update the JSON string below
json = "{}"
# create an instance of PublishedCopy from a JSON string
published_copy_instance = PublishedCopy.from_json(json)
# print the JSON string representation of the object
print(PublishedCopy.to_json())

# convert the object into a dict
published_copy_dict = published_copy_instance.to_dict()
# create an instance of PublishedCopy from a dict
published_copy_from_dict = PublishedCopy.from_dict(published_copy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


