# SpreadsheetColumn

One landed column: where it sits in the range and what it becomes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**position** | **int** | Zero-based offset of the column from the range&#39;s first column. | 
**column_name** | **str** | Physical column name in the landed table. | 
**header_label** | **str** | The header as its cell holds it, a merged heading counted in every column it spans and header rows joined by a space: a number as stored, a date as YYYY-MM-DD, or YYYY-MM-DD HH:MM:SS when its time is not midnight. | 
**column_type** | [**SpreadsheetColumnType**](SpreadsheetColumnType.md) |  | 

## Example

```python
from ksapi.models.spreadsheet_column import SpreadsheetColumn

# TODO update the JSON string below
json = "{}"
# create an instance of SpreadsheetColumn from a JSON string
spreadsheet_column_instance = SpreadsheetColumn.from_json(json)
# print the JSON string representation of the object
print(SpreadsheetColumn.to_json())

# convert the object into a dict
spreadsheet_column_dict = spreadsheet_column_instance.to_dict()
# create an instance of SpreadsheetColumn from a dict
spreadsheet_column_from_dict = SpreadsheetColumn.from_dict(spreadsheet_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


