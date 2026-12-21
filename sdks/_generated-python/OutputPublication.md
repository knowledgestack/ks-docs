# OutputPublication

Where a run output was published, or why its automatic publish failed.  ``published_document_id`` and ``published_path_part_id`` are null when no live copy exists, or the caller cannot read it; ``failure_code`` is set after the plan refused a publish or an automatic publish failed, and is cleared by the next successful one. A refusal is only returned to the caller, not stored, once the output was published (its copy live, or taken down, moved to the trash or purged since) or while this publication holds a failure other than a plan refusal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_document_id** | **UUID** | The run output&#39;s document id | 
**published_document_id** | **UUID** | The copy&#39;s document id | 
**published_path_part_id** | **UUID** | The copy&#39;s path part id | 
**published_materialized_path** | **str** | The copy&#39;s full path, its name included; null as its ids are | 
**failure_code** | [**PublishFailureCode**](PublishFailureCode.md) |  | [optional] 

## Example

```python
from ksapi.models.output_publication import OutputPublication

# TODO update the JSON string below
json = "{}"
# create an instance of OutputPublication from a JSON string
output_publication_instance = OutputPublication.from_json(json)
# print the JSON string representation of the object
print(OutputPublication.to_json())

# convert the object into a dict
output_publication_dict = output_publication_instance.to_dict()
# create an instance of OutputPublication from a dict
output_publication_from_dict = OutputPublication.from_dict(output_publication_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


