# TenantPlanResponse

The plan in force for a tenant, what it grants, and who sets it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**plan_id** | **UUID** | The current plan (a plan_definition id). | 
**plan_name** | **str** | The current plan&#39;s name. | 
**entitlements** | [**List[PlanEntitlementResponse]**](PlanEntitlementResponse.md) | What the plan grants, public or private; a key it does not grant is absent. | 
**features_not_included** | [**List[EntitlementDefinitionResponse]**](EntitlementDefinitionResponse.md) | The features (toggles) the plan does not grant, by key, so a user can see what to ask an operator for. | 
**num_seats** | **int** | Seats held under the plan in force, one once a lapsed plan&#39;s grace ran out: the most active members, and the multiplier of seat-scaled allowances. Bounded by the plan&#39;s seat limit when bought; at most 10000. | 
**valid_from** | **datetime** | When the current plan&#39;s window began. | 
**valid_until** | **datetime** | When the current plan&#39;s window ends. | 
**next_plan_id** | **UUID** | The plan that takes over after &#x60;valid_until&#x60;: the same plan when nothing changes, another for a scheduled change (in force once its period is billed), free when the subscription or trial ends. | [optional] 
**next_plan_name** | **str** | The next plan&#39;s name. | [optional] 
**billed** | **bool** | True when a billing subscription sets this plan: change it with the provider, not here. | 

## Example

```python
from ksapi.models.tenant_plan_response import TenantPlanResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TenantPlanResponse from a JSON string
tenant_plan_response_instance = TenantPlanResponse.from_json(json)
# print the JSON string representation of the object
print(TenantPlanResponse.to_json())

# convert the object into a dict
tenant_plan_response_dict = tenant_plan_response_instance.to_dict()
# create an instance of TenantPlanResponse from a dict
tenant_plan_response_from_dict = TenantPlanResponse.from_dict(tenant_plan_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


