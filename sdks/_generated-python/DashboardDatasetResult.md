# DashboardDatasetResult

One dataset's rows, or why there are none.  A dataset that did not run is reported here, with status other than ``ok``, and never fails the request or the other datasets.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**DashboardDatasetStatus**](DashboardDatasetStatus.md) |  | 
**message** | **str** | Empty when status is &#39;ok&#39;; otherwise what went wrong, to show | 
**columns** | **List[str]** | Column names in row order; empty unless status is &#39;ok&#39; | 
**rows** | **List[List[object]]** | One list of cells per row; empty unless status is &#39;ok&#39; | 
**truncated** | **bool** | True when the dataset returned more rows than its row_limit | 

## Example

```python
from ksapi.models.dashboard_dataset_result import DashboardDatasetResult

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardDatasetResult from a JSON string
dashboard_dataset_result_instance = DashboardDatasetResult.from_json(json)
# print the JSON string representation of the object
print(DashboardDatasetResult.to_json())

# convert the object into a dict
dashboard_dataset_result_dict = dashboard_dataset_result_instance.to_dict()
# create an instance of DashboardDatasetResult from a dict
dashboard_dataset_result_from_dict = DashboardDatasetResult.from_dict(dashboard_dataset_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


