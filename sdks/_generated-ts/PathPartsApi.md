# PathPartsApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**appendPathPartEvent**](PathPartsApi.md#appendpathpartevent) | **POST** /v1/path-parts/{path_part_id}/events | Append Path Part Event Handler |
| [**bulkRemovePathPartTags**](PathPartsApi.md#bulkremovepathparttags) | **DELETE** /v1/path-parts/{path_part_id}/tags | Bulk Remove Path Part Tags Handler |
| [**checkPathPartAccess**](PathPartsApi.md#checkpathpartaccess) | **GET** /v1/path-parts/{path_part_id}/access-check | Check Path Part Access Handler |
| [**getPathPart**](PathPartsApi.md#getpathpart) | **GET** /v1/path-parts/{path_part_id} | Get Path Part Handler |
| [**getPathPartAncestry**](PathPartsApi.md#getpathpartancestry) | **GET** /v1/path-parts/{path_part_id}/ancestry | Get Path Part Ancestry Handler |
| [**getPathPartSubtreeChunks**](PathPartsApi.md#getpathpartsubtreechunks) | **GET** /v1/path-parts/{path_part_id}/subtree_chunks | Get Path Part Subtree Chunks Handler |
| [**getPathPartTags**](PathPartsApi.md#getpathparttags) | **GET** /v1/path-parts/{path_part_id}/tags | Get Path Part Tags Handler |
| [**listPathPartEvents**](PathPartsApi.md#listpathpartevents) | **GET** /v1/path-parts/{path_part_id}/events | List Path Part Events Handler |
| [**listPathParts**](PathPartsApi.md#listpathparts) | **GET** /v1/path-parts | List Path Parts Handler |
| [**reorderPathPart**](PathPartsApi.md#reorderpathpartoperation) | **POST** /v1/path-parts/{path_part_id}/reorder | Reorder Path Part Handler |
| [**setPathPartTags**](PathPartsApi.md#setpathparttags) | **POST** /v1/path-parts/{path_part_id}/tags | Set Path Part Tags Handler |
| [**transferPathPartOwner**](PathPartsApi.md#transferpathpartowner) | **PUT** /v1/path-parts/{path_part_id}/owner | Transfer Path Part Owner Handler |



## appendPathPartEvent

> EventResponse appendPathPartEvent(pathPartId, appendEventRequest)

Append Path Part Event Handler

Record an event for a subject path_part from the frontend.  Auth: caller must hold &#x60;&#x60;can_write&#x60;&#x60; on the subject\&#39;s materialized_path (OWNER/ADMIN bypass). Server stamps &#x60;&#x60;actor_user_id&#x60;&#x60; from the caller\&#39;s identity — callers cannot impersonate other users on the audit trail.  &#x60;&#x60;kind&#x60;&#x60; is free-form text but reserved server namespaces (&#x60;&#x60;workflow.&#x60;&#x60;, &#x60;&#x60;document.&#x60;&#x60;, &#x60;&#x60;folder.&#x60;&#x60;, &#x60;&#x60;permission.&#x60;&#x60;, &#x60;&#x60;connector.&#x60;&#x60;, &#x60;&#x60;query.&#x60;&#x60;, &#x60;&#x60;auth.&#x60;&#x60;, &#x60;&#x60;tenant.&#x60;&#x60;) are rejected at 422 so clients cannot forge server-emitted audit events. Clients should namespace under &#x60;&#x60;client.*&#x60;&#x60;. &#x60;&#x60;payload&#x60;&#x60; is capped at 64KB encoded JSON.

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { AppendPathPartEventRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // AppendEventRequest
    appendEventRequest: ...,
  } satisfies AppendPathPartEventRequest;

  try {
    const data = await api.appendPathPartEvent(body);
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
| **pathPartId** | `string` |  | [Defaults to `undefined`] |
| **appendEventRequest** | [AppendEventRequest](AppendEventRequest.md) |  | |

### Return type

[**EventResponse**](EventResponse.md)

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


## bulkRemovePathPartTags

> PathPartTagsResponse bulkRemovePathPartTags(pathPartId, bulkTagRequest)

Bulk Remove Path Part Tags Handler

Bulk remove tags from a path part.  Silently ignores tags that aren\&#39;t attached. Requires write permission on the target path part.

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { BulkRemovePathPartTagsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // BulkTagRequest
    bulkTagRequest: ...,
  } satisfies BulkRemovePathPartTagsRequest;

  try {
    const data = await api.bulkRemovePathPartTags(body);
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
| **pathPartId** | `string` |  | [Defaults to `undefined`] |
| **bulkTagRequest** | [BulkTagRequest](BulkTagRequest.md) |  | |

### Return type

[**PathPartTagsResponse**](PathPartTagsResponse.md)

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


## checkPathPartAccess

> AccessCheckResponse checkPathPartAccess(pathPartId, userId, action)

Check Path Part Access Handler

Explain whether &#x60;&#x60;user_id&#x60;&#x60; has &#x60;&#x60;action&#x60;&#x60; on a path part.  ADMIN/OWNER or scoped-manager introspection: resolves the target user\&#39;s effective permissions and reports the decision plus the reason (the matching grant path, or a role bypass). OWNER/ADMIN targets bypass path checks by role, so they are always allowed.  404 if the path part does not exist or the target user is not a member of this tenant.

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { CheckPathPartAccessRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | The user whose access is being explained
    userId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // PermissionAction | Independent action to check: read, write, delete, approve, or grant_permissions (optional)
    action: ...,
  } satisfies CheckPathPartAccessRequest;

  try {
    const data = await api.checkPathPartAccess(body);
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
| **pathPartId** | `string` |  | [Defaults to `undefined`] |
| **userId** | `string` | The user whose access is being explained | [Defaults to `undefined`] |
| **action** | `PermissionAction` | Independent action to check: read, write, delete, approve, or grant_permissions | [Optional] [Defaults to `undefined`] [Enum: read, write, delete, approve, grant_permissions] |

### Return type

[**AccessCheckResponse**](AccessCheckResponse.md)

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


## getPathPart

> PathPartResponse getPathPart(pathPartId)

Get Path Part Handler

Get a path part by its ID.  Returns the path part with its attached tag IDs.

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { GetPathPartRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetPathPartRequest;

  try {
    const data = await api.getPathPart(body);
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
| **pathPartId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**PathPartResponse**](PathPartResponse.md)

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


## getPathPartAncestry

> AncestryResponse getPathPartAncestry(pathPartId)

Get Path Part Ancestry Handler

Get the full ancestry chain for a path part (root to leaf, inclusive).  Returns all ancestors from the root down to and including the target path part. Authorization is checked on the leaf — if the user can read the leaf, they can navigate its ancestors.

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { GetPathPartAncestryRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetPathPartAncestryRequest;

  try {
    const data = await api.getPathPartAncestry(body);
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
| **pathPartId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**AncestryResponse**](AncestryResponse.md)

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


## getPathPartSubtreeChunks

> SubtreeChunksResponse getPathPartSubtreeChunks(pathPartId, includeChunks)

Get Path Part Subtree Chunks Handler

Resolve hierarchy metadata for chunk, table, skill and dashboard points in this subtree.  Groups include the root itself when it has a point. Use point_ids for Qdrant updates; chunk_ids remains the chunk-only subset for existing clients. Restore repair sets include_chunks&#x3D;false to avoid rewriting document chunks.

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { GetPathPartSubtreeChunksRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // boolean | Include document chunks; false resolves table/skill/dashboard cards only (optional)
    includeChunks: true,
  } satisfies GetPathPartSubtreeChunksRequest;

  try {
    const data = await api.getPathPartSubtreeChunks(body);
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
| **pathPartId** | `string` |  | [Defaults to `undefined`] |
| **includeChunks** | `boolean` | Include document chunks; false resolves table/skill/dashboard cards only | [Optional] [Defaults to `true`] |

### Return type

[**SubtreeChunksResponse**](SubtreeChunksResponse.md)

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


## getPathPartTags

> PathPartTagsResponse getPathPartTags(pathPartId, includeInherited)

Get Path Part Tags Handler

Get tags for a path part.  When include_inherited&#x3D;False (default), returns only directly-attached tags. When include_inherited&#x3D;True, walks the ancestor chain and returns the deduplicated union of tags from all ancestors (including the path part itself).

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { GetPathPartTagsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // boolean | Include tags inherited from ancestor path parts (optional)
    includeInherited: true,
  } satisfies GetPathPartTagsRequest;

  try {
    const data = await api.getPathPartTags(body);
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
| **pathPartId** | `string` |  | [Defaults to `undefined`] |
| **includeInherited** | `boolean` | Include tags inherited from ancestor path parts | [Optional] [Defaults to `false`] |

### Return type

[**PathPartTagsResponse**](PathPartTagsResponse.md)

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


## listPathPartEvents

> PaginatedResponseEventResponse listPathPartEvents(pathPartId, kind, recursive, includeChurn, limit, offset, since, until)

List Path Part Events Handler

List events anchored to a specific path_part subject.  Subject permission is enforced via the existing &#x60;&#x60;PathPermissionService&#x60;&#x60; — caller must have &#x60;&#x60;can_read&#x60;&#x60; on the subject\&#39;s materialized_path (OWNER/ADMIN bypass). Events are ordered newest-first by &#x60;&#x60;ts&#x60;&#x60; and paginated.  When &#x60;&#x60;recursive&#x3D;True&#x60;&#x60;, events on any descendant of the subject are included — useful for \&quot;all events under this folder\&quot; or \&quot;all events under this workflow definition\&quot;.  By default the feed collapses intra-document churn to match the tenant-wide admin view; pass &#x60;&#x60;include_churn&#x3D;True&#x60;&#x60; for the complete forensic feed (the agent\&#39;s &#x60;&#x60;list_events&#x60;&#x60; tool does this).

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { ListPathPartEventsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Filter to a single event kind (optional)
    kind: kind_example,
    // boolean | Include events from descendant path_parts as well as the subject itself (optional)
    recursive: true,
    // boolean | Include intra-document churn hidden by default (raw chunk/section edits, version-metadata updates, and the v0 version-created row). Off by default so one upload / one logical edit shows as one event; ignored when an explicit kind is set. (optional)
    includeChurn: true,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
    // Date | Window start (inclusive). Omit for the endpoint\'s default range. (optional)
    since: 2013-10-20T19:20:30+01:00,
    // Date | Window end. Omit for no explicit upper bound; see the endpoint\'s boundary semantics. (optional)
    until: 2013-10-20T19:20:30+01:00,
  } satisfies ListPathPartEventsRequest;

  try {
    const data = await api.listPathPartEvents(body);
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
| **pathPartId** | `string` |  | [Defaults to `undefined`] |
| **kind** | `string` | Filter to a single event kind | [Optional] [Defaults to `undefined`] |
| **recursive** | `boolean` | Include events from descendant path_parts as well as the subject itself | [Optional] [Defaults to `false`] |
| **includeChurn** | `boolean` | Include intra-document churn hidden by default (raw chunk/section edits, version-metadata updates, and the v0 version-created row). Off by default so one upload / one logical edit shows as one event; ignored when an explicit kind is set. | [Optional] [Defaults to `false`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **since** | `Date` | Window start (inclusive). Omit for the endpoint\&#39;s default range. | [Optional] [Defaults to `undefined`] |
| **until** | `Date` | Window end. Omit for no explicit upper bound; see the endpoint\&#39;s boundary semantics. | [Optional] [Defaults to `undefined`] |

### Return type

[**PaginatedResponseEventResponse**](PaginatedResponseEventResponse.md)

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


## listPathParts

> PaginatedResponsePathPartResponse listPathParts(parentPathId, maxDepth, sortOrder, pdoId, limit, offset, createdAfter, createdBefore, updatedAfter, updatedBefore, sortDir)

List Path Parts Handler

List path parts under a parent with traversal.  This is a generic endpoint for traversing the path hierarchy. It returns the navigable, container-like nodes of the tree: FOLDER, WORKFLOW_DEFINITION, and WORKFLOW_RUN path parts.  - If parent_path_id is not provided, lists contents of the root folder. - max_depth controls how deep to traverse (1 &#x3D; direct children only). - sort_order controls the ordering: LOGICAL (linked-list), NAME, UPDATED_AT, CREATED_AT.  For listing folder contents that includes documents with enriched metadata, use GET /folders/{folder_id}/contents instead.  Timestamp filters restrict discovery to readable /shared and personal paths for every role. Unfiltered browsing retains ordinary read access.  A PDO ID selects one path part across the tenant, including document and version nodes. This exact lookup cannot be combined with a parent or timestamp filter. The response remains paginated.

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { ListPathPartsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string | Parent PathPart ID (defaults to root) (optional)
    parentPathId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | Maximum depth to traverse (1 = direct children, default: 1) (optional)
    maxDepth: 56,
    // PathOrder | Sort order for results (default: LOGICAL) (optional)
    sortOrder: ...,
    // string | Look up one path part by its PDO ID (optional)
    pdoId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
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
    // SortDirection | Sort direction (ASC or DESC); overrides the field\'s natural default. Every sort field supports both directions. (optional)
    sortDir: ...,
  } satisfies ListPathPartsRequest;

  try {
    const data = await api.listPathParts(body);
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
| **parentPathId** | `string` | Parent PathPart ID (defaults to root) | [Optional] [Defaults to `undefined`] |
| **maxDepth** | `number` | Maximum depth to traverse (1 &#x3D; direct children, default: 1) | [Optional] [Defaults to `1`] |
| **sortOrder** | `PathOrder` | Sort order for results (default: LOGICAL) | [Optional] [Defaults to `undefined`] [Enum: LOGICAL, NAME, UPDATED_AT, CREATED_AT] |
| **pdoId** | `string` | Look up one path part by its PDO ID | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **createdAfter** | `Date` | Only items created at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **createdBefore** | `Date` | Only items created strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **updatedAfter** | `Date` | Only items updated at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **updatedBefore** | `Date` | Only items updated strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **sortDir** | `SortDirection` | Sort direction (ASC or DESC); overrides the field\&#39;s natural default. Every sort field supports both directions. | [Optional] [Defaults to `undefined`] [Enum: ASC, DESC] |

### Return type

[**PaginatedResponsePathPartResponse**](PaginatedResponsePathPartResponse.md)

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


## reorderPathPart

> PathPartResponse reorderPathPart(pathPartId, reorderPathPartRequest)

Reorder Path Part Handler

Reorder a path part within its sibling list.  The left-nav order follows the path_part sibling linked list: one per-parent chain shared by everyone in the tenant. Moving is confined to the node\&#39;s current parent; use the folder/document move endpoints to change parents.

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { ReorderPathPartOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // ReorderPathPartRequest
    reorderPathPartRequest: ...,
  } satisfies ReorderPathPartOperationRequest;

  try {
    const data = await api.reorderPathPart(body);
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
| **pathPartId** | `string` |  | [Defaults to `undefined`] |
| **reorderPathPartRequest** | [ReorderPathPartRequest](ReorderPathPartRequest.md) |  | |

### Return type

[**PathPartResponse**](PathPartResponse.md)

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


## setPathPartTags

> PathPartTagsResponse setPathPartTags(pathPartId, bulkTagRequest)

Set Path Part Tags Handler

Set tags on a path part, replacing any existing tags.  The provided tag_ids become the complete tag set for the path part. Tags not in the list are removed; missing tags are added. An empty list clears all tags. Returns 400 if any tag_id doesn\&#39;t exist (FK violation). Requires write permission on the target path part.

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { SetPathPartTagsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // BulkTagRequest
    bulkTagRequest: ...,
  } satisfies SetPathPartTagsRequest;

  try {
    const data = await api.setPathPartTags(body);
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
| **pathPartId** | `string` |  | [Defaults to `undefined`] |
| **bulkTagRequest** | [BulkTagRequest](BulkTagRequest.md) |  | |

### Return type

[**PathPartTagsResponse**](PathPartTagsResponse.md)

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


## transferPathPartOwner

> TransferOwnerResponse transferPathPartOwner(pathPartId, transferOwnerRequest)

Transfer Path Part Owner Handler

Transfer ownership of a shared path_part to another tenant member.  Allowed for the current owner or a tenant ADMIN/OWNER. Personal items (under /users/{uid}) and system-managed items cannot be transferred.

### Example

```ts
import {
  Configuration,
  PathPartsApi,
} from '@knowledge-stack/ksapi';
import type { TransferPathPartOwnerRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // TransferOwnerRequest
    transferOwnerRequest: ...,
  } satisfies TransferPathPartOwnerRequest;

  try {
    const data = await api.transferPathPartOwner(body);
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
| **pathPartId** | `string` |  | [Defaults to `undefined`] |
| **transferOwnerRequest** | [TransferOwnerRequest](TransferOwnerRequest.md) |  | |

### Return type

[**TransferOwnerResponse**](TransferOwnerResponse.md)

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

