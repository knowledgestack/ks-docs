# WorkflowRunsApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**cloneWorkflowRun**](WorkflowRunsApi.md#cloneworkflowrunoperation) | **POST** /v1/workflow-runs/{run_id}/clone | Clone Workflow Run Handler |
| [**deleteWorkflowRun**](WorkflowRunsApi.md#deleteworkflowrun) | **DELETE** /v1/workflow-runs/{run_id} | Delete Workflow Run Handler |
| [**getWorkflowRun**](WorkflowRunsApi.md#getworkflowrun) | **GET** /v1/workflow-runs/{run_id} | Get Workflow Run Handler |
| [**getWorkflowRunsSummary**](WorkflowRunsApi.md#getworkflowrunssummary) | **GET** /v1/workflow-runs/summary | Get Workflow Runs Summary Handler |
| [**listWorkflowRunsForTenant**](WorkflowRunsApi.md#listworkflowrunsfortenant) | **GET** /v1/workflow-runs | List Workflow Runs For Tenant Handler |
| [**publishWorkflowRunOutput**](WorkflowRunsApi.md#publishworkflowrunoutput) | **POST** /v1/workflow-runs/{run_id}/outputs/{document_id}/publish | Publish Workflow Run Output Handler |
| [**resumeWorkflowRun**](WorkflowRunsApi.md#resumeworkflowrun) | **POST** /v1/workflow-runs/{run_id}/resume | Resume Workflow Run Handler |
| [**retryWorkflowRun**](WorkflowRunsApi.md#retryworkflowrun) | **POST** /v1/workflow-runs/{run_id}/retry | Retry Workflow Run Handler |
| [**setWorkflowRunApproval**](WorkflowRunsApi.md#setworkflowrunapprovaloperation) | **POST** /v1/workflow-runs/{run_id}/approval | Set Workflow Run Approval Handler |
| [**startWorkflowRun**](WorkflowRunsApi.md#startworkflowrunoperation) | **POST** /v1/workflow-runs/{run_id}/start | Start Workflow Run Handler |
| [**stopWorkflowRun**](WorkflowRunsApi.md#stopworkflowrun) | **POST** /v1/workflow-runs/{run_id}/stop | Stop Workflow Run Handler |
| [**unpublishWorkflowRunOutput**](WorkflowRunsApi.md#unpublishworkflowrunoutput) | **DELETE** /v1/workflow-runs/{run_id}/outputs/{document_id}/publish | Unpublish Workflow Run Output Handler |
| [**updateWorkflowRun**](WorkflowRunsApi.md#updateworkflowrunoperation) | **PATCH** /v1/workflow-runs/{run_id} | Update Workflow Run Handler |
| [**workflowRunCallback**](WorkflowRunsApi.md#workflowruncallbackoperation) | **POST** /v1/workflow-runs/{run_id}/callback | Workflow Run Callback Handler |



## cloneWorkflowRun

> WorkflowRunResponse cloneWorkflowRun(runId, cloneWorkflowRunRequest)

Clone Workflow Run Handler

Clone a started run into a new NOT_STARTED draft.  &#x60;&#x60;include_inputs&#x3D;True&#x60;&#x60; pins the source\&#39;s snapshotted inputs onto the new run; uploads stay in the source\&#39;s &#x60;&#x60;inputs/&#x60;&#x60; and are referenced by path_part_id. No S3 copy. A NOT_STARTED source has no snapshot to pin → 409. The clone is born NOT_STARTED so the user can edit it (PATCH) before pressing Start. It keeps the source\&#39;s publish folder (or takes the workflow\&#39;s) and, while it has one, &#x60;&#x60;auto_publish&#x60;&#x60;; off otherwise. A workflow that is approved, or in or below an approved folder, takes no clone: 409 &#x60;&#x60;sealed&#x60;&#x60;, naming the approved item.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { CloneWorkflowRunOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // CloneWorkflowRunRequest
    cloneWorkflowRunRequest: ...,
  } satisfies CloneWorkflowRunOperationRequest;

  try {
    const data = await api.cloneWorkflowRun(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |
| **cloneWorkflowRunRequest** | [CloneWorkflowRunRequest](CloneWorkflowRunRequest.md) |  | |

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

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


## deleteWorkflowRun

> deleteWorkflowRun(runId)

Delete Workflow Run Handler

Move a terminal or draft workflow run, with everything in it, to trash.  Only its triggerer or an OWNER/ADMIN may (403). 409 while the run is &#x60;&#x60;IN_PROGRESS&#x60;&#x60;. 409 &#x60;&#x60;sealed&#x60;&#x60; while an approved folder above it, or its approved workflow, holds the run, naming that item only to a caller who can read the run; the run\&#39;s own approval does not stop it. Outputs with live published copies do not stop it: the copies stay, and a restore brings the run back. Only purging the run from the trash asks what to do with them.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { DeleteWorkflowRunRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteWorkflowRunRequest;

  try {
    const data = await api.deleteWorkflowRun(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |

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


## getWorkflowRun

> WorkflowRunResponse getWorkflowRun(runId, expectedUserMessageId)

Get Workflow Run Handler

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { GetWorkflowRunRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string (optional)
    expectedUserMessageId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetWorkflowRunRequest;

  try {
    const data = await api.getWorkflowRun(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |
| **expectedUserMessageId** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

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


## getWorkflowRunsSummary

> WorkflowRunSummaryResponse getWorkflowRunsSummary(definitionId, since, until)

Get Workflow Runs Summary Handler

Aggregate workflow-runs health, read-gated and permission-scoped.  Numbers cover only runs under workflows the caller can read (OWNER/ADMIN ⇒ tenant-wide). Windowed metrics default to the last 7 days; the approval backlog and active-definition count are point-in-time.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { GetWorkflowRunsSummaryRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string | Scope all numbers to one workflow (requires read). (optional)
    definitionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // Date | Window start (inclusive). Omit for the endpoint\'s default range. (optional)
    since: 2013-10-20T19:20:30+01:00,
    // Date | Window end. Omit for no explicit upper bound; see the endpoint\'s boundary semantics. (optional)
    until: 2013-10-20T19:20:30+01:00,
  } satisfies GetWorkflowRunsSummaryRequest;

  try {
    const data = await api.getWorkflowRunsSummary(body);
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
| **definitionId** | `string` | Scope all numbers to one workflow (requires read). | [Optional] [Defaults to `undefined`] |
| **since** | `Date` | Window start (inclusive). Omit for the endpoint\&#39;s default range. | [Optional] [Defaults to `undefined`] |
| **until** | `Date` | Window end. Omit for no explicit upper bound; see the endpoint\&#39;s boundary semantics. | [Optional] [Defaults to `undefined`] |

### Return type

[**WorkflowRunSummaryResponse**](WorkflowRunSummaryResponse.md)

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


## listWorkflowRunsForTenant

> PaginatedResponseWorkflowRunResponse listWorkflowRunsForTenant(state, mine, approvableByMe, definitionId, ownerId, sortBy, limit, offset, createdAfter, createdBefore, updatedAfter, updatedBefore, approvalState, includeTagIds, excludeTagIds, sortDir)

List Workflow Runs For Tenant Handler

List runs across every workflow in the tenant, permission-scoped.  The single spine behind the dashboard worklists — the FE composes its tabs from preset filters (&#x60;&#x60;mine&#x60;&#x60; + &#x60;&#x60;state&#x60;&#x60;, and the approval worklist &#x60;&#x60;approval_state&#x3D;pending&#x60;&#x60; + &#x60;&#x60;approvable_by_me&#x60;&#x60;). Visibility follows the same model as the per-definition list: OWNER/ADMIN see all; a USER sees runs under workflows they can read.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { ListWorkflowRunsForTenantRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // Array<WorkflowExecutionState> | Keep only runs in these execution states (repeatable). (optional)
    state: ...,
    // boolean | Only runs the caller created (owner). Overrides owner_id. (optional)
    mine: true,
    // boolean | Only runs the caller may approve (approve-path scoped). Compose with approval_state=pending for the approval worklist. (optional)
    approvableByMe: true,
    // string | Only runs under this workflow definition. (optional)
    definitionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Only runs created by this user. (optional)
    ownerId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // WorkflowRunOrder | Field to sort runs by (default: STARTED_AT) (optional)
    sortBy: ...,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
    // Date | Only items created at or after this timestamp (inclusive) (optional)
    createdAfter: 2013-10-20T19:20:30+01:00,
    // Date | Only items created strictly before this timestamp (optional)
    createdBefore: 2013-10-20T19:20:30+01:00,
    // Date | Only items updated at or after this timestamp (inclusive) (optional)
    updatedAfter: 2013-10-20T19:20:30+01:00,
    // Date | Only items updated strictly before this timestamp (optional)
    updatedBefore: 2013-10-20T19:20:30+01:00,
    // Array<PathPartApprovalState> | Keep only items in these approval states (repeatable): not_required, pending, approved, rejected (changes requested). (optional)
    approvalState: ...,
    // Array<string> | Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). (optional)
    includeTagIds: ...,
    // Array<string> | Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. (optional)
    excludeTagIds: ...,
    // SortDirection | Sort direction (ASC or DESC); overrides the field\'s natural default. Every sort field supports both directions. (optional)
    sortDir: ...,
  } satisfies ListWorkflowRunsForTenantRequest;

  try {
    const data = await api.listWorkflowRunsForTenant(body);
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
| **state** | `Array<WorkflowExecutionState>` | Keep only runs in these execution states (repeatable). | [Optional] |
| **mine** | `boolean` | Only runs the caller created (owner). Overrides owner_id. | [Optional] [Defaults to `false`] |
| **approvableByMe** | `boolean` | Only runs the caller may approve (approve-path scoped). Compose with approval_state&#x3D;pending for the approval worklist. | [Optional] [Defaults to `false`] |
| **definitionId** | `string` | Only runs under this workflow definition. | [Optional] [Defaults to `undefined`] |
| **ownerId** | `string` | Only runs created by this user. | [Optional] [Defaults to `undefined`] |
| **sortBy** | `WorkflowRunOrder` | Field to sort runs by (default: STARTED_AT) | [Optional] [Defaults to `undefined`] [Enum: STARTED_AT, CREATED_AT, COMPLETED_AT] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **createdAfter** | `Date` | Only items created at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **createdBefore** | `Date` | Only items created strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **updatedAfter** | `Date` | Only items updated at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **updatedBefore** | `Date` | Only items updated strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **approvalState** | `Array<PathPartApprovalState>` | Keep only items in these approval states (repeatable): not_required, pending, approved, rejected (changes requested). | [Optional] |
| **includeTagIds** | `Array<string>` | Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). | [Optional] |
| **excludeTagIds** | `Array<string>` | Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. | [Optional] |
| **sortDir** | `SortDirection` | Sort direction (ASC or DESC); overrides the field\&#39;s natural default. Every sort field supports both directions. | [Optional] [Defaults to `undefined`] [Enum: ASC, DESC] |

### Return type

[**PaginatedResponseWorkflowRunResponse**](PaginatedResponseWorkflowRunResponse.md)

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


## publishWorkflowRunOutput

> OutputPublication publishWorkflowRunOutput(runId, documentId, publishOutputRequest)

Publish Workflow Run Output Handler

Publish a run output into a knowledge-base folder as an independent copy.  Copies the output\&#39;s active version, with its citations and approval, into &#x60;&#x60;folder_id&#x60;&#x60; and starts the copy\&#39;s ingestion, charged as an upload. A dashboard output is copied as a dashboard, which is not ingested and is charged nothing: its published version becomes the copy\&#39;s version 1, and chat\&#39;s dashboard search finds the copy. A dashboard with no published version, or with unpublished changes, is refused (409 &#x60;&#x60;dashboard_not_ready&#x60;&#x60;), as approving it is. The run must have ended, &#x60;&#x60;COMPLETED&#x60;&#x60; or &#x60;&#x60;FAILED&#x60;&#x60; (a stopped one too), with the output approved for its active version, or needing no approval (409 &#x60;&#x60;run_not_completed&#x60;&#x60; while it is still going, which may revise the output). A &#x60;&#x60;FAILED&#x60;&#x60; run never asked for approval: where its workflow needs one, an output is published once a person put it up for review and it was approved. A &#x60;&#x60;FAILED&#x60;&#x60; run\&#39;s outputs are never published automatically. The copy keeps the output\&#39;s name, numbered if taken (&#x60;&#x60;报告 (2).docx&#x60;&#x60;). It is owned by the output\&#39;s reviewer while they are a tenant member, else by the tenant owner; a copy of an output that needed no approval is owned by its publisher.  The copy is approved and read-only: it takes the output\&#39;s approval, or, for an output that needed no approval, its publisher\&#39;s. While the copy is live the copy seals the output as an approval would: a write to it is refused with 409 &#x60;&#x60;sealed&#x60;&#x60; naming the output (\&quot;is published; unpublish it first\&quot;), never the copy, unless the output\&#39;s or its run\&#39;s own approval refuses it first (the approval\&#39;s message), and publishing again is refused (409 &#x60;&#x60;already_published&#x60;&#x60;). Unapproving the output, its run or the copy moves the copy to the trash and unlinks it, so the output can be edited and published again. Moving the copy to the trash any other way (its folder, or a folder above it) unlinks it too: a restore brings it back as an ordinary document. An output type no ingestion takes is refused first (400 &#x60;&#x60;bad_request&#x60;&#x60;). A plan with no ingestion left refuses any other output before anything is copied (429 &#x60;&#x60;quota_exceeded&#x60;&#x60;, 403 &#x60;&#x60;feature_not_available&#x60;&#x60;); the refusal is recorded on the output\&#39;s &#x60;&#x60;publication&#x60;&#x60; unless the output was published before (its copy live, or taken down, moved to the trash or purged since) or its publication holds a failure other than a plan refusal, when it is only returned here. 409 &#x60;&#x60;conflict&#x60;&#x60; when concurrent writes took each of the five free names the copy tried; publish again. Requires read on the output and write on the folder, and a person: an agent is refused (403). Approve on the output is not needed; an output that needs approval must be approved first (409 &#x60;&#x60;approval_required&#x60;&#x60;). &#x60;&#x60;document_id&#x60;&#x60; is the output\&#39;s document id.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { PublishWorkflowRunOutputRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string
    documentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // PublishOutputRequest
    publishOutputRequest: ...,
  } satisfies PublishWorkflowRunOutputRequest;

  try {
    const data = await api.publishWorkflowRunOutput(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |
| **documentId** | `string` |  | [Defaults to `undefined`] |
| **publishOutputRequest** | [PublishOutputRequest](PublishOutputRequest.md) |  | |

### Return type

[**OutputPublication**](OutputPublication.md)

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


## resumeWorkflowRun

> WorkflowRunResponse resumeWorkflowRun(runId)

Resume Workflow Run Handler

Continue a FAILED run in place instead of restarting it.  Unlike &#x60;&#x60;retry&#x60;&#x60; (which restarts the agent cold), &#x60;&#x60;resume&#x60;&#x60; loads the run\&#39;s surviving thread history — the checkpoint summary and any persisted partial reply — and re-hydrates &#x60;&#x60;/work/&#x60;&#x60;, so a run that timed out or was stopped near the end finishes from where it left off rather than redoing the work. Same guards and never-started re-arm as retry; triggerer or OWNER/ADMIN only.  Runs in the background — poll &#x60;&#x60;GET /v1/workflow-runs/{run_id}&#x60;&#x60; (also given in the &#x60;&#x60;Location&#x60;&#x60; header) until &#x60;&#x60;execution_state&#x60;&#x60; is COMPLETED or FAILED.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { ResumeWorkflowRunRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies ResumeWorkflowRunRequest;

  try {
    const data = await api.resumeWorkflowRun(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Successful Response |  * Location - Poll this run resource until &#x60;&#x60;execution_state&#x60;&#x60; is COMPLETED or FAILED. <br>  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## retryWorkflowRun

> WorkflowRunResponse retryWorkflowRun(runId)

Retry Workflow Run Handler

Re-run a FAILED run (including a user-stopped one) from scratch.  Restarts the agent cold: flips &#x60;&#x60;FAILED -&gt; IN_PROGRESS&#x60;&#x60; against the run\&#39;s existing snapshot and re-dispatches with empty history. Use &#x60;&#x60;resume&#x60;&#x60; to continue from surviving history instead. 409 if the run is not FAILED (NOT_STARTED/PENDING use Start; COMPLETED is cloned); never-started re-arms. 409 &#x60;&#x60;sealed&#x60;&#x60; if the workflow is approved or sits below an approved folder. Triggerer or OWNER/ADMIN only.  Runs in the background — poll &#x60;&#x60;GET /v1/workflow-runs/{run_id}&#x60;&#x60; (also given in the &#x60;&#x60;Location&#x60;&#x60; header) until &#x60;&#x60;execution_state&#x60;&#x60; is COMPLETED or FAILED.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { RetryWorkflowRunRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies RetryWorkflowRunRequest;

  try {
    const data = await api.retryWorkflowRun(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Successful Response |  * Location - Poll this run resource until &#x60;&#x60;execution_state&#x60;&#x60; is COMPLETED or FAILED. <br>  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## setWorkflowRunApproval

> WorkflowRunResponse setWorkflowRunApproval(runId, setWorkflowRunApprovalRequest)

Set Workflow Run Approval Handler

Approve an entire completed run in one call, or take its approval back.  &#x60;&#x60;approved&#x60;&#x60; approves the output documents under &#x60;&#x60;outputs/&#x60;&#x60; then the run folder. The run must be &#x60;&#x60;COMPLETED&#x60;&#x60; (409 &#x60;&#x60;run_not_completed&#x60;&#x60;) and its definition must have required approval. Send the run\&#39;s &#x60;&#x60;outputs_digest&#x60;&#x60; as the reviewer saw it: if an output was saved, revised, changed or removed since, the call is refused (409 &#x60;&#x60;approval_outputs_changed&#x60;&#x60;, giving the digest now) and nothing changes; a match approves every output awaiting review or never put up for review, each on the version it serves. Without a digest only the outputs pending review are approved. Either way an output approved on another version is approved on the one it serves, also when the run is approved already, whose own approval then stays as it was; and an output with changes requested refuses the approval (409 &#x60;&#x60;conflict&#x60;&#x60;, naming it) until it is approved. A dashboard output with no published version, or with unpublished changes, refuses the approval (409 &#x60;&#x60;dashboard_not_ready&#x60;&#x60;). A run that auto-publishes then publishes its outputs, and the response shows each output\&#39;s publication. &#x60;&#x60;pending&#x60;&#x60; takes an approved run\&#39;s approval back, and its approved outputs\&#39;, moving each live published copy to the trash; it is for OWNER/ADMIN and the run\&#39;s reviewer. A USER caller needs approve access to the run folder (OWNER/ADMIN bypass path permissions). Agents (assumed identities) are refused — approval is human-in-the-loop. &#x60;&#x60;run_id&#x60;&#x60; is the WorkflowRun id.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { SetWorkflowRunApprovalOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // SetWorkflowRunApprovalRequest
    setWorkflowRunApprovalRequest: ...,
  } satisfies SetWorkflowRunApprovalOperationRequest;

  try {
    const data = await api.setWorkflowRunApproval(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |
| **setWorkflowRunApprovalRequest** | [SetWorkflowRunApprovalRequest](SetWorkflowRunApprovalRequest.md) |  | |

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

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


## startWorkflowRun

> WorkflowRunResponse startWorkflowRun(runId, startWorkflowRunRequest)

Start Workflow Run Handler

Flip a NOT_STARTED run to IN_PROGRESS and dispatch its agent run.  Idempotent on IN_PROGRESS (returns the row). Terminal states → 409. Inputs still ingesting or in a failed terminal state → 409. A run of a workflow that is approved, or sits below an approved folder → 409 &#x60;&#x60;sealed&#x60;&#x60;, before anything is charged. The snapshot is built at this point (KB DOCUMENTs resolve to active versions, uploaded DVs are walked from inputs/, KB FOLDERs stay live).  The body is optional; &#x60;&#x60;user_message&#x60;&#x60; (when sent) is pinned into the snapshot and shown in the run thread (see &#x60;&#x60;StartWorkflowRunRequest&#x60;&#x60;).  The run executes in the background — poll &#x60;&#x60;GET /v1/workflow-runs/{run_id}&#x60;&#x60; (also given in the &#x60;&#x60;Location&#x60;&#x60; header) until &#x60;&#x60;execution_state&#x60;&#x60; is COMPLETED or FAILED. There is no completion webhook.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { StartWorkflowRunOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // StartWorkflowRunRequest (optional)
    startWorkflowRunRequest: ...,
  } satisfies StartWorkflowRunOperationRequest;

  try {
    const data = await api.startWorkflowRun(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |
| **startWorkflowRunRequest** | [StartWorkflowRunRequest](StartWorkflowRunRequest.md) |  | [Optional] |

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Successful Response |  * Location - Poll this run resource until &#x60;&#x60;execution_state&#x60;&#x60; is COMPLETED or FAILED. <br>  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## stopWorkflowRun

> WorkflowRunResponse stopWorkflowRun(runId)

Stop Workflow Run Handler

Stop a running workflow run, terminalizing it so its thread un-bricks.  Marks the run &#x60;&#x60;FAILED&#x60;&#x60; (\&quot;Stopped by user\&quot;) with a pure DB write (no Temporal dependency, so it also recovers a run stranded &#x60;&#x60;IN_PROGRESS&#x60;&#x60; by a lost cancel callback), then best-effort revokes the streaming reply\&#39;s lease and cancels the Temporal workflow. Redis blocks new fragments while the runner saves interrupted responses. The finalizer publishes the committed outcome.  Idempotent: a terminal or not-yet-started run is returned unchanged (the &#x60;&#x60;mark_run_stopped&#x60;&#x60; guard + the callback\&#39;s &#x60;&#x60;already_terminal&#x60;&#x60; no-op keep a real completion landing concurrently safe).

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { StopWorkflowRunRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies StopWorkflowRunRequest;

  try {
    const data = await api.stopWorkflowRun(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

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


## unpublishWorkflowRunOutput

> unpublishWorkflowRunOutput(runId, documentId)

Unpublish Workflow Run Output Handler

Unpublish a run output: it goes back to approved, or to unpublished.  An output that needs no approval goes back to unpublished. Moves the output\&#39;s live published copy to the trash and unlinks it, as unapproving the copy does, but leaves the output\&#39;s approval in place, so it can be published again (charged again). Unapproving the output, its run or the copy unpublishes too. Needs a person (agents get 403) who can read the output and is OWNER/ADMIN, has approve on the output, or is the copy\&#39;s reviewer (the output\&#39;s approver, or the publisher of an output that needed no approval) or its publisher, who need no approve grant. 404 when the document is not an output of the run; 403 before 409 &#x60;&#x60;conflict&#x60;&#x60; when the output has no copy (never published, or its copy was taken down or moved to the trash); 409 &#x60;&#x60;sealed&#x60;&#x60; when an approved folder holds the copy. &#x60;&#x60;document_id&#x60;&#x60; is the output\&#39;s document id.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { UnpublishWorkflowRunOutputRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string
    documentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies UnpublishWorkflowRunOutputRequest;

  try {
    const data = await api.unpublishWorkflowRunOutput(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |
| **documentId** | `string` |  | [Defaults to `undefined`] |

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


## updateWorkflowRun

> WorkflowRunResponse updateWorkflowRun(runId, updateWorkflowRunRequest)

Update Workflow Run Handler

Edit a draft (NOT_STARTED or PENDING) run\&#39;s KB scope, name, auto_start, user_message, publish folder or auto_publish.  Every body field is optional but at least one must be present. The run must be &#x60;&#x60;NOT_STARTED&#x60;&#x60; or &#x60;&#x60;PENDING&#x60;&#x60; (409 otherwise). Caller must be the triggerer or OWNER/ADMIN (403 otherwise). A name collision with a sibling run under the same definition\&#39;s &#x60;&#x60;runs/&#x60;&#x60; folder maps to a 409 via &#x60;&#x60;IntegrityError&#x60;&#x60; translation.  Arming &#x60;&#x60;auto_start&#x60;&#x60; on a run that is already &#x60;&#x60;NOT_STARTED&#x60;&#x60; (its inputs have settled) dispatches it immediately — the run would otherwise never receive an ingestion-completion hook to start it. A &#x60;&#x60;PENDING&#x60;&#x60; run is left to auto-advance when its uploads finish.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { UpdateWorkflowRunOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // UpdateWorkflowRunRequest
    updateWorkflowRunRequest: ...,
  } satisfies UpdateWorkflowRunOperationRequest;

  try {
    const data = await api.updateWorkflowRun(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |
| **updateWorkflowRunRequest** | [UpdateWorkflowRunRequest](UpdateWorkflowRunRequest.md) |  | |

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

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


## workflowRunCallback

> WorkflowCallbackResponse workflowRunCallback(runId, workflowRunCallbackRequest)

Workflow Run Callback Handler

Terminal-state write seam for the in-process agent runner.  The gating Temporal activities &#x60;&#x60;mark_run_completed_activity&#x60;&#x60; and &#x60;&#x60;mark_run_failed_activity&#x60;&#x60; authenticate as the triggering user (via &#x60;&#x60;assume_user&#x60;&#x60;) and POST here. Only the user who triggered the run (or OWNER/ADMIN) may write its terminal state. The handler is idempotent: a callback against an already-terminal row returns &#x60;&#x60;already_terminal&#x60;&#x60; and the activity-level retry treats it as a no-op.  The terminal write notifies the run\&#39;s stakeholders in the same transaction (see &#x60;&#x60;api.services.workflow_run_notifications&#x60;&#x60;); mail goes out after commit and is retried by the notification sweep, so it never fails the callback.  A completed run that auto-publishes then publishes its outputs; a repeated callback repeats that, which publishes only what is still unpublished.

### Example

```ts
import {
  Configuration,
  WorkflowRunsApi,
} from '@knowledge-stack/ksapi';
import type { WorkflowRunCallbackOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkflowRunsApi(config);

  const body = {
    // string
    runId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // WorkflowRunCallbackRequest
    workflowRunCallbackRequest: ...,
  } satisfies WorkflowRunCallbackOperationRequest;

  try {
    const data = await api.workflowRunCallback(body);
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
| **runId** | `string` |  | [Defaults to `undefined`] |
| **workflowRunCallbackRequest** | [WorkflowRunCallbackRequest](WorkflowRunCallbackRequest.md) |  | |

### Return type

[**WorkflowCallbackResponse**](WorkflowCallbackResponse.md)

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

