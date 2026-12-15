# DashboardPlaceholderView

A titled tile the agent has laid out but not yet filled. Drafts only.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] [default to 'placeholder']

## Example

```python
from ksapi.models.dashboard_placeholder_view import DashboardPlaceholderView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardPlaceholderView from a JSON string
dashboard_placeholder_view_instance = DashboardPlaceholderView.from_json(json)
# print the JSON string representation of the object
print(DashboardPlaceholderView.to_json())

# convert the object into a dict
dashboard_placeholder_view_dict = dashboard_placeholder_view_instance.to_dict()
# create an instance of DashboardPlaceholderView from a dict
dashboard_placeholder_view_from_dict = DashboardPlaceholderView.from_dict(dashboard_placeholder_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


