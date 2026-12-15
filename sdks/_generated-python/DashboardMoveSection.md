# DashboardMoveSection

Move section ``section``, with its heading, text and tiles, to index ``to``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**section** | **int** |  | 
**to** | **int** |  | 

## Example

```python
from ksapi.models.dashboard_move_section import DashboardMoveSection

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardMoveSection from a JSON string
dashboard_move_section_instance = DashboardMoveSection.from_json(json)
# print the JSON string representation of the object
print(DashboardMoveSection.to_json())

# convert the object into a dict
dashboard_move_section_dict = dashboard_move_section_instance.to_dict()
# create an instance of DashboardMoveSection from a dict
dashboard_move_section_from_dict = DashboardMoveSection.from_dict(dashboard_move_section_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


