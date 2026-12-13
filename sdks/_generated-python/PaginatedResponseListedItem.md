# PaginatedResponseListedItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[ListedItem]**](ListedItem.md) | List of items | 
**total** | **int** | Total number of items | 
**limit** | **int** | Number of items per page | 
**offset** | **int** | Number of items to skip | 

## Example

```python
from ksapi.models.paginated_response_listed_item import PaginatedResponseListedItem

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResponseListedItem from a JSON string
paginated_response_listed_item_instance = PaginatedResponseListedItem.from_json(json)
# print the JSON string representation of the object
print(PaginatedResponseListedItem.to_json())

# convert the object into a dict
paginated_response_listed_item_dict = paginated_response_listed_item_instance.to_dict()
# create an instance of PaginatedResponseListedItem from a dict
paginated_response_listed_item_from_dict = PaginatedResponseListedItem.from_dict(paginated_response_listed_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


