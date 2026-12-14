# ksapi.TrashApi

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_permanently_delete_trash**](TrashApi.md#bulk_permanently_delete_trash) | **POST** /v1/trash/bulk-delete | Bulk Permanently Delete Trash Handler
[**bulk_restore_trash**](TrashApi.md#bulk_restore_trash) | **POST** /v1/trash/bulk-restore | Bulk Restore Trash Handler
[**get_trash_item**](TrashApi.md#get_trash_item) | **GET** /v1/trash/{path_part_id} | Get Trash Item Handler
[**list_trash**](TrashApi.md#list_trash) | **GET** /v1/trash | List Trash Handler
[**permanently_delete_trash_item**](TrashApi.md#permanently_delete_trash_item) | **DELETE** /v1/trash/{path_part_id} | Permanently Delete Trash Item Handler
[**restore_trash_item**](TrashApi.md#restore_trash_item) | **POST** /v1/trash/{path_part_id}/restore | Restore Trash Item Handler


# **bulk_permanently_delete_trash**
> BulkOperationResponse bulk_permanently_delete_trash(bulk_trash_request)

**Synchronous variant:** `bulk_permanently_delete_trash_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Bulk Permanently Delete Trash Handler

Permanently delete the selected trashed objects (by PDO id), per item.

An object not visible in the caller's trash scope lands in ``failed`` as
``not_found``. One holding run outputs with live published copies outside
it is purged when ``published_copies`` says what to do with them (``keep``
or ``delete``, as on the single purge); without it, it lands as
``has_published_copy`` with the copies listed in its
``published_copies``. When ``delete`` cannot move a copy to the trash it
lands as ``forbidden``, ``sealed`` or ``checked_out``. The rest are
hard-deleted and their Qdrant points purged.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.bulk_operation_response import BulkOperationResponse
from ksapi.models.bulk_trash_request import BulkTrashRequest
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
    api_instance = ksapi.TrashApi(api_client)
    bulk_trash_request = ksapi.BulkTrashRequest() # BulkTrashRequest | 

    try:
        # Bulk Permanently Delete Trash Handler
        api_response = await api_instance.bulk_permanently_delete_trash(bulk_trash_request)
        print("The response of TrashApi->bulk_permanently_delete_trash:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TrashApi->bulk_permanently_delete_trash: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_trash_request** | [**BulkTrashRequest**](BulkTrashRequest.md)|  | 

### Return type

[**BulkOperationResponse**](BulkOperationResponse.md)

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

# **bulk_restore_trash**
> BulkOperationResponse bulk_restore_trash(bulk_trash_request)

**Synchronous variant:** `bulk_restore_trash_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Bulk Restore Trash Handler

Restore the selected trashed objects (by PDO id), reporting per item.

An object not visible in the caller's trash scope lands in ``failed`` as
``not_found``; a live name collision at the original location that
auto-rename cannot resolve lands as ``name_conflict``.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.bulk_operation_response import BulkOperationResponse
from ksapi.models.bulk_trash_request import BulkTrashRequest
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
    api_instance = ksapi.TrashApi(api_client)
    bulk_trash_request = ksapi.BulkTrashRequest() # BulkTrashRequest | 

    try:
        # Bulk Restore Trash Handler
        api_response = await api_instance.bulk_restore_trash(bulk_trash_request)
        print("The response of TrashApi->bulk_restore_trash:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TrashApi->bulk_restore_trash: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_trash_request** | [**BulkTrashRequest**](BulkTrashRequest.md)|  | 

### Return type

[**BulkOperationResponse**](BulkOperationResponse.md)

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

# **get_trash_item**
> TrashItemDetailResponse get_trash_item(path_part_id)

**Synchronous variant:** `get_trash_item_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Trash Item Handler

Fetch a single trash root, with a preview URL for DOCUMENT items.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.trash_item_detail_response import TrashItemDetailResponse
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
    api_instance = ksapi.TrashApi(api_client)
    path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Trashed PathPart ID

    try:
        # Get Trash Item Handler
        api_response = await api_instance.get_trash_item(path_part_id)
        print("The response of TrashApi->get_trash_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TrashApi->get_trash_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **path_part_id** | **UUID**| Trashed PathPart ID | 

### Return type

[**TrashItemDetailResponse**](TrashItemDetailResponse.md)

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

# **list_trash**
> PaginatedResponseTrashItemResponse list_trash(sort_order=sort_order, deleted_by=deleted_by, part_type=part_type, owner_id=owner_id, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, sort_dir=sort_dir)

**Synchronous variant:** `list_trash_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Trash Handler

List top-level trash items visible to the caller.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.paginated_response_trash_item_response import PaginatedResponseTrashItemResponse
from ksapi.models.part_type import PartType
from ksapi.models.path_order import PathOrder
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
    api_instance = ksapi.TrashApi(api_client)
    sort_order = ksapi.PathOrder() # PathOrder | Sort order (default: LOGICAL = deletion recency) (optional)
    deleted_by = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Filter to items deleted by this user (optional)
    part_type = [ksapi.PartType()] # List[PartType] | Filter to these path-part types (folders, documents, ...) (optional)
    owner_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Filter to items owned (created) by this user (optional)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    created_after = '2013-10-20T19:20:30+01:00' # datetime | Only items created at or after this timestamp (inclusive) (optional)
    created_before = '2013-10-20T19:20:30+01:00' # datetime | Only items created strictly before this timestamp (optional)
    updated_after = '2013-10-20T19:20:30+01:00' # datetime | Only items updated at or after this timestamp (inclusive) (optional)
    updated_before = '2013-10-20T19:20:30+01:00' # datetime | Only items updated strictly before this timestamp (optional)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Trash Handler
        api_response = await api_instance.list_trash(sort_order=sort_order, deleted_by=deleted_by, part_type=part_type, owner_id=owner_id, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, sort_dir=sort_dir)
        print("The response of TrashApi->list_trash:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TrashApi->list_trash: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sort_order** | [**PathOrder**](.md)| Sort order (default: LOGICAL &#x3D; deletion recency) | [optional] 
 **deleted_by** | **UUID**| Filter to items deleted by this user | [optional] 
 **part_type** | [**List[PartType]**](PartType.md)| Filter to these path-part types (folders, documents, ...) | [optional] 
 **owner_id** | **UUID**| Filter to items owned (created) by this user | [optional] 
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **created_after** | **datetime**| Only items created at or after this timestamp (inclusive) | [optional] 
 **created_before** | **datetime**| Only items created strictly before this timestamp | [optional] 
 **updated_after** | **datetime**| Only items updated at or after this timestamp (inclusive) | [optional] 
 **updated_before** | **datetime**| Only items updated strictly before this timestamp | [optional] 
 **sort_dir** | [**SortDirection**](.md)| Sort direction (ASC or DESC); overrides the field&#39;s natural default. Every sort field supports both directions. | [optional] 

### Return type

[**PaginatedResponseTrashItemResponse**](PaginatedResponseTrashItemResponse.md)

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

# **permanently_delete_trash_item**
> permanently_delete_trash_item(path_part_id, published_copies=published_copies)

**Synchronous variant:** `permanently_delete_trash_item_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Permanently Delete Trash Item Handler

Permanently delete a top-level trash item.

When run outputs inside it have live published copies outside it, the
caller chooses with ``published_copies``: ``keep`` leaves the copies in the
knowledge base without their link to the run, ``delete`` moves them to the
trash too. Without a choice: 409 ``has_published_copy``, whose
``published_copies`` lists each copy the caller can open (where it is and
its output) and counts the rest. When ``delete`` cannot move a copy to the
trash, the request fails with that copy's error (403, 409 ``sealed``, or
409 ``conflict`` for another person's checkout) and nothing is deleted. A
copy already in the trash never asks.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.published_copies_choice import PublishedCopiesChoice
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
    api_instance = ksapi.TrashApi(api_client)
    path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Trashed PathPart ID
    published_copies = ksapi.PublishedCopiesChoice() # PublishedCopiesChoice | What a permanent delete does with the live published copies of the run outputs it removes: 'keep' leaves them in the knowledge base as they are, without their link to the run; 'delete' moves them to the trash as the caller. Needed only when there are any: without it the request is refused with 409 'has_published_copy', whose 'published_copies' lists them. (optional)

    try:
        # Permanently Delete Trash Item Handler
        await api_instance.permanently_delete_trash_item(path_part_id, published_copies=published_copies)
    except Exception as e:
        print("Exception when calling TrashApi->permanently_delete_trash_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **path_part_id** | **UUID**| Trashed PathPart ID | 
 **published_copies** | [**PublishedCopiesChoice**](.md)| What a permanent delete does with the live published copies of the run outputs it removes: &#39;keep&#39; leaves them in the knowledge base as they are, without their link to the run; &#39;delete&#39; moves them to the trash as the caller. Needed only when there are any: without it the request is refused with 409 &#39;has_published_copy&#39;, whose &#39;published_copies&#39; lists them. | [optional] 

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

# **restore_trash_item**
> restore_trash_item(path_part_id)

**Synchronous variant:** `restore_trash_item_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Restore Trash Item Handler

Restore a top-level trash item.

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
    api_instance = ksapi.TrashApi(api_client)
    path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Trashed PathPart ID

    try:
        # Restore Trash Item Handler
        await api_instance.restore_trash_item(path_part_id)
    except Exception as e:
        print("Exception when calling TrashApi->restore_trash_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **path_part_id** | **UUID**| Trashed PathPart ID | 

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

