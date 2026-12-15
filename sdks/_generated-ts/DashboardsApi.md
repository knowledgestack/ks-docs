# DashboardsApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**checkDashboardSharing**](DashboardsApi.md#checkdashboardsharing) | **POST** /v1/dashboards/{dashboard_id}/share-check | Check Dashboard Sharing Handler |
| [**createDashboard**](DashboardsApi.md#createdashboardoperation) | **POST** /v1/dashboards | Create Dashboard Handler |
| [**discardDashboardDraft**](DashboardsApi.md#discarddashboarddraft) | **DELETE** /v1/dashboards/{dashboard_id}/draft | Discard Dashboard Draft Handler |
| [**editDashboardDraft**](DashboardsApi.md#editdashboarddraftoperation) | **POST** /v1/dashboards/{dashboard_id}/draft/edits | Edit Dashboard Draft Handler |
| [**getDashboard**](DashboardsApi.md#getdashboard) | **GET** /v1/dashboards/{dashboard_id} | Get Dashboard Handler |
| [**getDashboardDraft**](DashboardsApi.md#getdashboarddraft) | **GET** /v1/dashboards/{dashboard_id}/draft | Get Dashboard Draft Handler |
| [**publishDashboardDraft**](DashboardsApi.md#publishdashboarddraft) | **POST** /v1/dashboards/{dashboard_id}/draft/publish | Publish Dashboard Draft Handler |
| [**queryDashboardData**](DashboardsApi.md#querydashboarddataoperation) | **POST** /v1/dashboards/{dashboard_id}/data | Query Dashboard Data Handler |
| [**searchDashboards**](DashboardsApi.md#searchdashboardsoperation) | **POST** /v1/dashboards/search | Search Dashboards Handler |



## checkDashboardSharing

> DashboardShareCheckResponse checkDashboardSharing(dashboardId, dashboardShareCheckRequest)

Check Dashboard Sharing Handler

Before sharing: who could open the dashboard, and whose tiles would be denied.  A grant on a dashboard does not grant its tables. For each tenant member named, lists the tables behind the published version they cannot read; what fails for every viewer because it is gone (a deleted data source, a table no longer modeled) is listed once. The caller must be allowed to manage access on the dashboard (owner, admin, or a grant with permission management); changes nothing.

### Example

```ts
import {
  Configuration,
  DashboardsApi,
} from '@knowledge-stack/ksapi';
import type { CheckDashboardSharingRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DashboardsApi(config);

  const body = {
    // string | The dashboard\'s document id
    dashboardId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // DashboardShareCheckRequest
    dashboardShareCheckRequest: ...,
  } satisfies CheckDashboardSharingRequest;

  try {
    const data = await api.checkDashboardSharing(body);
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
| **dashboardId** | `string` | The dashboard\&#39;s document id | [Defaults to `undefined`] |
| **dashboardShareCheckRequest** | [DashboardShareCheckRequest](DashboardShareCheckRequest.md) |  | |

### Return type

[**DashboardShareCheckResponse**](DashboardShareCheckResponse.md)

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


## createDashboard

> DashboardResponse createDashboard(createDashboardRequest)

Create Dashboard Handler

Create an empty dashboard in a folder the caller can write to.  Inside a workflow run only its outputs folder (or a folder below it) is accepted; any other folder in a run is refused with 409 &#x60;&#x60;connector_in_run_refused&#x60;&#x60;. A run\&#39;s dashboard reaches people as a published copy, as its other outputs do.

### Example

```ts
import {
  Configuration,
  DashboardsApi,
} from '@knowledge-stack/ksapi';
import type { CreateDashboardOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DashboardsApi(config);

  const body = {
    // CreateDashboardRequest
    createDashboardRequest: ...,
  } satisfies CreateDashboardOperationRequest;

  try {
    const data = await api.createDashboard(body);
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
| **createDashboardRequest** | [CreateDashboardRequest](CreateDashboardRequest.md) |  | |

### Return type

[**DashboardResponse**](DashboardResponse.md)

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


## discardDashboardDraft

> discardDashboardDraft(dashboardId)

Discard Dashboard Draft Handler

Throw the draft away; the published versions are untouched.

### Example

```ts
import {
  Configuration,
  DashboardsApi,
} from '@knowledge-stack/ksapi';
import type { DiscardDashboardDraftRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DashboardsApi(config);

  const body = {
    // string | The dashboard\'s document id
    dashboardId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DiscardDashboardDraftRequest;

  try {
    const data = await api.discardDashboardDraft(body);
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
| **dashboardId** | `string` | The dashboard\&#39;s document id | [Defaults to `undefined`] |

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


## editDashboardDraft

> DashboardDraftResponse editDashboardDraft(dashboardId, editDashboardDraftRequest)

Edit Dashboard Draft Handler

Apply ordered edit operations to the draft, all or nothing.

### Example

```ts
import {
  Configuration,
  DashboardsApi,
} from '@knowledge-stack/ksapi';
import type { EditDashboardDraftOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DashboardsApi(config);

  const body = {
    // string | The dashboard\'s document id
    dashboardId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // EditDashboardDraftRequest
    editDashboardDraftRequest: ...,
  } satisfies EditDashboardDraftOperationRequest;

  try {
    const data = await api.editDashboardDraft(body);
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
| **dashboardId** | `string` | The dashboard\&#39;s document id | [Defaults to `undefined`] |
| **editDashboardDraftRequest** | [EditDashboardDraftRequest](EditDashboardDraftRequest.md) |  | |

### Return type

[**DashboardDraftResponse**](DashboardDraftResponse.md)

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


## getDashboard

> DashboardResponse getDashboard(dashboardId, versionId)

Get Dashboard Handler

A dashboard\&#39;s spec at its active version, or at &#x60;&#x60;version_id&#x60;&#x60;.

### Example

```ts
import {
  Configuration,
  DashboardsApi,
} from '@knowledge-stack/ksapi';
import type { GetDashboardRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DashboardsApi(config);

  const body = {
    // string | The dashboard\'s document id
    dashboardId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | A specific version; the active one when omitted (optional)
    versionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetDashboardRequest;

  try {
    const data = await api.getDashboard(body);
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
| **dashboardId** | `string` | The dashboard\&#39;s document id | [Defaults to `undefined`] |
| **versionId** | `string` | A specific version; the active one when omitted | [Optional] [Defaults to `undefined`] |

### Return type

[**DashboardResponse**](DashboardResponse.md)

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


## getDashboardDraft

> DashboardDraftResponse getDashboardDraft(dashboardId)

Get Dashboard Draft Handler

The unpublished draft; 404 when there is none. Needs write access.

### Example

```ts
import {
  Configuration,
  DashboardsApi,
} from '@knowledge-stack/ksapi';
import type { GetDashboardDraftRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DashboardsApi(config);

  const body = {
    // string | The dashboard\'s document id
    dashboardId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetDashboardDraftRequest;

  try {
    const data = await api.getDashboardDraft(body);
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
| **dashboardId** | `string` | The dashboard\&#39;s document id | [Defaults to `undefined`] |

### Return type

[**DashboardDraftResponse**](DashboardDraftResponse.md)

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


## publishDashboardDraft

> DashboardResponse publishDashboardDraft(dashboardId, publishDashboardRequest)

Publish Dashboard Draft Handler

Make the draft the next version; it is the active one on return.

### Example

```ts
import {
  Configuration,
  DashboardsApi,
} from '@knowledge-stack/ksapi';
import type { PublishDashboardDraftRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DashboardsApi(config);

  const body = {
    // string | The dashboard\'s document id
    dashboardId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // PublishDashboardRequest
    publishDashboardRequest: ...,
  } satisfies PublishDashboardDraftRequest;

  try {
    const data = await api.publishDashboardDraft(body);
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
| **dashboardId** | `string` | The dashboard\&#39;s document id | [Defaults to `undefined`] |
| **publishDashboardRequest** | [PublishDashboardRequest](PublishDashboardRequest.md) |  | |

### Return type

[**DashboardResponse**](DashboardResponse.md)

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


## queryDashboardData

> DashboardDataResponse queryDashboardData(dashboardId, queryDashboardDataRequest)

Query Dashboard Data Handler

Run the dashboard\&#39;s saved queries as the caller.  Only filter values come from the request; the SQL is the saved spec\&#39;s. A dataset the caller may not read, or that fails, is reported in place and does not fail the others.

### Example

```ts
import {
  Configuration,
  DashboardsApi,
} from '@knowledge-stack/ksapi';
import type { QueryDashboardDataOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DashboardsApi(config);

  const body = {
    // string | The dashboard\'s document id
    dashboardId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // QueryDashboardDataRequest
    queryDashboardDataRequest: ...,
  } satisfies QueryDashboardDataOperationRequest;

  try {
    const data = await api.queryDashboardData(body);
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
| **dashboardId** | `string` | The dashboard\&#39;s document id | [Defaults to `undefined`] |
| **queryDashboardDataRequest** | [QueryDashboardDataRequest](QueryDashboardDataRequest.md) |  | |

### Return type

[**DashboardDataResponse**](DashboardDataResponse.md)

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


## searchDashboards

> SearchDashboardsResponse searchDashboards(searchDashboardsRequest)

Search Dashboards Handler

Find published dashboards by the meaning of what they show.  Semantic search over each dashboard\&#39;s name, description, tile titles and filter labels, within /shared and the caller\&#39;s personal folder. Read permissions narrow the search before ranking and are checked again against live paths on the results. A dashboard that was never published, or is in the trash, is not returned.

### Example

```ts
import {
  Configuration,
  DashboardsApi,
} from '@knowledge-stack/ksapi';
import type { SearchDashboardsOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DashboardsApi(config);

  const body = {
    // SearchDashboardsRequest
    searchDashboardsRequest: ...,
  } satisfies SearchDashboardsOperationRequest;

  try {
    const data = await api.searchDashboards(body);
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
| **searchDashboardsRequest** | [SearchDashboardsRequest](SearchDashboardsRequest.md) |  | |

### Return type

[**SearchDashboardsResponse**](SearchDashboardsResponse.md)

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

