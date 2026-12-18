# ThreadsApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createThread**](ThreadsApi.md#createthreadoperation) | **POST** /v1/threads | Create Thread Handler |
| [**deleteThread**](ThreadsApi.md#deletethread) | **DELETE** /v1/threads/{thread_id} | Delete Thread Handler |
| [**getThread**](ThreadsApi.md#getthread) | **GET** /v1/threads/{thread_id} | Get Thread Handler |
| [**listThreadDocuments**](ThreadsApi.md#listthreaddocuments) | **GET** /v1/threads/{thread_id}/documents | List Thread Documents Handler |
| [**listThreads**](ThreadsApi.md#listthreads) | **GET** /v1/threads | List Threads Handler |
| [**sendUserMessage**](ThreadsApi.md#sendusermessage) | **POST** /v1/threads/{thread_id}/user_message | Send User Message Handler |
| [**steerThread**](ThreadsApi.md#steerthreadoperation) | **POST** /v1/threads/{thread_id}/steer | Steer Thread Handler |
| [**streamThread**](ThreadsApi.md#streamthread) | **GET** /v1/threads/{thread_id}/stream | Stream Thread Handler |
| [**updateThread**](ThreadsApi.md#updatethreadoperation) | **PATCH** /v1/threads/{thread_id} | Update Thread Handler |



## createThread

> ThreadResponse createThread(createThreadRequest)

Create Thread Handler

Create a new thread.  If parent_path_part_id is omitted, the thread is created under the user\&#39;s /users/{user_id}/threads/ folder (auto-provisioned if needed).  With &#x60;&#x60;message_for_title&#x60;&#x60;, the thread is created as \&quot;New Thread\&quot; and its title is summarized in a background task; the FE learns the final title via a &#x60;&#x60;THREAD_TITLE_CHANGED&#x60;&#x60; WebSocket event.

### Example

```ts
import {
  Configuration,
  ThreadsApi,
} from '@knowledge-stack/ksapi';
import type { CreateThreadOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadsApi(config);

  const body = {
    // CreateThreadRequest
    createThreadRequest: ...,
  } satisfies CreateThreadOperationRequest;

  try {
    const data = await api.createThread(body);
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
| **createThreadRequest** | [CreateThreadRequest](CreateThreadRequest.md) |  | |

### Return type

[**ThreadResponse**](ThreadResponse.md)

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


## deleteThread

> deleteThread(threadId)

Delete Thread Handler

Delete a thread.  Authorization: only conversation threads belonging to the current user (under /users/{user_id}/threads/) can be deleted. Asset threads (attached to documents/sections) are never deletable via this endpoint.

### Example

```ts
import {
  Configuration,
  ThreadsApi,
} from '@knowledge-stack/ksapi';
import type { DeleteThreadRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadsApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteThreadRequest;

  try {
    const data = await api.deleteThread(body);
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
| **threadId** | `string` |  | [Defaults to `undefined`] |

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


## getThread

> ThreadResponse getThread(threadId)

Get Thread Handler

Get a thread by its thread ID.

### Example

```ts
import {
  Configuration,
  ThreadsApi,
} from '@knowledge-stack/ksapi';
import type { GetThreadRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadsApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetThreadRequest;

  try {
    const data = await api.getThread(body);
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
| **threadId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**ThreadResponse**](ThreadResponse.md)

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


## listThreadDocuments

> PaginatedResponseThreadDocumentResponse listThreadDocuments(threadId, role, limit, offset)

List Thread Documents Handler

List the readable, untrashed documents a thread used, latest use first.

### Example

```ts
import {
  Configuration,
  ThreadsApi,
} from '@knowledge-stack/ksapi';
import type { ListThreadDocumentsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadsApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // ThreadDocumentRole | INPUT: documents the user attached or mentioned, a workflow run\'s inputs and an asset thread\'s document. OUTPUT: documents the agent saved. SOURCE: documents the agent cited or mentioned, minus its outputs.
    role: ...,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
  } satisfies ListThreadDocumentsRequest;

  try {
    const data = await api.listThreadDocuments(body);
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
| **threadId** | `string` |  | [Defaults to `undefined`] |
| **role** | `ThreadDocumentRole` | INPUT: documents the user attached or mentioned, a workflow run\&#39;s inputs and an asset thread\&#39;s document. OUTPUT: documents the agent saved. SOURCE: documents the agent cited or mentioned, minus its outputs. | [Defaults to `undefined`] [Enum: INPUT, OUTPUT, SOURCE] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |

### Return type

[**PaginatedResponseThreadDocumentResponse**](PaginatedResponseThreadDocumentResponse.md)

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


## listThreads

> PaginatedResponseThreadResponse listThreads(parentPathPartId, sortBy, titleLike, includePinned, limit, offset, createdAfter, createdBefore, updatedAfter, updatedBefore, sortDir)

List Threads Handler

List threads under a parent path_part.  When parent_path_part_id is omitted, lists the authenticated user\&#39;s conversation threads from /users/{user_id}/threads/. Each thread carries the caller\&#39;s own &#x60;pinned_at&#x60;.

### Example

```ts
import {
  Configuration,
  ThreadsApi,
} from '@knowledge-stack/ksapi';
import type { ListThreadsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadsApi(config);

  const body = {
    // string | Parent PathPart ID. Omit to list user\'s conversation threads. (optional)
    parentPathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // ThreadOrder | Field to sort threads by (default: CREATED_AT) (optional)
    sortBy: ...,
    // string | Case-insensitive substring filter on title (optional)
    titleLike: titleLike_example,
    // boolean | Include the threads the caller has pinned (default: true); false leaves them out (optional)
    includePinned: true,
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
  } satisfies ListThreadsRequest;

  try {
    const data = await api.listThreads(body);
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
| **parentPathPartId** | `string` | Parent PathPart ID. Omit to list user\&#39;s conversation threads. | [Optional] [Defaults to `undefined`] |
| **sortBy** | `ThreadOrder` | Field to sort threads by (default: CREATED_AT) | [Optional] [Defaults to `undefined`] [Enum: CREATED_AT, UPDATED_AT] |
| **titleLike** | `string` | Case-insensitive substring filter on title | [Optional] [Defaults to `undefined`] |
| **includePinned** | `boolean` | Include the threads the caller has pinned (default: true); false leaves them out | [Optional] [Defaults to `true`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **createdAfter** | `Date` | Only items created at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **createdBefore** | `Date` | Only items created strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **updatedAfter** | `Date` | Only items updated at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **updatedBefore** | `Date` | Only items updated strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **sortDir** | `SortDirection` | Sort direction (ASC or DESC); overrides the field\&#39;s natural default. Every sort field supports both directions. | [Optional] [Defaults to `undefined`] [Enum: ASC, DESC] |

### Return type

[**PaginatedResponseThreadResponse**](PaginatedResponseThreadResponse.md)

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


## sendUserMessage

> UserMessageResponse sendUserMessage(threadId, userMessageRequest)

Send User Message Handler

Send a user message and trigger agent generation. Returns immediately with a workflow_id.  Connect to GET /{thread_id}/stream (SSE) before or after calling this endpoint to receive the streamed output.  Billing: charges one &#x60;&#x60;meter.agent.message&#x60;&#x60; in the transaction that creates the user message and starts the workflow, so a failure before the enqueue charges nothing. A failed agent run releases the charge.

### Example

```ts
import {
  Configuration,
  ThreadsApi,
} from '@knowledge-stack/ksapi';
import type { SendUserMessageRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadsApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // UserMessageRequest
    userMessageRequest: ...,
  } satisfies SendUserMessageRequest;

  try {
    const data = await api.sendUserMessage(body);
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
| **threadId** | `string` |  | [Defaults to `undefined`] |
| **userMessageRequest** | [UserMessageRequest](UserMessageRequest.md) |  | |

### Return type

[**UserMessageResponse**](UserMessageResponse.md)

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


## steerThread

> SteerThreadResponse steerThread(threadId, steerThreadRequest)

Steer Thread Handler

Save a correction for the specified active turn without starting a new turn.

### Example

```ts
import {
  Configuration,
  ThreadsApi,
} from '@knowledge-stack/ksapi';
import type { SteerThreadOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadsApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // SteerThreadRequest
    steerThreadRequest: ...,
  } satisfies SteerThreadOperationRequest;

  try {
    const data = await api.steerThread(body);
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
| **threadId** | `string` |  | [Defaults to `undefined`] |
| **steerThreadRequest** | [SteerThreadRequest](SteerThreadRequest.md) |  | |

### Return type

[**SteerThreadResponse**](SteerThreadResponse.md)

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


## streamThread

> streamThread(threadId, lastMessageId, turnId, lastEntryId)

Stream Thread Handler

SSE endpoint for streaming thread messages.  Pass last_entry_id to replay retained events after that Redis cursor. Pass turn_id to scope live and replayed events to a specific turn. The deprecated last_message_id accepts the turn ID and requires a cursor.

### Example

```ts
import {
  Configuration,
  ThreadsApi,
} from '@knowledge-stack/ksapi';
import type { StreamThreadRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadsApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string (optional)
    lastMessageId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string (optional)
    turnId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string (optional)
    lastEntryId: lastEntryId_example,
  } satisfies StreamThreadRequest;

  try {
    const data = await api.streamThread(body);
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
| **threadId** | `string` |  | [Defaults to `undefined`] |
| **lastMessageId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **turnId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **lastEntryId** | `string` |  | [Optional] [Defaults to `undefined`] |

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
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateThread

> ThreadResponse updateThread(threadId, updateThreadRequest)

Update Thread Handler

Update a thread\&#39;s title and/or parent_thread_id.

### Example

```ts
import {
  Configuration,
  ThreadsApi,
} from '@knowledge-stack/ksapi';
import type { UpdateThreadOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadsApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // UpdateThreadRequest
    updateThreadRequest: ...,
  } satisfies UpdateThreadOperationRequest;

  try {
    const data = await api.updateThread(body);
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
| **threadId** | `string` |  | [Defaults to `undefined`] |
| **updateThreadRequest** | [UpdateThreadRequest](UpdateThreadRequest.md) |  | |

### Return type

[**ThreadResponse**](ThreadResponse.md)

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

