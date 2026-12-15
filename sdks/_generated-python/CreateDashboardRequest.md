# CreateDashboardRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**parent_path_part_id** | **UUID** | The folder to create it in | 
**description** | **str** |  | [optional] [default to '']

## Example

```python
from ksapi.models.create_dashboard_request import CreateDashboardRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateDashboardRequest from a JSON string
create_dashboard_request_instance = CreateDashboardRequest.from_json(json)
# print the JSON string representation of the object
print(CreateDashboardRequest.to_json())

# convert the object into a dict
create_dashboard_request_dict = create_dashboard_request_instance.to_dict()
# create an instance of CreateDashboardRequest from a dict
create_dashboard_request_from_dict = CreateDashboardRequest.from_dict(create_dashboard_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


