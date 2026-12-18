# ThreadMessagesApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**controlThreadSteering**](ThreadMessagesApi.md#controlthreadsteering) | **POST** /v1/threads/{thread_id}/messages/steering | Control Thread Steering Handler |
| [**createThreadMessage**](ThreadMessagesApi.md#createthreadmessageoperation) | **POST** /v1/threads/{thread_id}/messages | Create Thread Message Handler |
| [**finalizeChatTurn**](ThreadMessagesApi.md#finalizechatturnoperation) | **POST** /v1/threads/{thread_id}/messages/finalize | Finalize a thread turn |
| [**getThreadMessage**](ThreadMessagesApi.md#getthreadmessage) | **GET** /v1/threads/{thread_id}/messages/{message_id} | Get Thread Message Handler |
| [**listThreadMessages**](ThreadMessagesApi.md#listthreadmessages) | **GET** /v1/threads/{thread_id}/messages | List Thread Messages Handler |
| [**listThreadModelHistory**](ThreadMessagesApi.md#listthreadmodelhistory) | **GET** /v1/threads/{thread_id}/messages/history | List Thread Model History Handler |
| [**saveTurnResponses**](ThreadMessagesApi.md#saveturnresponsesoperation) | **POST** /v1/threads/{thread_id}/messages/responses | Save Turn Responses Handler |



## controlThreadSteering

> Array&lt;PendingSteer&gt; controlThreadSteering(threadId, steeringCommand)

Control Thread Steering Handler

Register a writer, read or apply corrections, or close steering before settlement.

### Example

```ts
import {
  Configuration,
  ThreadMessagesApi,
} from '@knowledge-stack/ksapi';
import type { ControlThreadSteeringRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadMessagesApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // SteeringCommand
    steeringCommand: ...,
  } satisfies ControlThreadSteeringRequest;

  try {
    const data = await api.controlThreadSteering(body);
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
| **steeringCommand** | [SteeringCommand](SteeringCommand.md) |  | |

### Return type

[**Array&lt;PendingSteer&gt;**](PendingSteer.md)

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


## createThreadMessage

> ThreadMessageResponse createThreadMessage(threadId, createThreadMessageRequest)

Create Thread Message Handler

Create a new message in a thread.

### Example

```ts
import {
  Configuration,
  ThreadMessagesApi,
} from '@knowledge-stack/ksapi';
import type { CreateThreadMessageOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadMessagesApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // CreateThreadMessageRequest
    createThreadMessageRequest: ...,
  } satisfies CreateThreadMessageOperationRequest;

  try {
    const data = await api.createThreadMessage(body);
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
| **createThreadMessageRequest** | [CreateThreadMessageRequest](CreateThreadMessageRequest.md) |  | |

### Return type

[**ThreadMessageResponse**](ThreadMessageResponse.md)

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


## finalizeChatTurn

> finalizeChatTurn(threadId, finalizeChatTurnRequest)

Finalize a thread turn

Publish the saved outcome of a chat or workflow turn after its transcript commits.

### Example

```ts
import {
  Configuration,
  ThreadMessagesApi,
} from '@knowledge-stack/ksapi';
import type { FinalizeChatTurnOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadMessagesApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // FinalizeChatTurnRequest
    finalizeChatTurnRequest: ...,
  } satisfies FinalizeChatTurnOperationRequest;

  try {
    const data = await api.finalizeChatTurn(body);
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
| **finalizeChatTurnRequest** | [FinalizeChatTurnRequest](FinalizeChatTurnRequest.md) |  | |

### Return type

`void` (Empty response body)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getThreadMessage

> ThreadMessageResponse getThreadMessage(threadId, messageId, withDetails)

Get Thread Message Handler

Get a specific message by its ID.  Use &#x60;with_details&#x3D;false&#x60; to exclude execution step data and reduce payload size.

### Example

```ts
import {
  Configuration,
  ThreadMessagesApi,
} from '@knowledge-stack/ksapi';
import type { GetThreadMessageRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadMessagesApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string
    messageId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // boolean | Include execution steps in response (default true) (optional)
    withDetails: true,
  } satisfies GetThreadMessageRequest;

  try {
    const data = await api.getThreadMessage(body);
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
| **messageId** | `string` |  | [Defaults to `undefined`] |
| **withDetails** | `boolean` | Include execution steps in response (default true) | [Optional] [Defaults to `true`] |

### Return type

[**ThreadMessageResponse**](ThreadMessageResponse.md)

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


## listThreadMessages

> PaginatedResponseThreadMessageResponse listThreadMessages(threadId, before, beforeSequence, turnId, role, withDetails, limit, offset, sortDir)

List Thread Messages Handler

List messages in a thread, ordered by thread sequence descending.  Supports cursor-based pagination via &#x60;before_sequence&#x60; and standard offset-based pagination via &#x60;limit&#x60;/&#x60;offset&#x60;.  Use &#x60;with_details&#x3D;false&#x60; to exclude execution step data and reduce payload size.

### Example

```ts
import {
  Configuration,
  ThreadMessagesApi,
} from '@knowledge-stack/ksapi';
import type { ListThreadMessagesRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadMessagesApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // Date | Filter to messages created strictly before this timestamp. Use before_sequence for pagination across messages saved together. (optional)
    before: 2013-10-20T19:20:30+01:00,
    // number | Exclusive cursor for older messages. Pass the last row\'s sequence. (optional)
    beforeSequence: 56,
    // string | Filter by execution (optional)
    turnId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // MessageRole | Filter messages by role (USER, ASSISTANT, SYSTEM) (optional)
    role: ...,
    // boolean | Include execution steps in response (default true) (optional)
    withDetails: true,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
    // SortDirection | Sort direction (ASC or DESC); overrides the field\'s natural default. Every sort field supports both directions. (optional)
    sortDir: ...,
  } satisfies ListThreadMessagesRequest;

  try {
    const data = await api.listThreadMessages(body);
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
| **before** | `Date` | Filter to messages created strictly before this timestamp. Use before_sequence for pagination across messages saved together. | [Optional] [Defaults to `undefined`] |
| **beforeSequence** | `number` | Exclusive cursor for older messages. Pass the last row\&#39;s sequence. | [Optional] [Defaults to `undefined`] |
| **turnId** | `string` | Filter by execution | [Optional] [Defaults to `undefined`] |
| **role** | `MessageRole` | Filter messages by role (USER, ASSISTANT, SYSTEM) | [Optional] [Defaults to `undefined`] [Enum: USER, ASSISTANT, SYSTEM] |
| **withDetails** | `boolean` | Include execution steps in response (default true) | [Optional] [Defaults to `true`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **sortDir** | `SortDirection` | Sort direction (ASC or DESC); overrides the field\&#39;s natural default. Every sort field supports both directions. | [Optional] [Defaults to `undefined`] [Enum: ASC, DESC] |

### Return type

[**PaginatedResponseThreadMessageResponse**](PaginatedResponseThreadMessageResponse.md)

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


## listThreadModelHistory

> Array&lt;ThreadMessageResponse&gt; listThreadModelHistory(threadId, limit, beforeSequence)

List Thread Model History Handler

Read original message parts for agent history, newest first, with an exclusive cursor.  What a dashboard tool call or tile citation holds is withheld exactly as on the display routes, so a run for a member without the dashboard is not given what an earlier run read from it.

### Example

```ts
import {
  Configuration,
  ThreadMessagesApi,
} from '@knowledge-stack/ksapi';
import type { ListThreadModelHistoryRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadMessagesApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number (optional)
    limit: 56,
    // number (optional)
    beforeSequence: 56,
  } satisfies ListThreadModelHistoryRequest;

  try {
    const data = await api.listThreadModelHistory(body);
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
| **limit** | `number` |  | [Optional] [Defaults to `50`] |
| **beforeSequence** | `number` |  | [Optional] [Defaults to `undefined`] |

### Return type

[**Array&lt;ThreadMessageResponse&gt;**](ThreadMessageResponse.md)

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


## saveTurnResponses

> saveTurnResponses(threadId, saveTurnResponsesRequest)

Save Turn Responses Handler

Checkpoint completed parts or atomically finalize the ordered responses.

### Example

```ts
import {
  Configuration,
  ThreadMessagesApi,
} from '@knowledge-stack/ksapi';
import type { SaveTurnResponsesOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ThreadMessagesApi(config);

  const body = {
    // string
    threadId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // SaveTurnResponsesRequest
    saveTurnResponsesRequest: ...,
  } satisfies SaveTurnResponsesOperationRequest;

  try {
    const data = await api.saveTurnResponses(body);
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
| **saveTurnResponsesRequest** | [SaveTurnResponsesRequest](SaveTurnResponsesRequest.md) |  | |

### Return type

`void` (Empty response body)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

