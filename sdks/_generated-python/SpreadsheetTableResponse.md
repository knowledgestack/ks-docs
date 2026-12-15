# SpreadsheetTableResponse

A landed table: where its rows come from and whether they are current.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | The modeled table&#39;s id (a DATA_SOURCE_TABLE) | 
**data_source_id** | **UUID** | The data source to query it through | 
**name** | **str** |  | 
**table_name** | **str** | The name to use in SQL | 
**document_id** | **UUID** |  | 
**document_version_id** | **UUID** | The version the last reported landing read; null before the first | 
**status** | [**SpreadsheetTableStatus**](SpreadsheetTableStatus.md) |  | 
**status_detail** | **str** | Why the table is STALE or FAILED; empty otherwise | 
**current** | **bool** | True when the rows are those of the document&#39;s active version and of that version&#39;s stored file. Only a current table can be queried. | 
**sheet_name** | **str** |  | 
**cell_range** | **str** |  | 
**header_rows** | **int** |  | 
**footer_rows** | **int** |  | 
**columns** | [**List[SpreadsheetColumn]**](SpreadsheetColumn.md) |  | 

## Example

```python
from ksapi.models.spreadsheet_table_response import SpreadsheetTableResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SpreadsheetTableResponse from a JSON string
spreadsheet_table_response_instance = SpreadsheetTableResponse.from_json(json)
# print the JSON string representation of the object
print(SpreadsheetTableResponse.to_json())

# convert the object into a dict
spreadsheet_table_response_dict = spreadsheet_table_response_instance.to_dict()
# create an instance of SpreadsheetTableResponse from a dict
spreadsheet_table_response_from_dict = SpreadsheetTableResponse.from_dict(spreadsheet_table_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


