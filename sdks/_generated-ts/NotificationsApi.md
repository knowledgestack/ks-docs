# NotificationsApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getNotificationPreferences**](NotificationsApi.md#getnotificationpreferences) | **GET** /v1/notifications/preferences | Get Notification Preferences Handler |
| [**getUnreadNotificationCount**](NotificationsApi.md#getunreadnotificationcount) | **GET** /v1/notifications/unread-count | Get Unread Notification Count Handler |
| [**listNotifications**](NotificationsApi.md#listnotifications) | **GET** /v1/notifications | List Notifications Handler |
| [**markAllNotificationsRead**](NotificationsApi.md#markallnotificationsread) | **POST** /v1/notifications/read-all | Mark All Notifications Read Handler |
| [**markNotificationRead**](NotificationsApi.md#marknotificationread) | **POST** /v1/notifications/{notification_id}/read | Mark Notification Read Handler |
| [**updateNotificationPreferences**](NotificationsApi.md#updatenotificationpreferencesoperation) | **PUT** /v1/notifications/preferences | Update Notification Preferences Handler |



## getNotificationPreferences

> NotificationPreferencesResponse getNotificationPreferences()

Get Notification Preferences Handler

The caller\&#39;s channel settings for every scope, defaults filled in.

### Example

```ts
import {
  Configuration,
  NotificationsApi,
} from '@knowledge-stack/ksapi';
import type { GetNotificationPreferencesRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new NotificationsApi(config);

  try {
    const data = await api.getNotificationPreferences();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**NotificationPreferencesResponse**](NotificationPreferencesResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getUnreadNotificationCount

> UnreadNotificationCountResponse getUnreadNotificationCount()

Get Unread Notification Count Handler

Count the caller\&#39;s unread notifications (the inbox badge).

### Example

```ts
import {
  Configuration,
  NotificationsApi,
} from '@knowledge-stack/ksapi';
import type { GetUnreadNotificationCountRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new NotificationsApi(config);

  try {
    const data = await api.getUnreadNotificationCount();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**UnreadNotificationCountResponse**](UnreadNotificationCountResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listNotifications

> PaginatedResponseNotificationResponse listNotifications(read, scope, limit, offset, since, until)

List Notifications Handler

List the caller\&#39;s notifications in this workspace, newest first.  Read and unread alike, for as long as each is kept (a year), so paging back with &#x60;&#x60;limit&#x60;&#x60;/&#x60;&#x60;offset&#x60;&#x60; walks all of it; &#x60;&#x60;total&#x60;&#x60; counts what the filters match, not the inbox.

### Example

```ts
import {
  Configuration,
  NotificationsApi,
} from '@knowledge-stack/ksapi';
import type { ListNotificationsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new NotificationsApi(config);

  const body = {
    // boolean | Omit for the whole history, true for what the caller has read, false for what they have not. (optional)
    read: true,
    // string | Narrow to one preference scope: a category key or a type key. Omit, or pass \'*\', for every type. (optional)
    scope: scope_example,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
    // Date | Window start (inclusive). Omit for the endpoint\'s default range. (optional)
    since: 2013-10-20T19:20:30+01:00,
    // Date | Window end. Omit for no explicit upper bound; see the endpoint\'s boundary semantics. (optional)
    until: 2013-10-20T19:20:30+01:00,
  } satisfies ListNotificationsRequest;

  try {
    const data = await api.listNotifications(body);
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
| **read** | `boolean` | Omit for the whole history, true for what the caller has read, false for what they have not. | [Optional] [Defaults to `undefined`] |
| **scope** | `string` | Narrow to one preference scope: a category key or a type key. Omit, or pass \&#39;*\&#39;, for every type. | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **since** | `Date` | Window start (inclusive). Omit for the endpoint\&#39;s default range. | [Optional] [Defaults to `undefined`] |
| **until** | `Date` | Window end. Omit for no explicit upper bound; see the endpoint\&#39;s boundary semantics. | [Optional] [Defaults to `undefined`] |

### Return type

[**PaginatedResponseNotificationResponse**](PaginatedResponseNotificationResponse.md)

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


## markAllNotificationsRead

> MarkAllNotificationsReadResponse markAllNotificationsRead()

Mark All Notifications Read Handler

Mark every unread notification of the caller read.

### Example

```ts
import {
  Configuration,
  NotificationsApi,
} from '@knowledge-stack/ksapi';
import type { MarkAllNotificationsReadRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new NotificationsApi(config);

  try {
    const data = await api.markAllNotificationsRead();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**MarkAllNotificationsReadResponse**](MarkAllNotificationsReadResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## markNotificationRead

> NotificationResponse markNotificationRead(notificationId)

Mark Notification Read Handler

Mark one of the caller\&#39;s notifications read (idempotent).

### Example

```ts
import {
  Configuration,
  NotificationsApi,
} from '@knowledge-stack/ksapi';
import type { MarkNotificationReadRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new NotificationsApi(config);

  const body = {
    // string
    notificationId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies MarkNotificationReadRequest;

  try {
    const data = await api.markNotificationRead(body);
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
| **notificationId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**NotificationResponse**](NotificationResponse.md)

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


## updateNotificationPreferences

> NotificationPreferencesResponse updateNotificationPreferences(updateNotificationPreferencesRequest)

Update Notification Preferences Handler

Store the caller\&#39;s channel choices; any role may set their own.

### Example

```ts
import {
  Configuration,
  NotificationsApi,
} from '@knowledge-stack/ksapi';
import type { UpdateNotificationPreferencesOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new NotificationsApi(config);

  const body = {
    // UpdateNotificationPreferencesRequest
    updateNotificationPreferencesRequest: ...,
  } satisfies UpdateNotificationPreferencesOperationRequest;

  try {
    const data = await api.updateNotificationPreferences(body);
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
| **updateNotificationPreferencesRequest** | [UpdateNotificationPreferencesRequest](UpdateNotificationPreferencesRequest.md) |  | |

### Return type

[**NotificationPreferencesResponse**](NotificationPreferencesResponse.md)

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

