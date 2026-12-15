# DashboardRangeValue

A date or number range; a missing end is open.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **object** | An ISO date or a number; omitted or null leaves the range open | [optional] 
**end** | **object** | An ISO date or a number; omitted or null leaves the range open | [optional] 

## Example

```python
from ksapi.models.dashboard_range_value import DashboardRangeValue

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardRangeValue from a JSON string
dashboard_range_value_instance = DashboardRangeValue.from_json(json)
# print the JSON string representation of the object
print(DashboardRangeValue.to_json())

# convert the object into a dict
dashboard_range_value_dict = dashboard_range_value_instance.to_dict()
# create an instance of DashboardRangeValue from a dict
dashboard_range_value_from_dict = DashboardRangeValue.from_dict(dashboard_range_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


