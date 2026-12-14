# PublishOutputRequest

Body for ``POST /v1/workflow-runs/{run_id}/outputs/{document_id}/publish``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**folder_id** | **UUID** | Folder id (PDO id) to publish the copy into. Needs write access, the Shared and Private roots qualify; refused inside a workflow run, under an approved item, or in another system-managed folder (422), and in a skill or memory tree (409 &#x60;&#x60;managed_path&#x60;&#x60;). | 

## Example

```python
from ksapi.models.publish_output_request import PublishOutputRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PublishOutputRequest from a JSON string
publish_output_request_instance = PublishOutputRequest.from_json(json)
# print the JSON string representation of the object
print(PublishOutputRequest.to_json())

# convert the object into a dict
publish_output_request_dict = publish_output_request_instance.to_dict()
# create an instance of PublishOutputRequest from a dict
publish_output_request_from_dict = PublishOutputRequest.from_dict(publish_output_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


