# DashboardUpsertFilter


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**filter** | [**DashboardFilter**](DashboardFilter.md) |  | 

## Example

```python
from ksapi.models.dashboard_upsert_filter import DashboardUpsertFilter

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardUpsertFilter from a JSON string
dashboard_upsert_filter_instance = DashboardUpsertFilter.from_json(json)
# print the JSON string representation of the object
print(DashboardUpsertFilter.to_json())

# convert the object into a dict
dashboard_upsert_filter_dict = dashboard_upsert_filter_instance.to_dict()
# create an instance of DashboardUpsertFilter from a dict
dashboard_upsert_filter_from_dict = DashboardUpsertFilter.from_dict(dashboard_upsert_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


