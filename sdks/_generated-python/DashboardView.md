# DashboardView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'placeholder']
**value** | **str** |  | 
**comparison** | **str** |  | [optional] 
**format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 
**x** | **str** |  | 
**y** | **List[str]** |  | 
**series** | **str** |  | [optional] 
**stacked** | **bool** |  | [optional] [default to False]
**horizontal** | **bool** |  | [optional] [default to False]
**bars** | **List[str]** |  | 
**lines** | **List[str]** |  | 
**line_format** | [**DashboardValueFormat**](DashboardValueFormat.md) |  | [optional] 
**category** | **str** |  | 
**donut** | **bool** |  | [optional] [default to False]
**size** | **str** |  | [optional] 
**stage** | **str** |  | 
**min** | **float** |  | [optional] [default to 0]
**max** | **float** |  | [optional] [default to 100]
**axis** | **str** |  | 
**columns** | [**List[DashboardTableColumn]**](DashboardTableColumn.md) |  | 
**sort** | [**DashboardTableSort**](DashboardTableSort.md) |  | [optional] 
**markdown** | **str** |  | 
**row** | **int** |  | [optional] [default to 0]
**mermaid** | **str** |  | 

## Example

```python
from ksapi.models.dashboard_view import DashboardView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardView from a JSON string
dashboard_view_instance = DashboardView.from_json(json)
# print the JSON string representation of the object
print(DashboardView.to_json())

# convert the object into a dict
dashboard_view_dict = dashboard_view_instance.to_dict()
# create an instance of DashboardView from a dict
dashboard_view_from_dict = DashboardView.from_dict(dashboard_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


