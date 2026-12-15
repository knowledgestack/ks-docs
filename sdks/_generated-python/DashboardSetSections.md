# DashboardSetSections

Replace the whole layout.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**sections** | [**List[DashboardSection]**](DashboardSection.md) |  | 

## Example

```python
from ksapi.models.dashboard_set_sections import DashboardSetSections

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardSetSections from a JSON string
dashboard_set_sections_instance = DashboardSetSections.from_json(json)
# print the JSON string representation of the object
print(DashboardSetSections.to_json())

# convert the object into a dict
dashboard_set_sections_dict = dashboard_set_sections_instance.to_dict()
# create an instance of DashboardSetSections from a dict
dashboard_set_sections_from_dict = DashboardSetSections.from_dict(dashboard_set_sections_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


