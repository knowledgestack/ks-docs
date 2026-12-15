# DashboardSetMeta


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**description** | **str** |  | [optional] 
**style** | **str** |  | [optional] 
**palette** | **List[str]** | Omit to keep the colours; an empty list clears them | [optional] 

## Example

```python
from ksapi.models.dashboard_set_meta import DashboardSetMeta

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardSetMeta from a JSON string
dashboard_set_meta_instance = DashboardSetMeta.from_json(json)
# print the JSON string representation of the object
print(DashboardSetMeta.to_json())

# convert the object into a dict
dashboard_set_meta_dict = dashboard_set_meta_instance.to_dict()
# create an instance of DashboardSetMeta from a dict
dashboard_set_meta_from_dict = DashboardSetMeta.from_dict(dashboard_set_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


