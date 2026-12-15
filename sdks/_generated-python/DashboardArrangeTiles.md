# DashboardArrangeTiles

Lay out section ``section`` from tile ids in reading order.  The tiles named come first, in the order given, then the section's other tiles in their present order. Each tile takes the next place in its row and starts a new row, below the tallest tile of the last one, when it does not fit the 12 columns. A tile keeps its size unless ``w`` or ``h`` is given; one never placed takes its view's usual size. A tile named from another section moves here. The next index creates a section, and ``heading`` and ``text``, when given, replace the section's own. With no items the section is packed again as it is, which closes the gaps a removed tile left.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**section** | **int** |  | 
**heading** | **str** |  | [optional] 
**text** | **str** |  | [optional] 
**items** | [**List[DashboardTileSize]**](DashboardTileSize.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_arrange_tiles import DashboardArrangeTiles

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardArrangeTiles from a JSON string
dashboard_arrange_tiles_instance = DashboardArrangeTiles.from_json(json)
# print the JSON string representation of the object
print(DashboardArrangeTiles.to_json())

# convert the object into a dict
dashboard_arrange_tiles_dict = dashboard_arrange_tiles_instance.to_dict()
# create an instance of DashboardArrangeTiles from a dict
dashboard_arrange_tiles_from_dict = DashboardArrangeTiles.from_dict(dashboard_arrange_tiles_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


