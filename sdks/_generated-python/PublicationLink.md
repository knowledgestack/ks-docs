# PublicationLink

A run output and the copy published from it, seen from one side.  On a copy (``published_from``) the other side is its run output; on an output (``published_to``) it is the live copy. Either side stays editable, so each flag says whether that side moved on after publishing. Edits to the chunks of an existing version do not count.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**published_at** | **datetime** | When the copy was published | 
**document_id** | **UUID** | The other side&#39;s document id; null when the caller cannot read it or it is trashed | 
**materialized_path** | **str** | The other side&#39;s current path; null when document_id is | 
**workflow_run_id** | **UUID** | The run that produced the output; null when the caller cannot read the output | 
**workflow_run_name** | **str** | The run&#39;s name; null when workflow_run_id is | 
**workflow_definition_id** | **UUID** | The workflow the run belongs to; null when the caller cannot read the output or the workflow | 
**workflow_definition_name** | **str** | The workflow&#39;s name; null when workflow_definition_id is | 
**copy_edited** | **bool** | Whether the copy&#39;s active version is a later version than the one published; null when the caller cannot read the copy | 

## Example

```python
from ksapi.models.publication_link import PublicationLink

# TODO update the JSON string below
json = "{}"
# create an instance of PublicationLink from a JSON string
publication_link_instance = PublicationLink.from_json(json)
# print the JSON string representation of the object
print(PublicationLink.to_json())

# convert the object into a dict
publication_link_dict = publication_link_instance.to_dict()
# create an instance of PublicationLink from a dict
publication_link_from_dict = PublicationLink.from_dict(publication_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


