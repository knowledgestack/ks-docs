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
| **401** | &#x60;unauthorized&#x60;: no credential, or one not accepted. |  -  |
| **403** | &#x60;forbidden&#x60;: the caller may not manage access on the dashboard. |  -  |
| **404** | &#x60;not_found&#x60;: no such dashboard, or a &#x60;user_ids&#x60; entry is not a member of the workspace. |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createDashboard

> DashboardResponse createDashboard(createDashboardRequest)

Create Dashboard Handler

Create an empty dashboard in a folder the caller can write to.  Inside a workflow run only its outputs folder (or a folder below it) is accepted; any other folder in a run is refused with 409 &#x60;&#x60;connector_in_run_refused&#x60;&#x60;. A run\&#39;s dashboard reaches people as a published copy, as its other outputs do.  A client that may retry (after a timeout or a lost response) sends an &#x60;&#x60;idempotency_key&#x60;&#x60;. The first create with a key makes the dashboard; the same body with that key again makes nothing and answers 201 with that dashboard as the caller may read it now, and the same &#x60;&#x60;Location&#x60;&#x60;. Two such requests at once create one dashboard. A create that fails keeps no key, so the retry runs. Without a key every call creates.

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
| **201** | Successful Response |  * Location - The dashboard: &#x60;/v1/dashboards/{id}&#x60;. The same on a replay of an &#x60;idempotency_key&#x60;. <br>  |
| **400** | &#x60;bad_request&#x60;: &#x60;parent_path_part_id&#x60; is not a folder. |  -  |
| **401** | &#x60;unauthorized&#x60;: no credential, or one not accepted. |  -  |
| **403** | &#x60;forbidden&#x60;: the caller may not write to the folder; or, replaying an &#x60;idempotency_key&#x60;, may no longer read the dashboard it created. |  -  |
| **404** | &#x60;not_found&#x60;: no such folder; or, replaying an &#x60;idempotency_key&#x60;, the dashboard it created no longer exists (use a new key). |  -  |
| **409** | &#x60;conflict&#x60;: the folder already holds an item of that name. &#x60;idempotency_key_reused&#x60;: the key already created a dashboard with a different name, folder or description; nothing is created. &#x60;sealed&#x60;: an approval seals the folder (&#x60;sealed_by&#x60;). &#x60;managed_path&#x60;: the folder is inside a skill or a &#x60;.memory&#x60; folder. &#x60;connector_in_run_refused&#x60;: a workflow-run folder other than its outputs. |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## discardDashboardDraft

> discardDashboardDraft(dashboardId)

Discard Dashboard Draft Handler

Throw the draft away; the published versions are untouched.  204 whether or not there was a draft, so it is safe to send again.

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
| **401** | &#x60;unauthorized&#x60;: no credential, or one not accepted. |  -  |
| **403** | &#x60;forbidden&#x60;: the caller may not write to the dashboard. |  -  |
| **404** | &#x60;not_found&#x60;: no such dashboard in the caller\&#39;s workspace, or it is in the trash. |  -  |
| **409** | &#x60;sealed&#x60;: an approval seals the dashboard or a folder above it; unapprove what &#x60;sealed_by&#x60; names. &#x60;conflict&#x60; with no &#x60;draft_conflict&#x60;: another user holds the document\&#39;s checkout; wait for its release. |  -  |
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
| **401** | &#x60;unauthorized&#x60;: no credential, or one not accepted. |  -  |
| **403** | &#x60;forbidden&#x60;: the caller may not write to the dashboard. |  -  |
| **404** | &#x60;not_found&#x60;: no such dashboard in the caller\&#39;s workspace, or it is in the trash. |  -  |
| **409** | &#x60;conflict&#x60; with &#x60;draft_conflict.reason&#x60; &#x60;revision_mismatch&#x60;: &#x60;revision&#x60; is not the draft\&#39;s (&#x60;expected_revision&#x60;, &#x60;actual_revision&#x60;; 0 when there is no draft, including one left behind when another version became active). Read the draft, or the dashboard when it is 0, and apply the edit to that. &#x60;draft_changed&#x60;: the draft or the active version changed while this edit ran; read the draft and send the edit again. &#x60;conflict&#x60; with &#x60;draft_conflict.reason&#x60; &#x60;draft_unreadable&#x60;: the stored draft does not read on this server (a newer release saved it mid-deploy, or it is damaged). Try again shortly, or discard the draft. &#x60;sealed&#x60;: an approval seals the dashboard or a folder above it; unapprove what &#x60;sealed_by&#x60; names. &#x60;conflict&#x60; with no &#x60;draft_conflict&#x60;: another user holds the document\&#39;s checkout; wait for its release. |  -  |
| **422** | &#x60;unprocessable_entity&#x60;. Field errors when the body fails validation. A sentence when an operation is refused (it names the operation\&#39;s position), the spec would break a rule or pass 64 kB, or a dataset the edit touched does not run as the caller. |  -  |
| **503** | &#x60;service_unavailable&#x60;: the rows this write locks were contended and the transaction was rolled back; nothing changed. Retry after &#x60;Retry-After&#x60;. |  -  |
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
| **401** | &#x60;unauthorized&#x60;: no credential, or one not accepted. |  -  |
| **403** | &#x60;forbidden&#x60;: the caller may not read the dashboard. |  -  |
| **404** | &#x60;not_found&#x60;: no such dashboard, or no such version of it. |  -  |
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
| **401** | &#x60;unauthorized&#x60;: no credential, or one not accepted. |  -  |
| **403** | &#x60;forbidden&#x60;: the caller may not write to the dashboard. |  -  |
| **404** | &#x60;not_found&#x60;: no such dashboard, or it has no draft. |  -  |
| **409** | &#x60;conflict&#x60; with &#x60;draft_conflict.reason&#x60; &#x60;draft_unreadable&#x60;: the stored draft does not read on this server (a newer release saved it mid-deploy, or it is damaged). Try again shortly, or discard the draft. |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## publishDashboardDraft

> DashboardResponse publishDashboardDraft(dashboardId, publishDashboardRequest)

Publish Dashboard Draft Handler

Make the draft the next version; it is the active one on return.  Publishing clears the draft, so a publish sent again after one that succeeded is 409 &#x60;&#x60;no_draft&#x60;&#x60; and creates no second version.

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
| **201** | Successful Response |  * Location - The version this publish created: &#x60;/v1/document_versions/{version_id}&#x60;. <br>  |
| **401** | &#x60;unauthorized&#x60;: no credential, or one not accepted. |  -  |
| **403** | &#x60;forbidden&#x60;: the caller may not write to the dashboard. |  -  |
| **404** | &#x60;not_found&#x60;: no such dashboard in the caller\&#39;s workspace, or it is in the trash. |  -  |
| **409** | &#x60;conflict&#x60; with &#x60;draft_conflict.reason&#x60; &#x60;no_draft&#x60;: nothing to publish, because no draft was started, it was already published or discarded, or another version became active; read the dashboard. &#x60;revision_mismatch&#x60;: &#x60;revision&#x60; is not the draft\&#39;s (&#x60;expected_revision&#x60;, &#x60;actual_revision&#x60;); read the draft and publish that revision. &#x60;draft_changed&#x60;: the draft or the active version changed while this publish ran; read the draft again. &#x60;conflict&#x60; with &#x60;draft_conflict.reason&#x60; &#x60;draft_unreadable&#x60;: the stored draft does not read on this server (a newer release saved it mid-deploy, or it is damaged). Try again shortly, or discard the draft. &#x60;sealed&#x60;: an approval seals the dashboard or a folder above it; unapprove what &#x60;sealed_by&#x60; names. &#x60;conflict&#x60; with no &#x60;draft_conflict&#x60;: another user holds the document\&#39;s checkout; wait for its release. |  -  |
| **422** | &#x60;unprocessable_entity&#x60;. Field errors when the body fails validation. A sentence when the draft cannot be published: a tile is a placeholder or is not placed, the spec breaks an edit rule, or a dataset does not run as the caller. |  -  |
| **503** | &#x60;service_unavailable&#x60;: the rows this write locks were contended and the transaction was rolled back; nothing changed. Retry after &#x60;Retry-After&#x60;. |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## queryDashboardData

> DashboardDataResponse queryDashboardData(dashboardId, queryDashboardDataRequest)

Query Dashboard Data Handler

Run the dashboard\&#39;s saved queries as the caller.  Only filter values come from the request; the SQL is the saved spec\&#39;s.  Partial failure is part of a 200: every dataset asked for has an entry in &#x60;&#x60;datasets&#x60;&#x60;, and one the caller may not read, that timed out or that fails carries that &#x60;&#x60;status&#x60;&#x60; and a &#x60;&#x60;message&#x60;&#x60; with no rows, while the others carry theirs. An HTTP error means the request as a whole was refused and no dataset ran.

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
| **401** | &#x60;unauthorized&#x60;: no credential, or one not accepted. |  -  |
| **403** | &#x60;forbidden&#x60;: the caller may not read the dashboard, or asked for the draft without write access. A dataset the caller may not read is not a 403: it is that dataset\&#39;s &#x60;forbidden&#x60; status in a 200. |  -  |
| **404** | &#x60;not_found&#x60;: no such dashboard or version, or &#x60;draft&#x60; was asked for and there is none. |  -  |
| **409** | With &#x60;draft&#x60;: &#x60;conflict&#x60; with &#x60;draft_conflict.reason&#x60; &#x60;draft_unreadable&#x60;: the stored draft does not read on this server (a newer release saved it mid-deploy, or it is damaged). Try again shortly, or discard the draft. |  -  |
| **422** | &#x60;unprocessable_entity&#x60;. Field errors when the body fails validation, such as a dataset named twice. A sentence when &#x60;dataset_ids&#x60; names a dataset the dashboard does not have, or a filter value does not fit its filter. Nothing runs. |  -  |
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
| **401** | &#x60;unauthorized&#x60;: no credential, or one not accepted. |  -  |
| **500** | &#x60;service_configuration_error&#x60;: this deployment runs without the vector index, so dashboard search is unavailable. |  -  |
| **503** | &#x60;service_unavailable&#x60;: the embedder and the index did not answer in time; try again. |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

