# ksapi.FoldersApi

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_folder**](FoldersApi.md#create_folder) | **POST** /v1/folders | Create Folder Handler
[**delete_folder**](FoldersApi.md#delete_folder) | **DELETE** /v1/folders/{folder_id} | Delete Folder Handler
[**folder_action**](FoldersApi.md#folder_action) | **POST** /v1/folders/{folder_id} | Folder Action Handler
[**get_folder**](FoldersApi.md#get_folder) | **GET** /v1/folders/{folder_id} | Get Folder Handler
[**list_folder_contents**](FoldersApi.md#list_folder_contents) | **GET** /v1/folders/{folder_id}/contents | List Folder Contents Handler
[**list_folders**](FoldersApi.md#list_folders) | **GET** /v1/folders | List Folders Handler
[**search_items**](FoldersApi.md#search_items) | **GET** /v1/folders/search | Search Items Handler
[**update_folder**](FoldersApi.md#update_folder) | **PATCH** /v1/folders/{folder_id} | Update Folder Handler


# **create_folder**
> FolderResponse create_folder(create_folder_request)

**Synchronous variant:** `create_folder_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Create Folder Handler

Create a new folder.

The folder is created as a child of the specified parent folder.
It is automatically added to the end of the parent's children list.
Nothing new goes into an approved folder or below it (409 ``sealed``).

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.create_folder_request import CreateFolderRequest
from ksapi.models.folder_response import FolderResponse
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
    api_instance = ksapi.FoldersApi(api_client)
    create_folder_request = ksapi.CreateFolderRequest() # CreateFolderRequest | 

    try:
        # Create Folder Handler
        api_response = await api_instance.create_folder(create_folder_request)
        print("The response of FoldersApi->create_folder:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FoldersApi->create_folder: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_folder_request** | [**CreateFolderRequest**](CreateFolderRequest.md)|  | 

### Return type

[**FolderResponse**](FolderResponse.md)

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

# **delete_folder**
> delete_folder(folder_id)

**Synchronous variant:** `delete_folder_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Delete Folder Handler

Move a folder and all its contents to trash.

A run output inside with a live published copy outside does not stop it:
the copy stays, and a restore brings the output back. Only purging the
folder from the trash asks what to do with such copies. A published copy
inside is unlinked from its run output, as unpublishing does: Publish is
available on the output again, and a restore brings the copy back as an
ordinary approved document, not linked again.

409 ``sealed`` while an approved folder above it seals the folder; the
folder's own approval does not stop trashing it.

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
    api_instance = ksapi.FoldersApi(api_client)
    folder_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Delete Folder Handler
        await api_instance.delete_folder(folder_id)
    except Exception as e:
        print("Exception when calling FoldersApi->delete_folder: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | **UUID**|  | 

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

# **folder_action**
> FolderActionResponse folder_action(folder_id, action)

**Synchronous variant:** `folder_action_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Folder Action Handler

Perform an action on a folder.

Currently supports:
- `reembed`: Re-embed all documents in the folder and its subfolders.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.folder_action import FolderAction
from ksapi.models.folder_action_response import FolderActionResponse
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
    api_instance = ksapi.FoldersApi(api_client)
    folder_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    action = ksapi.FolderAction() # FolderAction | Action to perform

    try:
        # Folder Action Handler
        api_response = await api_instance.folder_action(folder_id, action)
        print("The response of FoldersApi->folder_action:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FoldersApi->folder_action: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | **UUID**|  | 
 **action** | [**FolderAction**](.md)| Action to perform | 

### Return type

[**FolderActionResponse**](FolderActionResponse.md)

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

# **get_folder**
> FolderResponse get_folder(folder_id, with_tags=with_tags)

**Synchronous variant:** `get_folder_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Folder Handler

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.folder_response import FolderResponse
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
    api_instance = ksapi.FoldersApi(api_client)
    folder_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    with_tags = False # bool | Include tags in the response (default: false) (optional) (default to False)

    try:
        # Get Folder Handler
        api_response = await api_instance.get_folder(folder_id, with_tags=with_tags)
        print("The response of FoldersApi->get_folder:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FoldersApi->get_folder: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | **UUID**|  | 
 **with_tags** | **bool**| Include tags in the response (default: false) | [optional] [default to False]

### Return type

[**FolderResponse**](FolderResponse.md)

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

# **list_folder_contents**
> PaginatedResponseAnnotatedUnionFolderResponseDocumentResponseWorkflowDefinitionResponseWorkflowRunResponseDat list_folder_contents(folder_id, max_depth=max_depth, sort_order=sort_order, owner_id=owner_id, name_like=name_like, with_tags=with_tags, limit=limit, offset=offset, approval_state=approval_state, include_tag_ids=include_tag_ids, exclude_tag_ids=exclude_tag_ids, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, sort_dir=sort_dir)

**Synchronous variant:** `list_folder_contents_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Folder Contents Handler

List all contents (folders and documents) under a folder.

Returns a discriminated union of FolderResponse and DocumentResponse items,
distinguished by the `part_type` field ("FOLDER" or "DOCUMENT").

When with_tags=true, each item includes a tags field with the full tag objects.

``approval_state`` / ``include_tag_ids`` / ``exclude_tag_ids`` filter the
result at the path_part layer: approval state on the item, tags matched by
self-or-ancestor inheritance (include = OR, exclude wins).

``sort_dir``, ``owner_id``, ``name_like``, the created_at/updated_at range
filters, and the STATUS/OWNER/TAGS sorts apply to the direct-children
listing only (``max_depth=1``); combining them with a deeper traversal is a
400.

Name, owner, timestamp, tag or approval filters restrict discovery to readable
/shared and personal paths for every role, including counts and pagination.
Unfiltered browsing retains ordinary read access.

This is the preferred way to list folder contents when you need document metadata.
For generic path traversal of folders only, use GET /path-parts.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.contents_sort_order import ContentsSortOrder
from ksapi.models.paginated_response_annotated_union_folder_response_document_response_workflow_definition_response_workflow_run_response_dat import PaginatedResponseAnnotatedUnionFolderResponseDocumentResponseWorkflowDefinitionResponseWorkflowRunResponseDat
from ksapi.models.path_part_approval_state import PathPartApprovalState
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
    api_instance = ksapi.FoldersApi(api_client)
    folder_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    max_depth = 1 # int | Maximum depth to traverse (1=direct children, default: 1) (optional) (default to 1)
    sort_order = ksapi.ContentsSortOrder() # ContentsSortOrder | Sort order for results (default: LOGICAL) (optional)
    owner_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Filter to items owned by this user (optional)
    name_like = 'name_like_example' # str | Case-insensitive substring filter on the item name (optional)
    with_tags = False # bool | Include tag IDs for each item (default: false) (optional) (default to False)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    approval_state = [ksapi.PathPartApprovalState()] # List[PathPartApprovalState] | Keep only items in these approval states (repeatable): not_required, pending, approved, rejected (changes requested). (optional)
    include_tag_ids = None # List[UUID] | Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). (optional)
    exclude_tag_ids = None # List[UUID] | Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. (optional)
    created_after = '2013-10-20T19:20:30+01:00' # datetime | Only items created at or after this timestamp (inclusive) (optional)
    created_before = '2013-10-20T19:20:30+01:00' # datetime | Only items created strictly before this timestamp (optional)
    updated_after = '2013-10-20T19:20:30+01:00' # datetime | Only items updated at or after this timestamp (inclusive) (optional)
    updated_before = '2013-10-20T19:20:30+01:00' # datetime | Only items updated strictly before this timestamp (optional)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Folder Contents Handler
        api_response = await api_instance.list_folder_contents(folder_id, max_depth=max_depth, sort_order=sort_order, owner_id=owner_id, name_like=name_like, with_tags=with_tags, limit=limit, offset=offset, approval_state=approval_state, include_tag_ids=include_tag_ids, exclude_tag_ids=exclude_tag_ids, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, sort_dir=sort_dir)
        print("The response of FoldersApi->list_folder_contents:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FoldersApi->list_folder_contents: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | **UUID**|  | 
 **max_depth** | **int**| Maximum depth to traverse (1&#x3D;direct children, default: 1) | [optional] [default to 1]
 **sort_order** | [**ContentsSortOrder**](.md)| Sort order for results (default: LOGICAL) | [optional] 
 **owner_id** | **UUID**| Filter to items owned by this user | [optional] 
 **name_like** | **str**| Case-insensitive substring filter on the item name | [optional] 
 **with_tags** | **bool**| Include tag IDs for each item (default: false) | [optional] [default to False]
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **approval_state** | [**List[PathPartApprovalState]**](PathPartApprovalState.md)| Keep only items in these approval states (repeatable): not_required, pending, approved, rejected (changes requested). | [optional] 
 **include_tag_ids** | [**List[UUID]**](UUID.md)| Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). | [optional] 
 **exclude_tag_ids** | [**List[UUID]**](UUID.md)| Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. | [optional] 
 **created_after** | **datetime**| Only items created at or after this timestamp (inclusive) | [optional] 
 **created_before** | **datetime**| Only items created strictly before this timestamp | [optional] 
 **updated_after** | **datetime**| Only items updated at or after this timestamp (inclusive) | [optional] 
 **updated_before** | **datetime**| Only items updated strictly before this timestamp | [optional] 
 **sort_dir** | [**SortDirection**](.md)| Sort direction (ASC or DESC); overrides the field&#39;s natural default. Every sort field supports both directions. | [optional] 

### Return type

[**PaginatedResponseAnnotatedUnionFolderResponseDocumentResponseWorkflowDefinitionResponseWorkflowRunResponseDat**](PaginatedResponseAnnotatedUnionFolderResponseDocumentResponseWorkflowDefinitionResponseWorkflowRunResponseDat.md)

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

# **list_folders**
> PaginatedResponseFolderResponse list_folders(parent_path_part_id=parent_path_part_id, sort_order=sort_order, owner_id=owner_id, with_tags=with_tags, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, sort_dir=sort_dir)

**Synchronous variant:** `list_folders_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Folders Handler

List child folders of a parent folder.

Returns only direct child folders (depth=1) of the specified parent.
If parent_path_part_id is not provided, lists top-level folders.

At root level, the /users folder is hidden and replaced with the current
user's personal folder (/users/{user_id}) displayed as "Private".

Owner or timestamp filters restrict discovery to readable /shared and personal
paths for every role. Unfiltered browsing retains ordinary read access.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.paginated_response_folder_response import PaginatedResponseFolderResponse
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
    api_instance = ksapi.FoldersApi(api_client)
    parent_path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Parent PathPart ID (defaults to root) (optional)
    sort_order = ksapi.PathOrder() # PathOrder | Sort order for results (default: LOGICAL) (optional)
    owner_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Filter to folders owned by this user (optional)
    with_tags = False # bool | Include tags in the response (default: false) (optional) (default to False)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    created_after = '2013-10-20T19:20:30+01:00' # datetime | Only items created at or after this timestamp (inclusive) (optional)
    created_before = '2013-10-20T19:20:30+01:00' # datetime | Only items created strictly before this timestamp (optional)
    updated_after = '2013-10-20T19:20:30+01:00' # datetime | Only items updated at or after this timestamp (inclusive) (optional)
    updated_before = '2013-10-20T19:20:30+01:00' # datetime | Only items updated strictly before this timestamp (optional)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Folders Handler
        api_response = await api_instance.list_folders(parent_path_part_id=parent_path_part_id, sort_order=sort_order, owner_id=owner_id, with_tags=with_tags, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, sort_dir=sort_dir)
        print("The response of FoldersApi->list_folders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FoldersApi->list_folders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **parent_path_part_id** | **UUID**| Parent PathPart ID (defaults to root) | [optional] 
 **sort_order** | [**PathOrder**](.md)| Sort order for results (default: LOGICAL) | [optional] 
 **owner_id** | **UUID**| Filter to folders owned by this user | [optional] 
 **with_tags** | **bool**| Include tags in the response (default: false) | [optional] [default to False]
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **created_after** | **datetime**| Only items created at or after this timestamp (inclusive) | [optional] 
 **created_before** | **datetime**| Only items created strictly before this timestamp | [optional] 
 **updated_after** | **datetime**| Only items updated at or after this timestamp (inclusive) | [optional] 
 **updated_before** | **datetime**| Only items updated strictly before this timestamp | [optional] 
 **sort_dir** | [**SortDirection**](.md)| Sort direction (ASC or DESC); overrides the field&#39;s natural default. Every sort field supports both directions. | [optional] 

### Return type

[**PaginatedResponseFolderResponse**](PaginatedResponseFolderResponse.md)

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

# **search_items**
> SearchItemsResponse search_items(name_like, part_type=part_type, sort_order=sort_order, with_tags=with_tags, parent_path_part_id=parent_path_part_id, run_path_part_id=run_path_part_id, limit=limit, offset=offset, document_type=document_type, owner_id=owner_id, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, include_tag_ids=include_tag_ids, exclude_tag_ids=exclude_tag_ids)

**Synchronous variant:** `search_items_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Search Items Handler

Search for folders, documents, connectors and workflows.

Every word of the query must appear in the item's name or in a folder on
the way to it; items named after the query rank above items that merely
sit in a folder named after it. Matching is case-insensitive and served by
trigram indexes, with a typo-tolerant fallback on names when nothing
matches strictly. Results are filtered by the current user's path
permissions and limited to /shared and the caller's personal folder for
every role. An explicit parent scope only narrows those discovery roots.

Owner, document type, timestamp and tag filters narrow both the page and
``counts_by_type``; ``part_type`` narrows the page only, so the chips keep
every type's count.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.document_type import DocumentType
from ksapi.models.search_items_response import SearchItemsResponse
from ksapi.models.search_sort_order import SearchSortOrder
from ksapi.models.searchable_part_type import SearchablePartType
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
    api_instance = ksapi.FoldersApi(api_client)
    name_like = 'name_like_example' # str | Case-insensitive partial name search
    part_type = [ksapi.SearchablePartType()] # List[SearchablePartType] | Filter by item type; repeat the parameter to select several (default: all searchable types) (optional)
    sort_order = ksapi.SearchSortOrder() # SearchSortOrder | Sort order for results (default: RELEVANCE) (optional)
    with_tags = False # bool | Include tags in the response (default: false) (optional) (default to False)
    parent_path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Scope search to descendants of this folder's path part (optional)
    run_path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The workflow run searching. A run's inputs and outputs are found only by a search that names the run or is scoped inside it; their published copies are found by every search. (optional)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    document_type = [ksapi.DocumentType()] # List[DocumentType] | Only documents of these types; repeat the parameter to select several (default: every type, every item kind) (optional)
    owner_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Only items owned by this user (optional)
    created_after = '2013-10-20T19:20:30+01:00' # datetime | Only items created at or after this timestamp (inclusive) (optional)
    created_before = '2013-10-20T19:20:30+01:00' # datetime | Only items created strictly before this timestamp (optional)
    updated_after = '2013-10-20T19:20:30+01:00' # datetime | Only items updated at or after this timestamp (inclusive) (optional)
    updated_before = '2013-10-20T19:20:30+01:00' # datetime | Only items updated strictly before this timestamp (optional)
    include_tag_ids = None # List[UUID] | Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). (optional)
    exclude_tag_ids = None # List[UUID] | Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. (optional)

    try:
        # Search Items Handler
        api_response = await api_instance.search_items(name_like, part_type=part_type, sort_order=sort_order, with_tags=with_tags, parent_path_part_id=parent_path_part_id, run_path_part_id=run_path_part_id, limit=limit, offset=offset, document_type=document_type, owner_id=owner_id, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, include_tag_ids=include_tag_ids, exclude_tag_ids=exclude_tag_ids)
        print("The response of FoldersApi->search_items:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FoldersApi->search_items: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name_like** | **str**| Case-insensitive partial name search | 
 **part_type** | [**List[SearchablePartType]**](SearchablePartType.md)| Filter by item type; repeat the parameter to select several (default: all searchable types) | [optional] 
 **sort_order** | [**SearchSortOrder**](.md)| Sort order for results (default: RELEVANCE) | [optional] 
 **with_tags** | **bool**| Include tags in the response (default: false) | [optional] [default to False]
 **parent_path_part_id** | **UUID**| Scope search to descendants of this folder&#39;s path part | [optional] 
 **run_path_part_id** | **UUID**| The workflow run searching. A run&#39;s inputs and outputs are found only by a search that names the run or is scoped inside it; their published copies are found by every search. | [optional] 
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **document_type** | [**List[DocumentType]**](DocumentType.md)| Only documents of these types; repeat the parameter to select several (default: every type, every item kind) | [optional] 
 **owner_id** | **UUID**| Only items owned by this user | [optional] 
 **created_after** | **datetime**| Only items created at or after this timestamp (inclusive) | [optional] 
 **created_before** | **datetime**| Only items created strictly before this timestamp | [optional] 
 **updated_after** | **datetime**| Only items updated at or after this timestamp (inclusive) | [optional] 
 **updated_before** | **datetime**| Only items updated strictly before this timestamp | [optional] 
 **include_tag_ids** | [**List[UUID]**](UUID.md)| Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). | [optional] 
 **exclude_tag_ids** | [**List[UUID]**](UUID.md)| Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. | [optional] 

### Return type

[**SearchItemsResponse**](SearchItemsResponse.md)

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

# **update_folder**
> FolderResponse update_folder(folder_id, update_folder_request)

**Synchronous variant:** `update_folder_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Update Folder Handler

Update a folder (rename, move, and/or toggle Qdrant exclusion).

To rename: provide `name` field.
To move: provide `parent_path_part_id` field.
To toggle Qdrant exclusion for this folder and its descendants: provide
`exclude_from_qdrant` field.
Any combination can be sent in a single request.

A rename or move returns 409 ``sealed`` while an approved folder above it
seals the folder, and a move to a different parent also while the folder is
approved itself or the destination is in an approved folder; ``sealed_by``
names the approved folder. Toggling Qdrant exclusion is not sealed.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.folder_response import FolderResponse
from ksapi.models.update_folder_request import UpdateFolderRequest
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
    api_instance = ksapi.FoldersApi(api_client)
    folder_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    update_folder_request = ksapi.UpdateFolderRequest() # UpdateFolderRequest | 

    try:
        # Update Folder Handler
        api_response = await api_instance.update_folder(folder_id, update_folder_request)
        print("The response of FoldersApi->update_folder:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FoldersApi->update_folder: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | **UUID**|  | 
 **update_folder_request** | [**UpdateFolderRequest**](UpdateFolderRequest.md)|  | 

### Return type

[**FolderResponse**](FolderResponse.md)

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

