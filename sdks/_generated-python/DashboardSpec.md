# DashboardSpec


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schema_version** | **int** |  | [optional] [default to 1]
**kind** | **str** |  | [optional] [default to 'dashboard']
**description** | **str** |  | [optional] [default to '']
**style** | **str** |  | [optional] [default to 'ks-default']
**palette** | **List[str]** | Series colours from a style guide, in the order series take them; empty for the viewer&#39;s own colours | [optional] 
**filters** | [**List[DashboardFilter]**](DashboardFilter.md) |  | [optional] 
**datasets** | [**List[DashboardDataset]**](DashboardDataset.md) |  | [optional] 
**tiles** | [**Dict[str, DashboardTile]**](DashboardTile.md) | Tiles by id | [optional] 
**layout** | [**DashboardLayout**](DashboardLayout.md) |  | [optional] 

## Example

```python
from ksapi.models.dashboard_spec import DashboardSpec

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardSpec from a JSON string
dashboard_spec_instance = DashboardSpec.from_json(json)
# print the JSON string representation of the object
print(DashboardSpec.to_json())

# convert the object into a dict
dashboard_spec_dict = dashboard_spec_instance.to_dict()
# create an instance of DashboardSpec from a dict
dashboard_spec_from_dict = DashboardSpec.from_dict(dashboard_spec_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


