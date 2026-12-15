# EnrichedDashboardTileCitation

A dashboard-tile citation the reader may see, with the dashboard's name.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**receipt_id** | **UUID** | Issued by query_dashboard for this one query; the text marker is [dashboard:&lt;receipt_id&gt;] | 
**dashboard_id** | **UUID** |  | 
**version_id** | **UUID** | The published version the query ran against | 
**version** | **int** | That version&#39;s number | 
**tile_id** | **str** | The tile&#39;s id in that version&#39;s spec | 
**tile_title** | **str** | The tile&#39;s title when queried | 
**filter_values** | **Dict[str, object]** | Filter id to the value passed; a filter left out took its default | 
**queried_at** | **datetime** | When the query ran (UTC) | 
**quote** | **str** | The column names and leading rows the agent saw, one row per line with &#39; | &#39; between values. Null for a reader who can open the dashboard but could not query every table behind that version | [optional] 
**dashboard_name** | **str** | The dashboard&#39;s current name | 

## Example

```python
from ksapi.models.enriched_dashboard_tile_citation import EnrichedDashboardTileCitation

# TODO update the JSON string below
json = "{}"
# create an instance of EnrichedDashboardTileCitation from a JSON string
enriched_dashboard_tile_citation_instance = EnrichedDashboardTileCitation.from_json(json)
# print the JSON string representation of the object
print(EnrichedDashboardTileCitation.to_json())

# convert the object into a dict
enriched_dashboard_tile_citation_dict = enriched_dashboard_tile_citation_instance.to_dict()
# create an instance of EnrichedDashboardTileCitation from a dict
enriched_dashboard_tile_citation_from_dict = EnrichedDashboardTileCitation.from_dict(enriched_dashboard_tile_citation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


