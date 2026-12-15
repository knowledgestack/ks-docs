# ksapi.TenantGroupsApi

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_group_member**](TenantGroupsApi.md#add_group_member) | **POST** /v1/tenant-groups/{group_id}/members | Add Group Member Handler
[**create_group_permission**](TenantGroupsApi.md#create_group_permission) | **POST** /v1/tenant-groups/{group_id}/permissions | Create Group Permission Handler
[**create_tenant_group**](TenantGroupsApi.md#create_tenant_group) | **POST** /v1/tenant-groups | Create Tenant Group Handler
[**delete_group_permission**](TenantGroupsApi.md#delete_group_permission) | **DELETE** /v1/tenant-groups/{group_id}/permissions/{permission_id} | Delete Group Permission Handler
[**delete_tenant_group**](TenantGroupsApi.md#delete_tenant_group) | **DELETE** /v1/tenant-groups/{group_id} | Delete Tenant Group Handler
[**get_tenant_group**](TenantGroupsApi.md#get_tenant_group) | **GET** /v1/tenant-groups/{group_id} | Get Tenant Group Handler
[**list_group_members**](TenantGroupsApi.md#list_group_members) | **GET** /v1/tenant-groups/{group_id}/members | List Group Members Handler
[**list_group_permissions**](TenantGroupsApi.md#list_group_permissions) | **GET** /v1/tenant-groups/{group_id}/permissions | List Group Permissions Handler
[**list_my_groups**](TenantGroupsApi.md#list_my_groups) | **GET** /v1/tenant-groups/my-group | List My Groups Handler
[**list_tenant_groups**](TenantGroupsApi.md#list_tenant_groups) | **GET** /v1/tenant-groups | List Tenant Groups Handler
[**remove_group_member**](TenantGroupsApi.md#remove_group_member) | **DELETE** /v1/tenant-groups/{group_id}/members/{user_id} | Remove Group Member Handler
[**update_group_permission**](TenantGroupsApi.md#update_group_permission) | **PATCH** /v1/tenant-groups/{group_id}/permissions/{permission_id} | Update Group Permission Handler
[**update_tenant_group**](TenantGroupsApi.md#update_tenant_group) | **PATCH** /v1/tenant-groups/{group_id} | Update Tenant Group Handler


# **add_group_member**
> MembershipResponse add_group_member(group_id, add_member_request)

**Synchronous variant:** `add_group_member_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Add Group Member Handler

Add a user to a group (admin/owner only).

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.add_member_request import AddMemberRequest
from ksapi.models.membership_response import MembershipResponse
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
    api_instance = ksapi.TenantGroupsApi(api_client)
    group_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    add_member_request = ksapi.AddMemberRequest() # AddMemberRequest | 

    try:
        # Add Group Member Handler
        api_response = await api_instance.add_group_member(group_id, add_member_request)
        print("The response of TenantGroupsApi->add_group_member:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->add_group_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**|  | 
 **add_member_request** | [**AddMemberRequest**](AddMemberRequest.md)|  | 

### Return type

[**MembershipResponse**](MembershipResponse.md)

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

# **create_group_permission**
> GroupPermissionResponse create_group_permission(group_id, create_group_permission_request)

**Synchronous variant:** `create_group_permission_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Create Group Permission Handler

Create a path permission for a group (admin/owner or scoped permission manager).

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.create_group_permission_request import CreateGroupPermissionRequest
from ksapi.models.group_permission_response import GroupPermissionResponse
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
    api_instance = ksapi.TenantGroupsApi(api_client)
    group_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    create_group_permission_request = ksapi.CreateGroupPermissionRequest() # CreateGroupPermissionRequest | 

    try:
        # Create Group Permission Handler
        api_response = await api_instance.create_group_permission(group_id, create_group_permission_request)
        print("The response of TenantGroupsApi->create_group_permission:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->create_group_permission: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**|  | 
 **create_group_permission_request** | [**CreateGroupPermissionRequest**](CreateGroupPermissionRequest.md)|  | 

### Return type

[**GroupPermissionResponse**](GroupPermissionResponse.md)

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

# **create_tenant_group**
> GroupResponse create_tenant_group(create_group_request)

**Synchronous variant:** `create_tenant_group_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Create Tenant Group Handler

Create a new tenant group (admin/owner only).

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.create_group_request import CreateGroupRequest
from ksapi.models.group_response import GroupResponse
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
    api_instance = ksapi.TenantGroupsApi(api_client)
    create_group_request = ksapi.CreateGroupRequest() # CreateGroupRequest | 

    try:
        # Create Tenant Group Handler
        api_response = await api_instance.create_tenant_group(create_group_request)
        print("The response of TenantGroupsApi->create_tenant_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->create_tenant_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_group_request** | [**CreateGroupRequest**](CreateGroupRequest.md)|  | 

### Return type

[**GroupResponse**](GroupResponse.md)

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

# **delete_group_permission**
> delete_group_permission(group_id, permission_id)

**Synchronous variant:** `delete_group_permission_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Delete Group Permission Handler

Delete a path permission from a group (admin/owner or scoped permission manager).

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
    api_instance = ksapi.TenantGroupsApi(api_client)
    group_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    permission_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Delete Group Permission Handler
        await api_instance.delete_group_permission(group_id, permission_id)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->delete_group_permission: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**|  | 
 **permission_id** | **UUID**|  | 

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

# **delete_tenant_group**
> delete_tenant_group(group_id)

**Synchronous variant:** `delete_tenant_group_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Delete Tenant Group Handler

Delete a tenant group (admin/owner only).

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
    api_instance = ksapi.TenantGroupsApi(api_client)
    group_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Delete Tenant Group Handler
        await api_instance.delete_tenant_group(group_id)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->delete_tenant_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**|  | 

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

# **get_tenant_group**
> GroupResponse get_tenant_group(group_id)

**Synchronous variant:** `get_tenant_group_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Tenant Group Handler

Get a tenant group (member, admin/owner, or permission manager).

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.group_response import GroupResponse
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
    api_instance = ksapi.TenantGroupsApi(api_client)
    group_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Get Tenant Group Handler
        api_response = await api_instance.get_tenant_group(group_id)
        print("The response of TenantGroupsApi->get_tenant_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->get_tenant_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**|  | 

### Return type

[**GroupResponse**](GroupResponse.md)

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

# **list_group_members**
> PaginatedResponseMembershipResponse list_group_members(group_id, sort_by=sort_by, username_like=username_like, limit=limit, offset=offset, sort_dir=sort_dir)

**Synchronous variant:** `list_group_members_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Group Members Handler

List group members (member, admin/owner, or permission manager).

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.group_member_order import GroupMemberOrder
from ksapi.models.paginated_response_membership_response import PaginatedResponseMembershipResponse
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
    api_instance = ksapi.TenantGroupsApi(api_client)
    group_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    sort_by = ksapi.GroupMemberOrder() # GroupMemberOrder | Field to sort members by (default: ADDED_AT) (optional)
    username_like = 'username_like_example' # str | Case-insensitive substring of the name: the first or last name alone, or both in either order ('Anna Smith', 'Smith Anna', '王芳') (optional)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Group Members Handler
        api_response = await api_instance.list_group_members(group_id, sort_by=sort_by, username_like=username_like, limit=limit, offset=offset, sort_dir=sort_dir)
        print("The response of TenantGroupsApi->list_group_members:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->list_group_members: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**|  | 
 **sort_by** | [**GroupMemberOrder**](.md)| Field to sort members by (default: ADDED_AT) | [optional] 
 **username_like** | **str**| Case-insensitive substring of the name: the first or last name alone, or both in either order (&#39;Anna Smith&#39;, &#39;Smith Anna&#39;, &#39;王芳&#39;) | [optional] 
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **sort_dir** | [**SortDirection**](.md)| Sort direction (ASC or DESC); overrides the field&#39;s natural default. Every sort field supports both directions. | [optional] 

### Return type

[**PaginatedResponseMembershipResponse**](PaginatedResponseMembershipResponse.md)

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

# **list_group_permissions**
> PaginatedResponseGroupPermissionResponse list_group_permissions(group_id, sort_by=sort_by, can_read=can_read, can_write=can_write, can_delete=can_delete, can_approve=can_approve, can_grant_permissions=can_grant_permissions, limit=limit, offset=offset, sort_dir=sort_dir)

**Synchronous variant:** `list_group_permissions_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Group Permissions Handler

List group grants; non-member managers see only their managed subtrees.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.group_permission_order import GroupPermissionOrder
from ksapi.models.paginated_response_group_permission_response import PaginatedResponseGroupPermissionResponse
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
    api_instance = ksapi.TenantGroupsApi(api_client)
    group_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    sort_by = ksapi.GroupPermissionOrder() # GroupPermissionOrder | Field to sort permissions by (default: CREATED_AT) (optional)
    can_read = True # bool | Filter grants by can_read (optional)
    can_write = True # bool | Filter grants by can_write (optional)
    can_delete = True # bool | Filter grants by can_delete (optional)
    can_approve = True # bool | Filter grants by can_approve (optional)
    can_grant_permissions = True # bool | Filter grants by can_grant_permissions (optional)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Group Permissions Handler
        api_response = await api_instance.list_group_permissions(group_id, sort_by=sort_by, can_read=can_read, can_write=can_write, can_delete=can_delete, can_approve=can_approve, can_grant_permissions=can_grant_permissions, limit=limit, offset=offset, sort_dir=sort_dir)
        print("The response of TenantGroupsApi->list_group_permissions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->list_group_permissions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**|  | 
 **sort_by** | [**GroupPermissionOrder**](.md)| Field to sort permissions by (default: CREATED_AT) | [optional] 
 **can_read** | **bool**| Filter grants by can_read | [optional] 
 **can_write** | **bool**| Filter grants by can_write | [optional] 
 **can_delete** | **bool**| Filter grants by can_delete | [optional] 
 **can_approve** | **bool**| Filter grants by can_approve | [optional] 
 **can_grant_permissions** | **bool**| Filter grants by can_grant_permissions | [optional] 
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **sort_dir** | [**SortDirection**](.md)| Sort direction (ASC or DESC); overrides the field&#39;s natural default. Every sort field supports both directions. | [optional] 

### Return type

[**PaginatedResponseGroupPermissionResponse**](PaginatedResponseGroupPermissionResponse.md)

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

# **list_my_groups**
> List[GroupResponse] list_my_groups()

**Synchronous variant:** `list_my_groups_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List My Groups Handler

List groups the current user belongs to.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.group_response import GroupResponse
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
    api_instance = ksapi.TenantGroupsApi(api_client)

    try:
        # List My Groups Handler
        api_response = await api_instance.list_my_groups()
        print("The response of TenantGroupsApi->list_my_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->list_my_groups: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[GroupResponse]**](GroupResponse.md)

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

# **list_tenant_groups**
> PaginatedResponseGroupResponse list_tenant_groups(sort_by=sort_by, name_like=name_like, has_user_ids=has_user_ids, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, sort_dir=sort_dir)

**Synchronous variant:** `list_tenant_groups_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Tenant Groups Handler

List tenant groups.

Admin/owner and permission managers see all groups; other members see their own.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.paginated_response_group_response import PaginatedResponseGroupResponse
from ksapi.models.sort_direction import SortDirection
from ksapi.models.tenant_group_order import TenantGroupOrder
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
    api_instance = ksapi.TenantGroupsApi(api_client)
    sort_by = ksapi.TenantGroupOrder() # TenantGroupOrder | Field to sort groups by (default: NAME) (optional)
    name_like = 'name_like_example' # str | Case-insensitive substring filter on name (optional)
    has_user_ids = None # List[UUID] | Only groups containing ALL of these user ids (optional)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    created_after = '2013-10-20T19:20:30+01:00' # datetime | Only items created at or after this timestamp (inclusive) (optional)
    created_before = '2013-10-20T19:20:30+01:00' # datetime | Only items created strictly before this timestamp (optional)
    updated_after = '2013-10-20T19:20:30+01:00' # datetime | Only items updated at or after this timestamp (inclusive) (optional)
    updated_before = '2013-10-20T19:20:30+01:00' # datetime | Only items updated strictly before this timestamp (optional)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Tenant Groups Handler
        api_response = await api_instance.list_tenant_groups(sort_by=sort_by, name_like=name_like, has_user_ids=has_user_ids, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, sort_dir=sort_dir)
        print("The response of TenantGroupsApi->list_tenant_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->list_tenant_groups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sort_by** | [**TenantGroupOrder**](.md)| Field to sort groups by (default: NAME) | [optional] 
 **name_like** | **str**| Case-insensitive substring filter on name | [optional] 
 **has_user_ids** | [**List[UUID]**](UUID.md)| Only groups containing ALL of these user ids | [optional] 
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **created_after** | **datetime**| Only items created at or after this timestamp (inclusive) | [optional] 
 **created_before** | **datetime**| Only items created strictly before this timestamp | [optional] 
 **updated_after** | **datetime**| Only items updated at or after this timestamp (inclusive) | [optional] 
 **updated_before** | **datetime**| Only items updated strictly before this timestamp | [optional] 
 **sort_dir** | [**SortDirection**](.md)| Sort direction (ASC or DESC); overrides the field&#39;s natural default. Every sort field supports both directions. | [optional] 

### Return type

[**PaginatedResponseGroupResponse**](PaginatedResponseGroupResponse.md)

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

# **remove_group_member**
> remove_group_member(group_id, user_id)

**Synchronous variant:** `remove_group_member_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Remove Group Member Handler

Remove a user from a group (admin/owner only).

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
    api_instance = ksapi.TenantGroupsApi(api_client)
    group_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    user_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Remove Group Member Handler
        await api_instance.remove_group_member(group_id, user_id)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->remove_group_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**|  | 
 **user_id** | **UUID**|  | 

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

# **update_group_permission**
> GroupPermissionResponse update_group_permission(group_id, permission_id, update_group_permission_request)

**Synchronous variant:** `update_group_permission_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Update Group Permission Handler

Update a path permission for a group (admin/owner or scoped permission manager).

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.group_permission_response import GroupPermissionResponse
from ksapi.models.update_group_permission_request import UpdateGroupPermissionRequest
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
    api_instance = ksapi.TenantGroupsApi(api_client)
    group_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    permission_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    update_group_permission_request = ksapi.UpdateGroupPermissionRequest() # UpdateGroupPermissionRequest | 

    try:
        # Update Group Permission Handler
        api_response = await api_instance.update_group_permission(group_id, permission_id, update_group_permission_request)
        print("The response of TenantGroupsApi->update_group_permission:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->update_group_permission: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**|  | 
 **permission_id** | **UUID**|  | 
 **update_group_permission_request** | [**UpdateGroupPermissionRequest**](UpdateGroupPermissionRequest.md)|  | 

### Return type

[**GroupPermissionResponse**](GroupPermissionResponse.md)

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

# **update_tenant_group**
> GroupResponse update_tenant_group(group_id, update_group_request)

**Synchronous variant:** `update_tenant_group_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Update Tenant Group Handler

Update a tenant group (admin/owner only).

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.group_response import GroupResponse
from ksapi.models.update_group_request import UpdateGroupRequest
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
    api_instance = ksapi.TenantGroupsApi(api_client)
    group_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    update_group_request = ksapi.UpdateGroupRequest() # UpdateGroupRequest | 

    try:
        # Update Tenant Group Handler
        api_response = await api_instance.update_tenant_group(group_id, update_group_request)
        print("The response of TenantGroupsApi->update_tenant_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TenantGroupsApi->update_tenant_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**|  | 
 **update_group_request** | [**UpdateGroupRequest**](UpdateGroupRequest.md)|  | 

### Return type

[**GroupResponse**](GroupResponse.md)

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

