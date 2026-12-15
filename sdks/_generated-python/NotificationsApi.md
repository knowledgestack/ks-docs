# ksapi.NotificationsApi

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_notification_preferences**](NotificationsApi.md#get_notification_preferences) | **GET** /v1/notifications/preferences | Get Notification Preferences Handler
[**get_unread_notification_count**](NotificationsApi.md#get_unread_notification_count) | **GET** /v1/notifications/unread-count | Get Unread Notification Count Handler
[**list_notifications**](NotificationsApi.md#list_notifications) | **GET** /v1/notifications | List Notifications Handler
[**mark_all_notifications_read**](NotificationsApi.md#mark_all_notifications_read) | **POST** /v1/notifications/read-all | Mark All Notifications Read Handler
[**mark_notification_read**](NotificationsApi.md#mark_notification_read) | **POST** /v1/notifications/{notification_id}/read | Mark Notification Read Handler
[**update_notification_preferences**](NotificationsApi.md#update_notification_preferences) | **PUT** /v1/notifications/preferences | Update Notification Preferences Handler


# **get_notification_preferences**
> NotificationPreferencesResponse get_notification_preferences()

**Synchronous variant:** `get_notification_preferences_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Notification Preferences Handler

The caller's channel settings for every scope, defaults filled in.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.notification_preferences_response import NotificationPreferencesResponse
from ksapi.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8000
# See configuration.py for a list of all supported configuration parameters.
configuration = ksapi.Configuration(
    host = "http://localhost:8000"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = ksapi.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with ksapi.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ksapi.NotificationsApi(api_client)

    try:
        # Get Notification Preferences Handler
        api_response = await api_instance.get_notification_preferences()
        print("The response of NotificationsApi->get_notification_preferences:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_notification_preferences: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**NotificationPreferencesResponse**](NotificationPreferencesResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_unread_notification_count**
> UnreadNotificationCountResponse get_unread_notification_count()

**Synchronous variant:** `get_unread_notification_count_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Unread Notification Count Handler

Count the caller's unread notifications (the inbox badge).

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.unread_notification_count_response import UnreadNotificationCountResponse
from ksapi.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8000
# See configuration.py for a list of all supported configuration parameters.
configuration = ksapi.Configuration(
    host = "http://localhost:8000"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = ksapi.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with ksapi.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ksapi.NotificationsApi(api_client)

    try:
        # Get Unread Notification Count Handler
        api_response = await api_instance.get_unread_notification_count()
        print("The response of NotificationsApi->get_unread_notification_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_unread_notification_count: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**UnreadNotificationCountResponse**](UnreadNotificationCountResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_notifications**
> PaginatedResponseNotificationResponse list_notifications(read=read, scope=scope, limit=limit, offset=offset, since=since, until=until)

**Synchronous variant:** `list_notifications_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Notifications Handler

List the caller's notifications in this workspace, newest first.

Read and unread alike, for as long as each is kept (a year), so paging back
with ``limit``/``offset`` walks all of it; ``total`` counts what the filters
match, not the inbox.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.paginated_response_notification_response import PaginatedResponseNotificationResponse
from ksapi.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8000
# See configuration.py for a list of all supported configuration parameters.
configuration = ksapi.Configuration(
    host = "http://localhost:8000"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = ksapi.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with ksapi.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ksapi.NotificationsApi(api_client)
    read = True # bool | Omit for the whole history, true for what the caller has read, false for what they have not. (optional)
    scope = 'scope_example' # str | Narrow to one preference scope: a category key or a type key. Omit, or pass '*', for every type. (optional)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    since = '2013-10-20T19:20:30+01:00' # datetime | Window start (inclusive). Omit for the endpoint's default range. (optional)
    until = '2013-10-20T19:20:30+01:00' # datetime | Window end. Omit for no explicit upper bound; see the endpoint's boundary semantics. (optional)

    try:
        # List Notifications Handler
        api_response = await api_instance.list_notifications(read=read, scope=scope, limit=limit, offset=offset, since=since, until=until)
        print("The response of NotificationsApi->list_notifications:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_notifications: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **read** | **bool**| Omit for the whole history, true for what the caller has read, false for what they have not. | [optional] 
 **scope** | **str**| Narrow to one preference scope: a category key or a type key. Omit, or pass &#39;*&#39;, for every type. | [optional] 
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **since** | **datetime**| Window start (inclusive). Omit for the endpoint&#39;s default range. | [optional] 
 **until** | **datetime**| Window end. Omit for no explicit upper bound; see the endpoint&#39;s boundary semantics. | [optional] 

### Return type

[**PaginatedResponseNotificationResponse**](PaginatedResponseNotificationResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **mark_all_notifications_read**
> MarkAllNotificationsReadResponse mark_all_notifications_read()

**Synchronous variant:** `mark_all_notifications_read_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Mark All Notifications Read Handler

Mark every unread notification of the caller read.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.mark_all_notifications_read_response import MarkAllNotificationsReadResponse
from ksapi.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8000
# See configuration.py for a list of all supported configuration parameters.
configuration = ksapi.Configuration(
    host = "http://localhost:8000"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = ksapi.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with ksapi.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ksapi.NotificationsApi(api_client)

    try:
        # Mark All Notifications Read Handler
        api_response = await api_instance.mark_all_notifications_read()
        print("The response of NotificationsApi->mark_all_notifications_read:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->mark_all_notifications_read: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**MarkAllNotificationsReadResponse**](MarkAllNotificationsReadResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **mark_notification_read**
> NotificationResponse mark_notification_read(notification_id)

**Synchronous variant:** `mark_notification_read_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Mark Notification Read Handler

Mark one of the caller's notifications read (idempotent).

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.notification_response import NotificationResponse
from ksapi.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8000
# See configuration.py for a list of all supported configuration parameters.
configuration = ksapi.Configuration(
    host = "http://localhost:8000"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = ksapi.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with ksapi.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ksapi.NotificationsApi(api_client)
    notification_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Mark Notification Read Handler
        api_response = await api_instance.mark_notification_read(notification_id)
        print("The response of NotificationsApi->mark_notification_read:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->mark_notification_read: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **notification_id** | **UUID**|  | 

### Return type

[**NotificationResponse**](NotificationResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_notification_preferences**
> NotificationPreferencesResponse update_notification_preferences(update_notification_preferences_request)

**Synchronous variant:** `update_notification_preferences_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Update Notification Preferences Handler

Store the caller's channel choices; any role may set their own.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.notification_preferences_response import NotificationPreferencesResponse
from ksapi.models.update_notification_preferences_request import UpdateNotificationPreferencesRequest
from ksapi.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8000
# See configuration.py for a list of all supported configuration parameters.
configuration = ksapi.Configuration(
    host = "http://localhost:8000"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = ksapi.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with ksapi.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ksapi.NotificationsApi(api_client)
    update_notification_preferences_request = ksapi.UpdateNotificationPreferencesRequest() # UpdateNotificationPreferencesRequest | 

    try:
        # Update Notification Preferences Handler
        api_response = await api_instance.update_notification_preferences(update_notification_preferences_request)
        print("The response of NotificationsApi->update_notification_preferences:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->update_notification_preferences: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_notification_preferences_request** | [**UpdateNotificationPreferencesRequest**](UpdateNotificationPreferencesRequest.md)|  | 

### Return type

[**NotificationPreferencesResponse**](NotificationPreferencesResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

