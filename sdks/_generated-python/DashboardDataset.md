# DashboardDataset

One saved read-only query. ``params`` lists the filters it reads.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**data_source_id** | **UUID** |  | 
**sql** | **str** |  | 
**params** | **List[str]** |  | [optional] 
**row_limit** | **int** |  | [optional] [default to 2000]

## Example

```python
from ksapi.models.dashboard_dataset import DashboardDataset

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardDataset from a JSON string
dashboard_dataset_instance = DashboardDataset.from_json(json)
# print the JSON string representation of the object
print(DashboardDataset.to_json())

# convert the object into a dict
dashboard_dataset_dict = dashboard_dataset_instance.to_dict()
# create an instance of DashboardDataset from a dict
dashboard_dataset_from_dict = DashboardDataset.from_dict(dashboard_dataset_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


