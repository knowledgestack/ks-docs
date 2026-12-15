# DataSourcesApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createDataSource**](DataSourcesApi.md#createdatasourceoperation) | **POST** /v1/data-sources | Create Data Source Handler |
| [**deleteDataSource**](DataSourcesApi.md#deletedatasource) | **DELETE** /v1/data-sources/{data_source_id} | Delete Data Source Handler |
| [**deleteDataSourceSchema**](DataSourcesApi.md#deletedatasourceschema) | **DELETE** /v1/data-sources/{data_source_id}/schemas/{schema_id} | Delete Data Source Schema Handler |
| [**deleteDataSourceTable**](DataSourcesApi.md#deletedatasourcetable) | **DELETE** /v1/data-sources/{data_source_id}/tables/{table_id} | Delete Data Source Table Handler |
| [**describeDataSourceTables**](DataSourcesApi.md#describedatasourcetables) | **POST** /v1/data-sources/{data_source_id}/describe | Describe Data Source Tables Handler |
| [**getDataSource**](DataSourcesApi.md#getdatasource) | **GET** /v1/data-sources/{data_source_id} | Get Data Source Handler |
| [**getDataSourceCatalog**](DataSourcesApi.md#getdatasourcecatalog) | **GET** /v1/data-sources/{data_source_id}/catalog | Get Data Source Catalog Handler |
| [**getSpreadsheetTable**](DataSourcesApi.md#getspreadsheettable) | **GET** /v1/data-sources/spreadsheet-tables/{table_id} | Get Spreadsheet Table Handler |
| [**landSpreadsheetTable**](DataSourcesApi.md#landspreadsheettableoperation) | **POST** /v1/data-sources/spreadsheet-tables | Land Spreadsheet Table Handler |
| [**listDataSourceSchemas**](DataSourcesApi.md#listdatasourceschemas) | **GET** /v1/data-sources/{data_source_id}/schemas | List Data Source Schemas Handler |
| [**modelDataSourceTable**](DataSourcesApi.md#modeldatasourcetable) | **POST** /v1/data-sources/{data_source_id}/tables | Model Data Source Table Handler |
| [**modelDataSourceTables**](DataSourcesApi.md#modeldatasourcetables) | **POST** /v1/data-sources/{data_source_id}/tables/batch | Model Data Source Tables Handler |
| [**queryDataSource**](DataSourcesApi.md#querydatasource) | **POST** /v1/data-sources/{data_source_id}/query | Query Data Source Handler |
| [**refreshSpreadsheetTable**](DataSourcesApi.md#refreshspreadsheettable) | **POST** /v1/data-sources/spreadsheet-tables/{table_id}/refresh | Refresh Spreadsheet Table Handler |
| [**searchDataSourceTables**](DataSourcesApi.md#searchdatasourcetables) | **POST** /v1/data-sources/tables/search | Search Data Source Tables Handler |
| [**syncDataSource**](DataSourcesApi.md#syncdatasource) | **POST** /v1/data-sources/{data_source_id}/sync | Sync Data Source Handler |
| [**testDataSourceConnection**](DataSourcesApi.md#testdatasourceconnection) | **POST** /v1/data-sources/{data_source_id}/test | Test Data Source Connection Handler |
| [**testDataSourceConnectionFresh**](DataSourcesApi.md#testdatasourceconnectionfresh) | **POST** /v1/data-sources/test-connection | Test Data Source Connection Fresh Handler |
| [**updateDataSource**](DataSourcesApi.md#updatedatasourceoperation) | **PATCH** /v1/data-sources/{data_source_id} | Update Data Source Handler |
| [**updateDataSourceTable**](DataSourcesApi.md#updatedatasourcetable) | **PATCH** /v1/data-sources/{data_source_id}/tables/{table_id} | Update Data Source Table Handler |



## createDataSource

> DataSourceResponse createDataSource(createDataSourceRequest)

Create Data Source Handler

Create a connector under a writable folder; test the connection first.  A mailbox is placed like any other connector and named like one: &#x60;&#x60;name&#x60;&#x60; is required for every kind, and on a mailbox it is a label of the caller\&#39;s choosing — the address comes back from the consent and is reported beside it rather than used as the name. Under an approved folder, or below one, returns 409 &#x60;&#x60;sealed&#x60;&#x60; before any connection is tested.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { CreateDataSourceOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // CreateDataSourceRequest
    createDataSourceRequest: ...,
  } satisfies CreateDataSourceOperationRequest;

  try {
    const data = await api.createDataSource(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **createDataSourceRequest** | [CreateDataSourceRequest](CreateDataSourceRequest.md) |  | |

### Return type

[**DataSourceResponse**](DataSourceResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteDataSource

> deleteDataSource(dataSourceId)

Delete Data Source Handler

Move a connector and its schemas/tables to trash.  Soft-delete via the path_part subtree (schemas + tables are children, so they trash with it). Each modeled table\&#39;s summary Qdrant point carries that table\&#39;s path_part, so the set-trashed workflow flips it to trashed too — keeping trashed tables out of the agent\&#39;s table search (best-effort, mirrors the document delete path).  A crawler-fed connector also owns a crawl schedule, which is removed here: left behind, it would keep firing at a connector that is gone. Which kinds own one is &#x60;&#x60;has_crawl_schedule&#x60;&#x60;, the same question asked when arming it — a mailbox arms its recurrence from the OAuth callback, so keying this on one source type would leave mailbox schedules behind.  One an approved folder holds, or one below it, returns 409 &#x60;&#x60;sealed&#x60;&#x60; after the delete check, as a folder there does.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { DeleteDataSourceRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteDataSourceRequest;

  try {
    const data = await api.deleteDataSource(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteDataSourceSchema

> deleteDataSourceSchema(dataSourceId, schemaId)

Delete Data Source Schema Handler

Un-model a schema and the tables under it (hard-delete the namespace).  One an approved folder holds, or one below it, returns 409 &#x60;&#x60;sealed&#x60;&#x60; after the delete check; as for trash, its own approval does not stop it.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { DeleteDataSourceSchemaRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string
    schemaId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteDataSourceSchemaRequest;

  try {
    const data = await api.deleteDataSourceSchema(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |
| **schemaId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteDataSourceTable

> deleteDataSourceTable(dataSourceId, tableId)

Delete Data Source Table Handler

Un-model a single table (hard-delete it) and purge its summary point.  One an approved folder holds, or one below it, returns 409 &#x60;&#x60;sealed&#x60;&#x60; after the delete check and before the purge; as for trash, its own approval does not stop it.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { DeleteDataSourceTableRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string
    tableId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteDataSourceTableRequest;

  try {
    const data = await api.deleteDataSourceTable(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |
| **tableId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## describeDataSourceTables

> DataSourceDescribeResponse describeDataSourceTables(dataSourceId)

Describe Data Source Tables Handler

Summarize + embed each modeled table so the agent can find it by meaning.  Requires &#x60;&#x60;can_write&#x60;&#x60; on the connector. Writes one dense Qdrant point per table (&#x60;&#x60;object_kind&#x3D;table_description&#x60;&#x60;) so the agent\&#39;s table search surfaces the right table across the corpus, while users never see the summaries in ordinary chunk search. Content-hash gated: a table whose summary + exposed columns are unchanged makes no LLM/embedding call when its point exists. Unchanged content still refreshes the common hierarchy payload. Missing points are re-embedded from stored summaries without regenerating those summaries. Effectively excluded tables skip model/index work.  Not refused under an approval: it fills a missing summary and restores search points, and a folder re-embed calls it for every connector inside.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { DescribeDataSourceTablesRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DescribeDataSourceTablesRequest;

  try {
    const data = await api.describeDataSourceTables(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**DataSourceDescribeResponse**](DataSourceDescribeResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDataSource

> DataSourceDetailResponse getDataSource(dataSourceId)

Get Data Source Handler

Describe a connector + the modeled tables the caller can read.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { GetDataSourceRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetDataSourceRequest;

  try {
    const data = await api.getDataSource(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**DataSourceDetailResponse**](DataSourceDetailResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getDataSourceCatalog

> DataSourceCatalogResponse getDataSourceCatalog(dataSourceId, schema)

Get Data Source Catalog Handler

Live-introspect a schema of the external DB so an admin can pick tables.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { GetDataSourceCatalogRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Schema/namespace to introspect (default: connection default) (optional)
    schema: schema_example,
  } satisfies GetDataSourceCatalogRequest;

  try {
    const data = await api.getDataSourceCatalog(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |
| **schema** | `string` | Schema/namespace to introspect (default: connection default) | [Optional] [Defaults to `undefined`] |

### Return type

[**DataSourceCatalogResponse**](DataSourceCatalogResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSpreadsheetTable

> SpreadsheetTableResponse getSpreadsheetTable(tableId)

Get Spreadsheet Table Handler

A landed table\&#39;s recipe and whether its rows are current.  Needs read access to the source document.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { GetSpreadsheetTableRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string | The landed table\'s id
    tableId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetSpreadsheetTableRequest;

  try {
    const data = await api.getSpreadsheetTable(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **tableId** | `string` | The landed table\&#39;s id | [Defaults to `undefined`] |

### Return type

[**SpreadsheetTableResponse**](SpreadsheetTableResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## landSpreadsheetTable

> SpreadsheetTableResponse landSpreadsheetTable(landSpreadsheetTableRequest)

Land Spreadsheet Table Handler

Propose a recipe for a sheet; the server lands its rows as a table.  Needs read access to the document and write access to its folder. The table is modeled at once, in the folder\&#39;s SPREADSHEET data source, and its rows are loaded in the background: poll &#x60;&#x60;get_spreadsheet_table&#x60;&#x60; until &#x60;&#x60;current&#x60;&#x60; is true, or &#x60;&#x60;status&#x60;&#x60; is STALE (the file does not fit, with the reason) or FAILED (the landing gave up; refresh to try again). Where the tenant application database is not configured it answers 500 with &#x60;&#x60;service_configuration_error&#x60;&#x60; and names the setting. A file inside a workflow run is refused with 409 &#x60;&#x60;connector_in_run_refused&#x60;&#x60;: land a copy outside the run. A folder or a data source that is approved, or in an approved folder, takes no new table: 409 &#x60;&#x60;sealed&#x60;&#x60;. Both before anything is modeled.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { LandSpreadsheetTableOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // LandSpreadsheetTableRequest
    landSpreadsheetTableRequest: ...,
  } satisfies LandSpreadsheetTableOperationRequest;

  try {
    const data = await api.landSpreadsheetTable(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **landSpreadsheetTableRequest** | [LandSpreadsheetTableRequest](LandSpreadsheetTableRequest.md) |  | |

### Return type

[**SpreadsheetTableResponse**](SpreadsheetTableResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listDataSourceSchemas

> DataSourceSchemaListResponse listDataSourceSchemas(dataSourceId)

List Data Source Schemas Handler

List the source\&#39;s user namespaces (PG schemas / MySQL databases).

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { ListDataSourceSchemasRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies ListDataSourceSchemasRequest;

  try {
    const data = await api.listDataSourceSchemas(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**DataSourceSchemaListResponse**](DataSourceSchemaListResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## modelDataSourceTable

> DataSourceTableResponse modelDataSourceTable(dataSourceId, modelTableRequest)

Model Data Source Table Handler

Model a table under its (auto-created) Schema PDO; auto-introspect columns.  A connector that is approved, or in or below an approved folder, takes no new table: 409 &#x60;&#x60;sealed&#x60;&#x60;, after the write check and before anything is dialed. The connector\&#39;s own sync still models its tables.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { ModelDataSourceTableRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // ModelTableRequest
    modelTableRequest: ...,
  } satisfies ModelDataSourceTableRequest;

  try {
    const data = await api.modelDataSourceTable(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |
| **modelTableRequest** | [ModelTableRequest](ModelTableRequest.md) |  | |

### Return type

[**DataSourceTableResponse**](DataSourceTableResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## modelDataSourceTables

> BulkModelTablesResponse modelDataSourceTables(dataSourceId, bulkModelTablesRequest)

Model Data Source Tables Handler

Import several tables across one or more schemas; per-item results.  Schemas are auto find-or-created. Duplicates are pre-checked against the already-modeled tables and earlier items in the same batch (so a conflict never triggers a failed INSERT, which would otherwise roll back the batch\&#39;s prior writes); introspection failures are reported per item. One bad item never aborts the batch.  A connector that is approved, or in or below an approved folder, takes no new table: 409 &#x60;&#x60;sealed&#x60;&#x60; for the whole batch, after the write check and before anything is dialed. The connector\&#39;s own sync still models its tables.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { ModelDataSourceTablesRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // BulkModelTablesRequest
    bulkModelTablesRequest: ...,
  } satisfies ModelDataSourceTablesRequest;

  try {
    const data = await api.modelDataSourceTables(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |
| **bulkModelTablesRequest** | [BulkModelTablesRequest](BulkModelTablesRequest.md) |  | |

### Return type

[**BulkModelTablesResponse**](BulkModelTablesResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## queryDataSource

> DataSourceQueryResponse queryDataSource(dataSourceId, dataSourceQueryRequest)

Query Data Source Handler

Run a read-only SQL query, gated by per-table path permissions.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { QueryDataSourceRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // DataSourceQueryRequest
    dataSourceQueryRequest: ...,
  } satisfies QueryDataSourceRequest;

  try {
    const data = await api.queryDataSource(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |
| **dataSourceQueryRequest** | [DataSourceQueryRequest](DataSourceQueryRequest.md) |  | |

### Return type

[**DataSourceQueryResponse**](DataSourceQueryResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## refreshSpreadsheetTable

> SpreadsheetTableResponse refreshSpreadsheetTable(tableId)

Refresh Spreadsheet Table Handler

Land the table again from the document\&#39;s active version.  A new version re-lands its tables by itself; this is for a table that is not current and is not becoming so (&#x60;&#x60;status&#x60;&#x60; FAILED, or PENDING with nothing running). Needs what proposing the table needs: read access to the source document and write access to its folder. While a landing of the table is running the request starts nothing and joins that landing.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { RefreshSpreadsheetTableRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string | The landed table\'s id
    tableId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies RefreshSpreadsheetTableRequest;

  try {
    const data = await api.refreshSpreadsheetTable(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **tableId** | `string` | The landed table\&#39;s id | [Defaults to `undefined`] |

### Return type

[**SpreadsheetTableResponse**](SpreadsheetTableResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## searchDataSourceTables

> SearchTablesResponse searchDataSourceTables(searchTablesRequest)

Search Data Source Tables Handler

Find modeled tables by the meaning of their summaries (agent discovery).  Dense semantic search over each table\&#39;s summary within /shared and the caller\&#39;s personal folder, for every role (optionally one connector). Read permissions further narrow discovery before ranking and on hydration; users never see these summaries in ordinary chunk search.  The Qdrant query uses the configured retrieval timeout after query embedding. A timeout returns 503 without partial results.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { SearchDataSourceTablesRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // SearchTablesRequest
    searchTablesRequest: ...,
  } satisfies SearchDataSourceTablesRequest;

  try {
    const data = await api.searchDataSourceTables(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **searchTablesRequest** | [SearchTablesRequest](SearchTablesRequest.md) |  | |

### Return type

[**SearchTablesResponse**](SearchTablesResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## syncDataSource

> DataSourceSyncResponse syncDataSource(dataSourceId)

Sync Data Source Handler

Reconcile modeled tables against the live external catalog.  Requires &#x60;&#x60;can_write&#x60;&#x60;. Re-introspects each modeled schema and, per table: a schema change (columns added/removed/retyped) refreshes &#x60;&#x60;column_config&#x60;&#x60; (preserving the admin\&#39;s &#x60;&#x60;exposed&#x60;&#x60;/&#x60;&#x60;comment&#x60;&#x60; field-modeling) and re-summarizes + re-embeds; an unchanged table is a no-op; a table dropped from the source is soft-deleted (keeping the \&quot;was modeled, now gone\&quot; record) and its embedding purged. It never models tables that were not imported.  A crawler-fed connector has no catalog to reconcile against, so it starts a crawl instead and returns 202.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { SyncDataSourceRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies SyncDataSourceRequest;

  try {
    const data = await api.syncDataSource(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**DataSourceSyncResponse**](DataSourceSyncResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **202** | Crawl accepted; it runs in the background |  -  |
| **409** | This connector\&#39;s crawl is already running |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## testDataSourceConnection

> testDataSourceConnection(dataSourceId)

Test Data Source Connection Handler

Re-test a saved connector\&#39;s connection.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { TestDataSourceConnectionRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies TestDataSourceConnectionRequest;

  try {
    const data = await api.testDataSourceConnection(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## testDataSourceConnectionFresh

> TestConnectionResponse testDataSourceConnectionFresh(testConnectionRequest)

Test Data Source Connection Fresh Handler

Probe fresh creds or a stored connector without persisting anything.  Returns a 200 body describing success/failure (vs the 400 the create/test routes raise) so the FE can render inline connection validation.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { TestDataSourceConnectionFreshRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // TestConnectionRequest
    testConnectionRequest: ...,
  } satisfies TestDataSourceConnectionFreshRequest;

  try {
    const data = await api.testDataSourceConnectionFresh(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **testConnectionRequest** | [TestConnectionRequest](TestConnectionRequest.md) |  | |

### Return type

[**TestConnectionResponse**](TestConnectionResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateDataSource

> DataSourceResponse updateDataSource(dataSourceId, updateDataSourceRequest)

Update Data Source Handler

Rename, move, and/or re-credential a connector.  Requires &#x60;&#x60;can_write&#x60;&#x60; on the connector (and on the destination folder for a move); a move into an approved folder, or below one, returns 409 &#x60;&#x60;sealed&#x60;&#x60;, and so does renaming or moving out a connector an approved folder holds. A fresh &#x60;&#x60;connection_config&#x60;&#x60; takes that same write access and no tenant role. Fresh &#x60;&#x60;connection_config&#x60;&#x60; is re-validated against the DB before persisting (bad creds → 400, consistent with create); creds are never echoed back. &#x60;&#x60;engine&#x60;&#x60; is immutable. A fresh &#x60;&#x60;source_config&#x60;&#x60; re-arms the crawl schedule, so changing &#x60;&#x60;cron&#x60;&#x60; takes effect immediately rather than at the next provisioning.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { UpdateDataSourceOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // UpdateDataSourceRequest
    updateDataSourceRequest: ...,
  } satisfies UpdateDataSourceOperationRequest;

  try {
    const data = await api.updateDataSource(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |
| **updateDataSourceRequest** | [UpdateDataSourceRequest](UpdateDataSourceRequest.md) |  | |

### Return type

[**DataSourceResponse**](DataSourceResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateDataSourceTable

> DataSourceTableResponse updateDataSourceTable(dataSourceId, tableId, updateTableRequest)

Update Data Source Table Handler

Field-modeling: update the table\&#39;s column allowlist.  A table that is approved, or in or below an approved folder, returns 409 &#x60;&#x60;sealed&#x60;&#x60; after the write check.

### Example

```ts
import {
  Configuration,
  DataSourcesApi,
} from '@knowledge-stack/ksapi';
import type { UpdateDataSourceTableRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DataSourcesApi(config);

  const body = {
    // string
    dataSourceId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string
    tableId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // UpdateTableRequest
    updateTableRequest: ...,
  } satisfies UpdateDataSourceTableRequest;

  try {
    const data = await api.updateDataSourceTable(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **dataSourceId** | `string` |  | [Defaults to `undefined`] |
| **tableId** | `string` |  | [Defaults to `undefined`] |
| **updateTableRequest** | [UpdateTableRequest](UpdateTableRequest.md) |  | |

### Return type

[**DataSourceTableResponse**](DataSourceTableResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

