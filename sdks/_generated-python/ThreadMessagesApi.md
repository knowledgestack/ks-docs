# ksapi.ThreadMessagesApi

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**control_thread_steering**](ThreadMessagesApi.md#control_thread_steering) | **POST** /v1/threads/{thread_id}/messages/steering | Control Thread Steering Handler
[**create_thread_message**](ThreadMessagesApi.md#create_thread_message) | **POST** /v1/threads/{thread_id}/messages | Create Thread Message Handler
[**finalize_chat_turn**](ThreadMessagesApi.md#finalize_chat_turn) | **POST** /v1/threads/{thread_id}/messages/finalize | Finalize a thread turn
[**get_thread_message**](ThreadMessagesApi.md#get_thread_message) | **GET** /v1/threads/{thread_id}/messages/{message_id} | Get Thread Message Handler
[**list_thread_messages**](ThreadMessagesApi.md#list_thread_messages) | **GET** /v1/threads/{thread_id}/messages | List Thread Messages Handler
[**list_thread_model_history**](ThreadMessagesApi.md#list_thread_model_history) | **GET** /v1/threads/{thread_id}/messages/history | List Thread Model History Handler
[**save_turn_responses**](ThreadMessagesApi.md#save_turn_responses) | **POST** /v1/threads/{thread_id}/messages/responses | Save Turn Responses Handler


# **control_thread_steering**
> List[PendingSteer] control_thread_steering(thread_id, steering_command)

**Synchronous variant:** `control_thread_steering_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Control Thread Steering Handler

Register a writer, read or apply corrections, or close steering before settlement.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.pending_steer import PendingSteer
from ksapi.models.steering_command import SteeringCommand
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
    api_instance = ksapi.ThreadMessagesApi(api_client)
    thread_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    steering_command = ksapi.SteeringCommand() # SteeringCommand | 

    try:
        # Control Thread Steering Handler
        api_response = await api_instance.control_thread_steering(thread_id, steering_command)
        print("The response of ThreadMessagesApi->control_thread_steering:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ThreadMessagesApi->control_thread_steering: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **thread_id** | **UUID**|  | 
 **steering_command** | [**SteeringCommand**](SteeringCommand.md)|  | 

### Return type

[**List[PendingSteer]**](PendingSteer.md)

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

# **create_thread_message**
> ThreadMessageResponse create_thread_message(thread_id, create_thread_message_request)

**Synchronous variant:** `create_thread_message_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Create Thread Message Handler

Create a new message in a thread.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.create_thread_message_request import CreateThreadMessageRequest
from ksapi.models.thread_message_response import ThreadMessageResponse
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
    api_instance = ksapi.ThreadMessagesApi(api_client)
    thread_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    create_thread_message_request = ksapi.CreateThreadMessageRequest() # CreateThreadMessageRequest | 

    try:
        # Create Thread Message Handler
        api_response = await api_instance.create_thread_message(thread_id, create_thread_message_request)
        print("The response of ThreadMessagesApi->create_thread_message:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ThreadMessagesApi->create_thread_message: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **thread_id** | **UUID**|  | 
 **create_thread_message_request** | [**CreateThreadMessageRequest**](CreateThreadMessageRequest.md)|  | 

### Return type

[**ThreadMessageResponse**](ThreadMessageResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**422** | Validation Error |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **finalize_chat_turn**
> finalize_chat_turn(thread_id, finalize_chat_turn_request)

**Synchronous variant:** `finalize_chat_turn_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Finalize a thread turn

Publish the saved outcome of a chat or workflow turn after its transcript commits.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.finalize_chat_turn_request import FinalizeChatTurnRequest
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
    api_instance = ksapi.ThreadMessagesApi(api_client)
    thread_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    finalize_chat_turn_request = ksapi.FinalizeChatTurnRequest() # FinalizeChatTurnRequest | 

    try:
        # Finalize a thread turn
        await api_instance.finalize_chat_turn(thread_id, finalize_chat_turn_request)
    except Exception as e:
        print("Exception when calling ThreadMessagesApi->finalize_chat_turn: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **thread_id** | **UUID**|  | 
 **finalize_chat_turn_request** | [**FinalizeChatTurnRequest**](FinalizeChatTurnRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_thread_message**
> ThreadMessageResponse get_thread_message(thread_id, message_id, with_details=with_details)

**Synchronous variant:** `get_thread_message_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Thread Message Handler

Get a specific message by its ID.

Use `with_details=false` to exclude execution step data and reduce payload size.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.thread_message_response import ThreadMessageResponse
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
    api_instance = ksapi.ThreadMessagesApi(api_client)
    thread_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    message_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    with_details = True # bool | Include execution steps in response (default true) (optional) (default to True)

    try:
        # Get Thread Message Handler
        api_response = await api_instance.get_thread_message(thread_id, message_id, with_details=with_details)
        print("The response of ThreadMessagesApi->get_thread_message:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ThreadMessagesApi->get_thread_message: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **thread_id** | **UUID**|  | 
 **message_id** | **UUID**|  | 
 **with_details** | **bool**| Include execution steps in response (default true) | [optional] [default to True]

### Return type

[**ThreadMessageResponse**](ThreadMessageResponse.md)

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

# **list_thread_messages**
> PaginatedResponseThreadMessageResponse list_thread_messages(thread_id, before=before, before_sequence=before_sequence, turn_id=turn_id, role=role, with_details=with_details, limit=limit, offset=offset, sort_dir=sort_dir)

**Synchronous variant:** `list_thread_messages_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Thread Messages Handler

List messages in a thread, ordered by thread sequence descending.

Supports cursor-based pagination via `before_sequence` and
standard offset-based pagination via `limit`/`offset`.

Use `with_details=false` to exclude execution step data and reduce payload size.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.message_role import MessageRole
from ksapi.models.paginated_response_thread_message_response import PaginatedResponseThreadMessageResponse
from ksapi.models.sort_direction import SortDirection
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
    api_instance = ksapi.ThreadMessagesApi(api_client)
    thread_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    before = '2013-10-20T19:20:30+01:00' # datetime | Filter to messages created strictly before this timestamp. Use before_sequence for pagination across messages saved together. (optional)
    before_sequence = 56 # int | Exclusive cursor for older messages. Pass the last row's sequence. (optional)
    turn_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Filter by execution (optional)
    role = ksapi.MessageRole() # MessageRole | Filter messages by role (USER, ASSISTANT, SYSTEM) (optional)
    with_details = True # bool | Include execution steps in response (default true) (optional) (default to True)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Thread Messages Handler
        api_response = await api_instance.list_thread_messages(thread_id, before=before, before_sequence=before_sequence, turn_id=turn_id, role=role, with_details=with_details, limit=limit, offset=offset, sort_dir=sort_dir)
        print("The response of ThreadMessagesApi->list_thread_messages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ThreadMessagesApi->list_thread_messages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **thread_id** | **UUID**|  | 
 **before** | **datetime**| Filter to messages created strictly before this timestamp. Use before_sequence for pagination across messages saved together. | [optional] 
 **before_sequence** | **int**| Exclusive cursor for older messages. Pass the last row&#39;s sequence. | [optional] 
 **turn_id** | **UUID**| Filter by execution | [optional] 
 **role** | [**MessageRole**](.md)| Filter messages by role (USER, ASSISTANT, SYSTEM) | [optional] 
 **with_details** | **bool**| Include execution steps in response (default true) | [optional] [default to True]
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **sort_dir** | [**SortDirection**](.md)| Sort direction (ASC or DESC); overrides the field&#39;s natural default. Every sort field supports both directions. | [optional] 

### Return type

[**PaginatedResponseThreadMessageResponse**](PaginatedResponseThreadMessageResponse.md)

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

# **list_thread_model_history**
> List[ThreadMessageResponse] list_thread_model_history(thread_id, limit=limit, before_sequence=before_sequence)

**Synchronous variant:** `list_thread_model_history_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Thread Model History Handler

Read original message parts for agent history, newest first, with an exclusive cursor.

What a dashboard tool call or tile citation holds is withheld exactly as on
the display routes, so a run for a member without the dashboard is not
given what an earlier run read from it.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.thread_message_response import ThreadMessageResponse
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
    api_instance = ksapi.ThreadMessagesApi(api_client)
    thread_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    limit = 50 # int |  (optional) (default to 50)
    before_sequence = 56 # int |  (optional)

    try:
        # List Thread Model History Handler
        api_response = await api_instance.list_thread_model_history(thread_id, limit=limit, before_sequence=before_sequence)
        print("The response of ThreadMessagesApi->list_thread_model_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ThreadMessagesApi->list_thread_model_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **thread_id** | **UUID**|  | 
 **limit** | **int**|  | [optional] [default to 50]
 **before_sequence** | **int**|  | [optional] 

### Return type

[**List[ThreadMessageResponse]**](ThreadMessageResponse.md)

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

# **save_turn_responses**
> save_turn_responses(thread_id, save_turn_responses_request)

**Synchronous variant:** `save_turn_responses_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Save Turn Responses Handler

Checkpoint completed parts or atomically finalize the ordered responses.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.save_turn_responses_request import SaveTurnResponsesRequest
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
    api_instance = ksapi.ThreadMessagesApi(api_client)
    thread_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    save_turn_responses_request = ksapi.SaveTurnResponsesRequest() # SaveTurnResponsesRequest | 

    try:
        # Save Turn Responses Handler
        await api_instance.save_turn_responses(thread_id, save_turn_responses_request)
    except Exception as e:
        print("Exception when calling ThreadMessagesApi->save_turn_responses: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **thread_id** | **UUID**|  | 
 **save_turn_responses_request** | [**SaveTurnResponsesRequest**](SaveTurnResponsesRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

