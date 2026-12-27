# DocumentApproval

The last approval transition on a document.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**PathPartApprovalDecision**](PathPartApprovalDecision.md) |  | 
**reviewer** | [**UserInfo**](UserInfo.md) | Who made the transition: the reviewer when &#x60;&#x60;status&#x60;&#x60; is &#x60;&#x60;approved&#x60;&#x60; or &#x60;&#x60;rejected&#x60;&#x60;; null when not recorded | 
**reviewed_at** | **datetime** | When the transition was made; null when not recorded | 

## Example

```python
from ksapi.models.document_approval import DocumentApproval

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentApproval from a JSON string
document_approval_instance = DocumentApproval.from_json(json)
# print the JSON string representation of the object
print(DocumentApproval.to_json())

# convert the object into a dict
document_approval_dict = document_approval_instance.to_dict()
# create an instance of DocumentApproval from a dict
document_approval_from_dict = DocumentApproval.from_dict(document_approval_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


