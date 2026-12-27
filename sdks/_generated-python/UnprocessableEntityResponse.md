# UnprocessableEntityResponse

A 422 body. 'detail' is a list of field errors when the request fails schema validation, and a sentence when the service refuses a request that parsed; 'code' is 'unprocessable_entity' for both.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**detail** | **str** | Human-readable explanation of the error. | 
**code** | **str** | Stable, machine-readable error code from a closed set. Branch on this instead of parsing &#39;detail&#39;. &#39;quota_exceeded&#39;/&#39;too_many_requests&#39; carry a Retry-After header (&#39;quota_exceeded&#39; none when it never resets: seats, a one-time allowance); &#39;service_unavailable&#39; is retryable. | 
**request_id** | **str** | Correlates to the x-request-id response header; quote it to support. | [optional] 
**entitlement** | [**EntitlementError**](EntitlementError.md) | Set on &#39;quota_exceeded&#39; and &#39;feature_not_available&#39;: which entitlement refused the request and what grants more of it. | [optional] 
**seats** | [**SeatsError**](SeatsError.md) | Set on &#39;members_exceed_seats&#39; and &#39;seats_above_plan_limit&#39;: the seats asked for and what refused them. | [optional] 
**scheduled_change** | [**ScheduledChange**](ScheduledChange.md) | Set on &#39;subscription_change_scheduled&#39;: the change it waits for. | [optional] 
**sealed_by** | [**SealedBy**](SealedBy.md) | Set on &#39;sealed&#39;: the approved item to unapprove first, or the published run output to unpublish. Absent when the sealing folder is one the caller cannot open. | [optional] 
**published_copies** | [**PublishedCopies**](PublishedCopies.md) | Set on &#39;has_published_copy&#39;: the live published copies the permanent delete would cut loose. Send the request again with published_copies&#x3D;keep or delete. | [optional] 
**current_version_id** | **UUID** | Set on &#39;approval_version_mismatch&#39;: the document&#39;s active version now. Review it and decide again, naming it. | [optional] 
**outputs_digest** | **str** | Set on &#39;approval_outputs_changed&#39;: the digest of the run&#39;s outputs now. Review them and approve again, naming it. | [optional] 
**draft_conflict** | [**DraftConflict**](DraftConflict.md) | Set on &#39;conflict&#39; from a dashboard draft route when the draft itself refused: why, and the revisions on a stale one. | [optional] 

## Example

```python
from ksapi.models.unprocessable_entity_response import UnprocessableEntityResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UnprocessableEntityResponse from a JSON string
unprocessable_entity_response_instance = UnprocessableEntityResponse.from_json(json)
# print the JSON string representation of the object
print(UnprocessableEntityResponse.to_json())

# convert the object into a dict
unprocessable_entity_response_dict = unprocessable_entity_response_instance.to_dict()
# create an instance of UnprocessableEntityResponse from a dict
unprocessable_entity_response_from_dict = UnprocessableEntityResponse.from_dict(unprocessable_entity_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


