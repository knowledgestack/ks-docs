# DashboardRemoveSection

Remove an empty section; arrange its tiles elsewhere or remove them first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**section** | **int** |  | 

## Example

```python
from ksapi.models.dashboard_remove_section import DashboardRemoveSection

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardRemoveSection from a JSON string
dashboard_remove_section_instance = DashboardRemoveSection.from_json(json)
# print the JSON string representation of the object
print(DashboardRemoveSection.to_json())

# convert the object into a dict
dashboard_remove_section_dict = dashboard_remove_section_instance.to_dict()
# create an instance of DashboardRemoveSection from a dict
dashboard_remove_section_from_dict = DashboardRemoveSection.from_dict(dashboard_remove_section_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


