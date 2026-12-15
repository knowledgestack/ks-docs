# DashboardOperation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**description** | **str** |  | [optional] 
**style** | **str** |  | [optional] 
**palette** | **List[str]** | Omit to keep the colours; an empty list clears them | [optional] 
**filter** | [**DashboardFilter**](DashboardFilter.md) |  | 
**id** | **str** |  | 
**dataset** | [**DashboardDataset**](DashboardDataset.md) |  | 
**tile** | [**DashboardTile**](DashboardTile.md) |  | 
**section** | **int** |  | 
**heading** | **str** |  | [optional] 
**text** | **str** |  | [optional] 
**items** | [**List[DashboardTileSize]**](DashboardTileSize.md) |  | 
**sections** | [**List[DashboardSection]**](DashboardSection.md) |  | 
**to** | **int** |  | 

## Example

```python
from ksapi.models.dashboard_operation import DashboardOperation

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardOperation from a JSON string
dashboard_operation_instance = DashboardOperation.from_json(json)
# print the JSON string representation of the object
print(DashboardOperation.to_json())

# convert the object into a dict
dashboard_operation_dict = dashboard_operation_instance.to_dict()
# create an instance of DashboardOperation from a dict
dashboard_operation_from_dict = DashboardOperation.from_dict(dashboard_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


