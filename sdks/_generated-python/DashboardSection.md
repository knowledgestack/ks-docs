# DashboardSection

A heading and narrative text, then tiles on a 12-column grid.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**heading** | **str** |  | [optional] [default to '']
**text** | **str** |  | [optional] [default to '']
**items** | [**List[DashboardPlacement]**](DashboardPlacement.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_section import DashboardSection

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardSection from a JSON string
dashboard_section_instance = DashboardSection.from_json(json)
# print the JSON string representation of the object
print(DashboardSection.to_json())

# convert the object into a dict
dashboard_section_dict = dashboard_section_instance.to_dict()
# create an instance of DashboardSection from a dict
dashboard_section_from_dict = DashboardSection.from_dict(dashboard_section_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


