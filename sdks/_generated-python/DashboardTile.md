# DashboardTile


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**dataset_id** | **str** |  | [optional] 
**view** | [**DashboardView**](DashboardView.md) |  | 

## Example

```python
from ksapi.models.dashboard_tile import DashboardTile

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardTile from a JSON string
dashboard_tile_instance = DashboardTile.from_json(json)
# print the JSON string representation of the object
print(DashboardTile.to_json())

# convert the object into a dict
dashboard_tile_dict = dashboard_tile_instance.to_dict()
# create an instance of DashboardTile from a dict
dashboard_tile_from_dict = DashboardTile.from_dict(dashboard_tile_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


