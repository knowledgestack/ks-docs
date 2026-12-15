# DashboardTextView

Markdown with ``{{dataset.column}}`` bindings read from row ``row``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'text']
**markdown** | **str** |  | 
**row** | **int** |  | [optional] [default to 0]

## Example

```python
from ksapi.models.dashboard_text_view import DashboardTextView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardTextView from a JSON string
dashboard_text_view_instance = DashboardTextView.from_json(json)
# print the JSON string representation of the object
print(DashboardTextView.to_json())

# convert the object into a dict
dashboard_text_view_dict = dashboard_text_view_instance.to_dict()
# create an instance of DashboardTextView from a dict
dashboard_text_view_from_dict = DashboardTextView.from_dict(dashboard_text_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


