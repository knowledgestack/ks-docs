# TrashApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**bulkPermanentlyDeleteTrash**](TrashApi.md#bulkpermanentlydeletetrash) | **POST** /v1/trash/bulk-delete | Bulk Permanently Delete Trash Handler |
| [**bulkRestoreTrash**](TrashApi.md#bulkrestoretrash) | **POST** /v1/trash/bulk-restore | Bulk Restore Trash Handler |
| [**getTrashItem**](TrashApi.md#gettrashitem) | **GET** /v1/trash/{path_part_id} | Get Trash Item Handler |
| [**listTrash**](TrashApi.md#listtrash) | **GET** /v1/trash | List Trash Handler |
| [**permanentlyDeleteTrashItem**](TrashApi.md#permanentlydeletetrashitem) | **DELETE** /v1/trash/{path_part_id} | Permanently Delete Trash Item Handler |
| [**restoreTrashItem**](TrashApi.md#restoretrashitem) | **POST** /v1/trash/{path_part_id}/restore | Restore Trash Item Handler |



## bulkPermanentlyDeleteTrash

> BulkOperationResponse bulkPermanentlyDeleteTrash(bulkTrashRequest)

Bulk Permanently Delete Trash Handler

Permanently delete the selected trashed objects (by PDO id), per item.  An object not visible in the caller\&#39;s trash scope lands in &#x60;&#x60;failed&#x60;&#x60; as &#x60;&#x60;not_found&#x60;&#x60;. One holding run outputs with live published copies outside it is purged when &#x60;&#x60;published_copies&#x60;&#x60; says what to do with them (&#x60;&#x60;keep&#x60;&#x60; or &#x60;&#x60;delete&#x60;&#x60;, as on the single purge); without it, it lands as &#x60;&#x60;has_published_copy&#x60;&#x60; with the copies listed in its &#x60;&#x60;published_copies&#x60;&#x60;. When &#x60;&#x60;delete&#x60;&#x60; cannot move a copy to the trash it lands as &#x60;&#x60;forbidden&#x60;&#x60;, &#x60;&#x60;sealed&#x60;&#x60; or &#x60;&#x60;checked_out&#x60;&#x60;. The rest are hard-deleted and their Qdrant points purged.

### Example

```ts
import {
  Configuration,
  TrashApi,
} from '@knowledge-stack/ksapi';
import type { BulkPermanentlyDeleteTrashRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new TrashApi(config);

  const body = {
    // BulkTrashRequest
    bulkTrashRequest: ...,
  } satisfies BulkPermanentlyDeleteTrashRequest;

  try {
    const data = await api.bulkPermanentlyDeleteTrash(body);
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
| **bulkTrashRequest** | [BulkTrashRequest](BulkTrashRequest.md) |  | |

### Return type

[**BulkOperationResponse**](BulkOperationResponse.md)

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


## bulkRestoreTrash

> BulkOperationResponse bulkRestoreTrash(bulkTrashRequest)

Bulk Restore Trash Handler

Restore the selected trashed objects (by PDO id), reporting per item.  An object not visible in the caller\&#39;s trash scope lands in &#x60;&#x60;failed&#x60;&#x60; as &#x60;&#x60;not_found&#x60;&#x60;; a live name collision at the original location that auto-rename cannot resolve lands as &#x60;&#x60;name_conflict&#x60;&#x60;.

### Example

```ts
import {
  Configuration,
  TrashApi,
} from '@knowledge-stack/ksapi';
import type { BulkRestoreTrashRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new TrashApi(config);

  const body = {
    // BulkTrashRequest
    bulkTrashRequest: ...,
  } satisfies BulkRestoreTrashRequest;

  try {
    const data = await api.bulkRestoreTrash(body);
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
| **bulkTrashRequest** | [BulkTrashRequest](BulkTrashRequest.md) |  | |

### Return type

[**BulkOperationResponse**](BulkOperationResponse.md)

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


## getTrashItem

> TrashItemDetailResponse getTrashItem(pathPartId)

Get Trash Item Handler

Fetch a single trash root, with a preview URL for DOCUMENT items.

### Example

```ts
import {
  Configuration,
  TrashApi,
} from '@knowledge-stack/ksapi';
import type { GetTrashItemRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new TrashApi(config);

  const body = {
    // string | Trashed PathPart ID
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetTrashItemRequest;

  try {
    const data = await api.getTrashItem(body);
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
| **pathPartId** | `string` | Trashed PathPart ID | [Defaults to `undefined`] |

### Return type

[**TrashItemDetailResponse**](TrashItemDetailResponse.md)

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


## listTrash

> PaginatedResponseTrashItemResponse listTrash(sortOrder, deletedBy, partType, ownerId, limit, offset, createdAfter, createdBefore, updatedAfter, updatedBefore, sortDir)

List Trash Handler

List top-level trash items visible to the caller.

### Example

```ts
import {
  Configuration,
  TrashApi,
} from '@knowledge-stack/ksapi';
import type { ListTrashRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new TrashApi(config);

  const body = {
    // PathOrder | Sort order (default: LOGICAL = deletion recency) (optional)
    sortOrder: ...,
    // string | Filter to items deleted by this user (optional)
    deletedBy: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // Array<PartType> | Filter to these path-part types (folders, documents, ...) (optional)
    partType: ...,
    // string | Filter to items owned (created) by this user (optional)
    ownerId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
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
  } satisfies ListTrashRequest;

  try {
    const data = await api.listTrash(body);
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
| **sortOrder** | `PathOrder` | Sort order (default: LOGICAL &#x3D; deletion recency) | [Optional] [Defaults to `undefined`] [Enum: LOGICAL, NAME, UPDATED_AT, CREATED_AT] |
| **deletedBy** | `string` | Filter to items deleted by this user | [Optional] [Defaults to `undefined`] |
| **partType** | `Array<PartType>` | Filter to these path-part types (folders, documents, ...) | [Optional] |
| **ownerId** | `string` | Filter to items owned (created) by this user | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **createdAfter** | `Date` | Only items created at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **createdBefore** | `Date` | Only items created strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **updatedAfter** | `Date` | Only items updated at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **updatedBefore** | `Date` | Only items updated strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **sortDir** | `SortDirection` | Sort direction (ASC or DESC); overrides the field\&#39;s natural default. Every sort field supports both directions. | [Optional] [Defaults to `undefined`] [Enum: ASC, DESC] |

### Return type

[**PaginatedResponseTrashItemResponse**](PaginatedResponseTrashItemResponse.md)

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


## permanentlyDeleteTrashItem

> permanentlyDeleteTrashItem(pathPartId, publishedCopies)

Permanently Delete Trash Item Handler

Permanently delete a top-level trash item.  When run outputs inside it have live published copies outside it, the caller chooses with &#x60;&#x60;published_copies&#x60;&#x60;: &#x60;&#x60;keep&#x60;&#x60; leaves the copies in the knowledge base without their link to the run, &#x60;&#x60;delete&#x60;&#x60; moves them to the trash too. Without a choice: 409 &#x60;&#x60;has_published_copy&#x60;&#x60;, whose &#x60;&#x60;published_copies&#x60;&#x60; lists each copy the caller can open (where it is and its output) and counts the rest. When &#x60;&#x60;delete&#x60;&#x60; cannot move a copy to the trash, the request fails with that copy\&#39;s error (403, 409 &#x60;&#x60;sealed&#x60;&#x60;, or 409 &#x60;&#x60;conflict&#x60;&#x60; for another person\&#39;s checkout) and nothing is deleted. A copy already in the trash never asks.

### Example

```ts
import {
  Configuration,
  TrashApi,
} from '@knowledge-stack/ksapi';
import type { PermanentlyDeleteTrashItemRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new TrashApi(config);

  const body = {
    // string | Trashed PathPart ID
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // PublishedCopiesChoice | What a permanent delete does with the live published copies of the run outputs it removes: \'keep\' leaves them in the knowledge base as they are, without their link to the run; \'delete\' moves them to the trash as the caller. Needed only when there are any: without it the request is refused with 409 \'has_published_copy\', whose \'published_copies\' lists them. (optional)
    publishedCopies: ...,
  } satisfies PermanentlyDeleteTrashItemRequest;

  try {
    const data = await api.permanentlyDeleteTrashItem(body);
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
| **pathPartId** | `string` | Trashed PathPart ID | [Defaults to `undefined`] |
| **publishedCopies** | `PublishedCopiesChoice` | What a permanent delete does with the live published copies of the run outputs it removes: \&#39;keep\&#39; leaves them in the knowledge base as they are, without their link to the run; \&#39;delete\&#39; moves them to the trash as the caller. Needed only when there are any: without it the request is refused with 409 \&#39;has_published_copy\&#39;, whose \&#39;published_copies\&#39; lists them. | [Optional] [Defaults to `undefined`] [Enum: keep, delete] |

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


## restoreTrashItem

> restoreTrashItem(pathPartId)

Restore Trash Item Handler

Restore a top-level trash item.

### Example

```ts
import {
  Configuration,
  TrashApi,
} from '@knowledge-stack/ksapi';
import type { RestoreTrashItemRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new TrashApi(config);

  const body = {
    // string | Trashed PathPart ID
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies RestoreTrashItemRequest;

  try {
    const data = await api.restoreTrashItem(body);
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
| **pathPartId** | `string` | Trashed PathPart ID | [Defaults to `undefined`] |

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

