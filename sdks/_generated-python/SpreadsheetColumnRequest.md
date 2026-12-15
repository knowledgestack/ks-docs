# SpreadsheetColumnRequest

One column to land. The server derives the physical name from the header.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**position** | **int** | Zero-based offset of the column from the range&#39;s first column. | 
**header_label** | **str** | The header as its cell holds it, not as its format shows it: text as written, a number as stored (a heading shown as 50% is 0.5), a date as YYYY-MM-DD, or YYYY-MM-DD HH:MM:SS when its time is not midnight, a time as HH:MM:SS; a CSV heading exactly as written. A heading merged across columns heads each of them. With several header rows, their labels top down joined by one space, skipping empty cells and giving a label the same as the one above it once: Sales merged over Amount and Quantity gives &#39;Sales Amount&#39; and &#39;Sales Quantity&#39;. | 
**column_type** | [**SpreadsheetColumnType**](SpreadsheetColumnType.md) |  | 

## Example

```python
from ksapi.models.spreadsheet_column_request import SpreadsheetColumnRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SpreadsheetColumnRequest from a JSON string
spreadsheet_column_request_instance = SpreadsheetColumnRequest.from_json(json)
# print the JSON string representation of the object
print(SpreadsheetColumnRequest.to_json())

# convert the object into a dict
spreadsheet_column_request_dict = spreadsheet_column_request_instance.to_dict()
# create an instance of SpreadsheetColumnRequest from a dict
spreadsheet_column_request_from_dict = SpreadsheetColumnRequest.from_dict(spreadsheet_column_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


