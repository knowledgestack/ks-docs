# ksapi.MemoryApi

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_memory_entry**](MemoryApi.md#create_memory_entry) | **POST** /v1/memory/entries | Create Memory Entry Handler
[**forget_memory_entry**](MemoryApi.md#forget_memory_entry) | **DELETE** /v1/memory/entries/{memory_id} | Forget Memory Entry Handler
[**get_memory_entry**](MemoryApi.md#get_memory_entry) | **GET** /v1/memory/entries/{memory_id} | Get Memory Entry Handler
[**search_memories**](MemoryApi.md#search_memories) | **POST** /v1/memory/search | Search Memories Handler
[**update_memory_entry**](MemoryApi.md#update_memory_entry) | **PATCH** /v1/memory/entries/{memory_id} | Update Memory Entry Handler


# **create_memory_entry**
> MemoryRevision create_memory_entry(create_memory_request)

**Synchronous variant:** `create_memory_entry_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Create Memory Entry Handler

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.create_memory_request import CreateMemoryRequest
from ksapi.models.memory_revision import MemoryRevision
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
    api_instance = ksapi.MemoryApi(api_client)
    create_memory_request = ksapi.CreateMemoryRequest() # CreateMemoryRequest | 

    try:
        # Create Memory Entry Handler
        api_response = await api_instance.create_memory_entry(create_memory_request)
        print("The response of MemoryApi->create_memory_entry:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MemoryApi->create_memory_entry: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_memory_request** | [**CreateMemoryRequest**](CreateMemoryRequest.md)|  | 

### Return type

[**MemoryRevision**](MemoryRevision.md)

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

# **forget_memory_entry**
> forget_memory_entry(memory_id, thread_id, message_id, revision)

**Synchronous variant:** `forget_memory_entry_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Forget Memory Entry Handler

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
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
    api_instance = ksapi.MemoryApi(api_client)
    memory_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    thread_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    message_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    revision = 56 # int | 

    try:
        # Forget Memory Entry Handler
        await api_instance.forget_memory_entry(memory_id, thread_id, message_id, revision)
    except Exception as e:
        print("Exception when calling MemoryApi->forget_memory_entry: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **memory_id** | **UUID**|  | 
 **thread_id** | **UUID**|  | 
 **message_id** | **UUID**|  | 
 **revision** | **int**|  | 

### Return type

void (empty response body)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_memory_entry**
> MemoryEntry get_memory_entry(memory_id, thread_id, message_id)

**Synchronous variant:** `get_memory_entry_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Memory Entry Handler

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.memory_entry import MemoryEntry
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
    api_instance = ksapi.MemoryApi(api_client)
    memory_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    thread_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    message_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Get Memory Entry Handler
        api_response = await api_instance.get_memory_entry(memory_id, thread_id, message_id)
        print("The response of MemoryApi->get_memory_entry:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MemoryApi->get_memory_entry: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **memory_id** | **UUID**|  | 
 **thread_id** | **UUID**|  | 
 **message_id** | **UUID**|  | 

### Return type

[**MemoryEntry**](MemoryEntry.md)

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

# **search_memories**
> MemorySearchResponse search_memories(memory_search_request)

**Synchronous variant:** `search_memories_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Search Memories Handler

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.memory_search_request import MemorySearchRequest
from ksapi.models.memory_search_response import MemorySearchResponse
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
    api_instance = ksapi.MemoryApi(api_client)
    memory_search_request = ksapi.MemorySearchRequest() # MemorySearchRequest | 

    try:
        # Search Memories Handler
        api_response = await api_instance.search_memories(memory_search_request)
        print("The response of MemoryApi->search_memories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MemoryApi->search_memories: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **memory_search_request** | [**MemorySearchRequest**](MemorySearchRequest.md)|  | 

### Return type

[**MemorySearchResponse**](MemorySearchResponse.md)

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

# **update_memory_entry**
> MemoryRevision update_memory_entry(memory_id, update_memory_request)

**Synchronous variant:** `update_memory_entry_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Update Memory Entry Handler

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.memory_revision import MemoryRevision
from ksapi.models.update_memory_request import UpdateMemoryRequest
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
    api_instance = ksapi.MemoryApi(api_client)
    memory_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    update_memory_request = ksapi.UpdateMemoryRequest() # UpdateMemoryRequest | 

    try:
        # Update Memory Entry Handler
        api_response = await api_instance.update_memory_entry(memory_id, update_memory_request)
        print("The response of MemoryApi->update_memory_entry:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MemoryApi->update_memory_entry: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **memory_id** | **UUID**|  | 
 **update_memory_request** | [**UpdateMemoryRequest**](UpdateMemoryRequest.md)|  | 

### Return type

[**MemoryRevision**](MemoryRevision.md)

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

