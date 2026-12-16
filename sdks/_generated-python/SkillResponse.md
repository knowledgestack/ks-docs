# SkillResponse

Skill response; ``part_type`` is the folder-listing discriminator.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**part_type** | **str** | Path part type | [optional] [default to 'SKILL']
**id** | **UUID** |  | 
**path_part_id** | **UUID** | SKILL path_part of this skill | 
**parent_path_part_id** | **UUID** | FOLDER path_part of the containing folder | 
**materialized_path** | **str** | Full materialized path from root | 
**tenant_id** | **UUID** |  | 
**name** | **str** |  | 
**description** | **str** | One-line &#39;use when…&#39; routing signal, from the SKILL.md frontmatter. | 
**skill_md** | **str** | Full SKILL.md content; populated on the detail read and on mutation responses, null on list. | [optional] 
**file_paths** | **List[str]** | Bundle file paths relative to the skill root (SKILL.md excluded); populated on the detail read and on mutation responses, empty on list. | [optional] 
**files** | [**List[SkillFile]**](SkillFile.md) | Bundle files with their contents; populated only on the detail read (GET /skills/{id}), null on list. Lets the editor read the current file set so a PATCH can safely resubmit the whole set. | [optional] 
**file_documents** | [**List[SkillFileDocument]**](SkillFileDocument.md) | Every working file with its Document id, SKILL.md included, sorted by path; populated with file_paths, empty on list. | [optional] 
**has_unpublished_changes** | **bool** | Whether the working copy differs from the active published version. Always present (incl. list responses) so the UI can flag a skill with an unpublished draft. | [optional] [default to False]
**approval_state** | [**PathPartApprovalState**](PathPartApprovalState.md) |  | 
**owner** | [**UserInfo**](UserInfo.md) | Creator, or null. | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**pinned_at** | **datetime** | When the caller pinned this item; null when they have not. Set by the folder listings (contents, search, /folders), the chat list, /pins and each item&#39;s own GET; null on the per-type listings and on mutation responses | [optional] 
**permissions** | [**ItemPermissions**](ItemPermissions.md) | Caller&#39;s effective rights; populated on the list, detail read, and mutation responses. | [optional] 

## Example

```python
from ksapi.models.skill_response import SkillResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SkillResponse from a JSON string
skill_response_instance = SkillResponse.from_json(json)
# print the JSON string representation of the object
print(SkillResponse.to_json())

# convert the object into a dict
skill_response_dict = skill_response_instance.to_dict()
# create an instance of SkillResponse from a dict
skill_response_from_dict = SkillResponse.from_dict(skill_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


