# LandSpreadsheetTableRequest

A recipe: which cells of which sheet of a document become a table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_id** | **UUID** | An Excel or CSV document the caller can read | 
**name** | **str** | Display name of the table | 
**sheet_name** | **str** | Worksheet name; omit for a CSV file | [optional] [default to '']
**cell_range** | **str** | A1 range holding the header rows and the data, e.g. A2:F100. Leave the last row off (A2:F) to run to the last used row, so a later version with more rows still fits. | 
**header_rows** | **int** |  | [optional] [default to 1]
**footer_rows** | **int** | Rows at the end of the range that are totals or notes. They are left out, so a SUM over the table is not doubled by the sheet&#39;s own totals row. | [optional] [default to 0]
**columns** | [**List[SpreadsheetColumnRequest]**](SpreadsheetColumnRequest.md) |  | 

## Example

```python
from ksapi.models.land_spreadsheet_table_request import LandSpreadsheetTableRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LandSpreadsheetTableRequest from a JSON string
land_spreadsheet_table_request_instance = LandSpreadsheetTableRequest.from_json(json)
# print the JSON string representation of the object
print(LandSpreadsheetTableRequest.to_json())

# convert the object into a dict
land_spreadsheet_table_request_dict = land_spreadsheet_table_request_instance.to_dict()
# create an instance of LandSpreadsheetTableRequest from a dict
land_spreadsheet_table_request_from_dict = LandSpreadsheetTableRequest.from_dict(land_spreadsheet_table_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


