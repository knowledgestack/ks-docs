# MemoryApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createMemoryEntry**](MemoryApi.md#creatememoryentry) | **POST** /v1/memory/entries | Create Memory Entry Handler |
| [**forgetMemoryEntry**](MemoryApi.md#forgetmemoryentry) | **DELETE** /v1/memory/entries/{memory_id} | Forget Memory Entry Handler |
| [**getMemoryEntry**](MemoryApi.md#getmemoryentry) | **GET** /v1/memory/entries/{memory_id} | Get Memory Entry Handler |
| [**searchMemories**](MemoryApi.md#searchmemories) | **POST** /v1/memory/search | Search Memories Handler |
| [**updateMemoryEntry**](MemoryApi.md#updatememoryentry) | **PATCH** /v1/memory/entries/{memory_id} | Update Memory Entry Handler |



## createMemoryEntry

> MemoryRevision createMemoryEntry(createMemoryRequest)

Create Memory Entry Handler

### Example

```ts
import {
  Configuration,
  MemoryApi,
} from '@knowledge-stack/ksapi';
import type { CreateMemoryEntryRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new MemoryApi(config);

  const body = {
    // CreateMemoryRequest
    createMemoryRequest: ...,
  } satisfies CreateMemoryEntryRequest;

  try {
    const data = await api.createMemoryEntry(body);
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
| **createMemoryRequest** | [CreateMemoryRequest](CreateMemoryRequest.md) |  | |

### Return type

[**MemoryRevision**](MemoryRevision.md)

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


## forgetMemoryEntry

> forgetMemoryEntry(memoryId, threadId, messageId, revision)

Forget Memory Entry Handler

### Example

```ts
import {
  Configuration,
  MemoryApi,
} from '@knowledge-stack/ksapi';
import type { ForgetMemoryEntryRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new MemoryApi(config);

  const body = {
    // string
    memoryId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string
    messageId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number
    revision: 56,
  } satisfies ForgetMemoryEntryRequest;

  try {
    const data = await api.forgetMemoryEntry(body);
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
| **memoryId** | `string` |  | [Defaults to `undefined`] |
| **threadId** | `string` |  | [Defaults to `undefined`] |
| **messageId** | `string` |  | [Defaults to `undefined`] |
| **revision** | `number` |  | [Defaults to `undefined`] |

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


## getMemoryEntry

> MemoryEntry getMemoryEntry(memoryId, threadId, messageId)

Get Memory Entry Handler

### Example

```ts
import {
  Configuration,
  MemoryApi,
} from '@knowledge-stack/ksapi';
import type { GetMemoryEntryRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new MemoryApi(config);

  const body = {
    // string
    memoryId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string
    messageId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetMemoryEntryRequest;

  try {
    const data = await api.getMemoryEntry(body);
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
| **memoryId** | `string` |  | [Defaults to `undefined`] |
| **threadId** | `string` |  | [Defaults to `undefined`] |
| **messageId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**MemoryEntry**](MemoryEntry.md)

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


## searchMemories

> MemorySearchResponse searchMemories(memorySearchRequest)

Search Memories Handler

### Example

```ts
import {
  Configuration,
  MemoryApi,
} from '@knowledge-stack/ksapi';
import type { SearchMemoriesRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new MemoryApi(config);

  const body = {
    // MemorySearchRequest
    memorySearchRequest: ...,
  } satisfies SearchMemoriesRequest;

  try {
    const data = await api.searchMemories(body);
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
| **memorySearchRequest** | [MemorySearchRequest](MemorySearchRequest.md) |  | |

### Return type

[**MemorySearchResponse**](MemorySearchResponse.md)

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


## updateMemoryEntry

> MemoryRevision updateMemoryEntry(memoryId, updateMemoryRequest)

Update Memory Entry Handler

### Example

```ts
import {
  Configuration,
  MemoryApi,
} from '@knowledge-stack/ksapi';
import type { UpdateMemoryEntryRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new MemoryApi(config);

  const body = {
    // string
    memoryId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // UpdateMemoryRequest
    updateMemoryRequest: ...,
  } satisfies UpdateMemoryEntryRequest;

  try {
    const data = await api.updateMemoryEntry(body);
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
| **memoryId** | `string` |  | [Defaults to `undefined`] |
| **updateMemoryRequest** | [UpdateMemoryRequest](UpdateMemoryRequest.md) |  | |

### Return type

[**MemoryRevision**](MemoryRevision.md)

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

