# ksapi.PinsApi

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_pins**](PinsApi.md#list_pins) | **GET** /v1/pins | List Pins Handler
[**pin_path_part**](PinsApi.md#pin_path_part) | **PUT** /v1/pins/{path_part_id} | Pin Path Part Handler
[**unpin_path_part**](PinsApi.md#unpin_path_part) | **DELETE** /v1/pins/{path_part_id} | Unpin Path Part Handler


# **list_pins**
> PaginatedResponseListedItem list_pins(part_type=part_type, limit=limit, offset=offset, sort_dir=sort_dir)

**Synchronous variant:** `list_pins_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Pins Handler

List the caller's pinned items, oldest pinned first.

Each item is its type's listing response, as in folder contents, with
`pinned_at` set. Pins are personal: each member sees only their own. A pin
whose item is in the trash, or that the caller can no longer read, is left
out (and not counted) until the item is restored or access returns.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.paginated_response_listed_item import PaginatedResponseListedItem
from ksapi.models.pinnable_part_type import PinnablePartType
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
    api_instance = ksapi.PinsApi(api_client)
    part_type = [ksapi.PinnablePartType()] # List[PinnablePartType] | Keep only pins of these item types; repeat the parameter to select several (default: every pinnable type) (optional)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Pins Handler
        api_response = await api_instance.list_pins(part_type=part_type, limit=limit, offset=offset, sort_dir=sort_dir)
        print("The response of PinsApi->list_pins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PinsApi->list_pins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **part_type** | [**List[PinnablePartType]**](PinnablePartType.md)| Keep only pins of these item types; repeat the parameter to select several (default: every pinnable type) | [optional] 
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **sort_dir** | [**SortDirection**](.md)| Sort direction (ASC or DESC); overrides the field&#39;s natural default. Every sort field supports both directions. | [optional] 

### Return type

[**PaginatedResponseListedItem**](PaginatedResponseListedItem.md)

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

# **pin_path_part**
> pin_path_part(path_part_id)

**Synchronous variant:** `pin_path_part_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Pin Path Part Handler

Pin an item for the caller; pinning it again is a no-op.

Folders, documents, threads, workflow definitions and runs, data sources
and their schemas/tables, API connections, skills and mail can be pinned;
other nodes return 400. Requires read access (403); a missing or trashed
item returns 404.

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
    api_instance = ksapi.PinsApi(api_client)
    path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | PathPart ID of the item to pin

    try:
        # Pin Path Part Handler
        await api_instance.pin_path_part(path_part_id)
    except Exception as e:
        print("Exception when calling PinsApi->pin_path_part: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **path_part_id** | **UUID**| PathPart ID of the item to pin | 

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

# **unpin_path_part**
> unpin_path_part(path_part_id)

**Synchronous variant:** `unpin_path_part_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Unpin Path Part Handler

Unpin an item for the caller.

Always 204: unpinning an item that is not pinned, gone, or no longer
readable succeeds, and only the caller's own pin is removed.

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
    api_instance = ksapi.PinsApi(api_client)
    path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | PathPart ID of the item to unpin

    try:
        # Unpin Path Part Handler
        await api_instance.unpin_path_part(path_part_id)
    except Exception as e:
        print("Exception when calling PinsApi->unpin_path_part: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **path_part_id** | **UUID**| PathPart ID of the item to unpin | 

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

