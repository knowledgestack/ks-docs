# PublishedCopies

The live published copies a permanent delete would cut loose from their runs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**copies** | [**List[PublishedCopy]**](PublishedCopy.md) | The copies the caller can open, at most 50. | 
**total** | **int** | Every live copy, including those not listed. | 
**unreadable** | **int** | Copies in folders the caller cannot open: counted, never named. | 

## Example

```python
from ksapi.models.published_copies import PublishedCopies

# TODO update the JSON string below
json = "{}"
# create an instance of PublishedCopies from a JSON string
published_copies_instance = PublishedCopies.from_json(json)
# print the JSON string representation of the object
print(PublishedCopies.to_json())

# convert the object into a dict
published_copies_dict = published_copies_instance.to_dict()
# create an instance of PublishedCopies from a dict
published_copies_from_dict = PublishedCopies.from_dict(published_copies_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


