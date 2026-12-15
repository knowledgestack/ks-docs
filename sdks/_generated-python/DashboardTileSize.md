# DashboardTileSize

A tile to arrange, in order; a size given here replaces the tile's own.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tile_id** | **str** |  | 
**w** | **int** |  | [optional] 
**h** | **int** |  | [optional] 

## Example

```python
from ksapi.models.dashboard_tile_size import DashboardTileSize

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardTileSize from a JSON string
dashboard_tile_size_instance = DashboardTileSize.from_json(json)
# print the JSON string representation of the object
print(DashboardTileSize.to_json())

# convert the object into a dict
dashboard_tile_size_dict = dashboard_tile_size_instance.to_dict()
# create an instance of DashboardTileSize from a dict
dashboard_tile_size_from_dict = DashboardTileSize.from_dict(dashboard_tile_size_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


