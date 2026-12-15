# DashboardPlaceTiles

Put tiles in section ``section`` (the next index creates it).  A tile placed here leaves wherever it was. ``heading`` and ``text``, when given, replace the section's own.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**section** | **int** |  | 
**heading** | **str** |  | [optional] 
**text** | **str** |  | [optional] 
**items** | [**List[DashboardPlacement]**](DashboardPlacement.md) |  | 

## Example

```python
from ksapi.models.dashboard_place_tiles import DashboardPlaceTiles

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardPlaceTiles from a JSON string
dashboard_place_tiles_instance = DashboardPlaceTiles.from_json(json)
# print the JSON string representation of the object
print(DashboardPlaceTiles.to_json())

# convert the object into a dict
dashboard_place_tiles_dict = dashboard_place_tiles_instance.to_dict()
# create an instance of DashboardPlaceTiles from a dict
dashboard_place_tiles_from_dict = DashboardPlaceTiles.from_dict(dashboard_place_tiles_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


