# DashboardChangedIds

What differs between two specs, for the viewer to refresh.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tiles** | **List[str]** |  | 
**datasets** | **List[str]** |  | 
**filters** | **List[str]** |  | 
**layout** | **bool** |  | 
**meta** | **bool** |  | 

## Example

```python
from ksapi.models.dashboard_changed_ids import DashboardChangedIds

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardChangedIds from a JSON string
dashboard_changed_ids_instance = DashboardChangedIds.from_json(json)
# print the JSON string representation of the object
print(DashboardChangedIds.to_json())

# convert the object into a dict
dashboard_changed_ids_dict = dashboard_changed_ids_instance.to_dict()
# create an instance of DashboardChangedIds from a dict
dashboard_changed_ids_from_dict = DashboardChangedIds.from_dict(dashboard_changed_ids_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


