# DashboardUpsertDataset


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **str** |  | 
**dataset** | [**DashboardDataset**](DashboardDataset.md) |  | 

## Example

```python
from ksapi.models.dashboard_upsert_dataset import DashboardUpsertDataset

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardUpsertDataset from a JSON string
dashboard_upsert_dataset_instance = DashboardUpsertDataset.from_json(json)
# print the JSON string representation of the object
print(DashboardUpsertDataset.to_json())

# convert the object into a dict
dashboard_upsert_dataset_dict = dashboard_upsert_dataset_instance.to_dict()
# create an instance of DashboardUpsertDataset from a dict
dashboard_upsert_dataset_from_dict = DashboardUpsertDataset.from_dict(dashboard_upsert_dataset_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


