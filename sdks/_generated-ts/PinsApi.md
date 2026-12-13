# PinsApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**listPins**](PinsApi.md#listpins) | **GET** /v1/pins | List Pins Handler |
| [**pinPathPart**](PinsApi.md#pinpathpart) | **PUT** /v1/pins/{path_part_id} | Pin Path Part Handler |
| [**unpinPathPart**](PinsApi.md#unpinpathpart) | **DELETE** /v1/pins/{path_part_id} | Unpin Path Part Handler |



## listPins

> PaginatedResponseListedItem listPins(partType, limit, offset, sortDir)

List Pins Handler

List the caller\&#39;s pinned items, oldest pinned first.  Each item is its type\&#39;s listing response, as in folder contents, with &#x60;pinned_at&#x60; set. Pins are personal: each member sees only their own. A pin whose item is in the trash, or that the caller can no longer read, is left out (and not counted) until the item is restored or access returns.

### Example

```ts
import {
  Configuration,
  PinsApi,
} from '@knowledge-stack/ksapi';
import type { ListPinsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PinsApi(config);

  const body = {
    // Array<PinnablePartType> | Keep only pins of these item types; repeat the parameter to select several (default: every pinnable type) (optional)
    partType: ...,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
    // SortDirection | Sort direction (ASC or DESC); overrides the field\'s natural default. Every sort field supports both directions. (optional)
    sortDir: ...,
  } satisfies ListPinsRequest;

  try {
    const data = await api.listPins(body);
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
| **partType** | `Array<PinnablePartType>` | Keep only pins of these item types; repeat the parameter to select several (default: every pinnable type) | [Optional] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **sortDir** | `SortDirection` | Sort direction (ASC or DESC); overrides the field\&#39;s natural default. Every sort field supports both directions. | [Optional] [Defaults to `undefined`] [Enum: ASC, DESC] |

### Return type

[**PaginatedResponseListedItem**](PaginatedResponseListedItem.md)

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


## pinPathPart

> pinPathPart(pathPartId)

Pin Path Part Handler

Pin an item for the caller; pinning it again is a no-op.  Folders, documents, threads, workflow definitions and runs, data sources and their schemas/tables, API connections, skills and mail can be pinned; other nodes return 400. Requires read access (403); a missing or trashed item returns 404.

### Example

```ts
import {
  Configuration,
  PinsApi,
} from '@knowledge-stack/ksapi';
import type { PinPathPartRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PinsApi(config);

  const body = {
    // string | PathPart ID of the item to pin
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies PinPathPartRequest;

  try {
    const data = await api.pinPathPart(body);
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
| **pathPartId** | `string` | PathPart ID of the item to pin | [Defaults to `undefined`] |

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


## unpinPathPart

> unpinPathPart(pathPartId)

Unpin Path Part Handler

Unpin an item for the caller.  Always 204: unpinning an item that is not pinned, gone, or no longer readable succeeds, and only the caller\&#39;s own pin is removed.

### Example

```ts
import {
  Configuration,
  PinsApi,
} from '@knowledge-stack/ksapi';
import type { UnpinPathPartRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PinsApi(config);

  const body = {
    // string | PathPart ID of the item to unpin
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies UnpinPathPartRequest;

  try {
    const data = await api.unpinPathPart(body);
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
| **pathPartId** | `string` | PathPart ID of the item to unpin | [Defaults to `undefined`] |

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

