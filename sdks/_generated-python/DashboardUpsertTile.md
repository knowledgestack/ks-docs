# DashboardUpsertTile


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**id** | **str** |  | 
**tile** | [**DashboardTile**](DashboardTile.md) |  | 

## Example

```python
from ksapi.models.dashboard_upsert_tile import DashboardUpsertTile

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardUpsertTile from a JSON string
dashboard_upsert_tile_instance = DashboardUpsertTile.from_json(json)
# print the JSON string representation of the object
print(DashboardUpsertTile.to_json())

# convert the object into a dict
dashboard_upsert_tile_dict = dashboard_upsert_tile_instance.to_dict()
# create an instance of DashboardUpsertTile from a dict
dashboard_upsert_tile_from_dict = DashboardUpsertTile.from_dict(dashboard_upsert_tile_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


