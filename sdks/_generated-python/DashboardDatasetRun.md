# DashboardDatasetRun

How one dataset ran when an edit or a publish was checked.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dataset_id** | **str** |  | 
**status** | [**DashboardDatasetStatus**](DashboardDatasetStatus.md) |  | 
**message** | **str** |  | 
**columns** | **List[str]** |  | 
**row_count** | **int** |  | 
**truncated** | **bool** |  | 

## Example

```python
from ksapi.models.dashboard_dataset_run import DashboardDatasetRun

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardDatasetRun from a JSON string
dashboard_dataset_run_instance = DashboardDatasetRun.from_json(json)
# print the JSON string representation of the object
print(DashboardDatasetRun.to_json())

# convert the object into a dict
dashboard_dataset_run_dict = dashboard_dataset_run_instance.to_dict()
# create an instance of DashboardDatasetRun from a dict
dashboard_dataset_run_from_dict = DashboardDatasetRun.from_dict(dashboard_dataset_run_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


