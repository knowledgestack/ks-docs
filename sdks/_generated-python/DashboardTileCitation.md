# DashboardTileCitation

What one dashboard tile showed when the agent queried it.  Dashboard data is live, so this records what was true at ``queried_at``, not what the tile shows now. It is a type of its own, listed beside the chunk and Excel ``Citation`` entries rather than among them, so a client that predates it reads those unchanged and never meets an entry it cannot interpret.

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
**quote** | **str** | The column names and leading rows the agent saw, one row per line with &#39; | &#39; between values | 

## Example

```python
from ksapi.models.dashboard_tile_citation import DashboardTileCitation

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardTileCitation from a JSON string
dashboard_tile_citation_instance = DashboardTileCitation.from_json(json)
# print the JSON string representation of the object
print(DashboardTileCitation.to_json())

# convert the object into a dict
dashboard_tile_citation_dict = dashboard_tile_citation_instance.to_dict()
# create an instance of DashboardTileCitation from a dict
dashboard_tile_citation_from_dict = DashboardTileCitation.from_dict(dashboard_tile_citation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


