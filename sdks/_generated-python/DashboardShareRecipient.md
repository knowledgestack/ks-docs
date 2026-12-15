# DashboardShareRecipient


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **UUID** |  | 
**can_read_dashboard** | **bool** | Whether this person can already open the dashboard | 
**unreadable_tables** | [**List[DashboardUnreadableTable]**](DashboardUnreadableTable.md) | Tables behind the dashboard this person could not query, apart from those in missing_tables; empty when they can query them all | 

## Example

```python
from ksapi.models.dashboard_share_recipient import DashboardShareRecipient

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardShareRecipient from a JSON string
dashboard_share_recipient_instance = DashboardShareRecipient.from_json(json)
# print the JSON string representation of the object
print(DashboardShareRecipient.to_json())

# convert the object into a dict
dashboard_share_recipient_dict = dashboard_share_recipient_instance.to_dict()
# create an instance of DashboardShareRecipient from a dict
dashboard_share_recipient_from_dict = DashboardShareRecipient.from_dict(dashboard_share_recipient_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


