# DashboardPlacement


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tile_id** | **str** |  | 
**x** | **int** |  | 
**y** | **int** |  | 
**w** | **int** |  | 
**h** | **int** |  | 

## Example

```python
from ksapi.models.dashboard_placement import DashboardPlacement

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardPlacement from a JSON string
dashboard_placement_instance = DashboardPlacement.from_json(json)
# print the JSON string representation of the object
print(DashboardPlacement.to_json())

# convert the object into a dict
dashboard_placement_dict = dashboard_placement_instance.to_dict()
# create an instance of DashboardPlacement from a dict
dashboard_placement_from_dict = DashboardPlacement.from_dict(dashboard_placement_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


