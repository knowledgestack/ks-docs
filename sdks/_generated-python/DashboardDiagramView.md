# DashboardDiagramView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'diagram']
**mermaid** | **str** |  | 

## Example

```python
from ksapi.models.dashboard_diagram_view import DashboardDiagramView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardDiagramView from a JSON string
dashboard_diagram_view_instance = DashboardDiagramView.from_json(json)
# print the JSON string representation of the object
print(DashboardDiagramView.to_json())

# convert the object into a dict
dashboard_diagram_view_dict = dashboard_diagram_view_instance.to_dict()
# create an instance of DashboardDiagramView from a dict
dashboard_diagram_view_from_dict = DashboardDiagramView.from_dict(dashboard_diagram_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


