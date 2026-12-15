# ksapi.DashboardsApi

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**check_dashboard_sharing**](DashboardsApi.md#check_dashboard_sharing) | **POST** /v1/dashboards/{dashboard_id}/share-check | Check Dashboard Sharing Handler
[**create_dashboard**](DashboardsApi.md#create_dashboard) | **POST** /v1/dashboards | Create Dashboard Handler
[**discard_dashboard_draft**](DashboardsApi.md#discard_dashboard_draft) | **DELETE** /v1/dashboards/{dashboard_id}/draft | Discard Dashboard Draft Handler
[**edit_dashboard_draft**](DashboardsApi.md#edit_dashboard_draft) | **POST** /v1/dashboards/{dashboard_id}/draft/edits | Edit Dashboard Draft Handler
[**get_dashboard**](DashboardsApi.md#get_dashboard) | **GET** /v1/dashboards/{dashboard_id} | Get Dashboard Handler
[**get_dashboard_draft**](DashboardsApi.md#get_dashboard_draft) | **GET** /v1/dashboards/{dashboard_id}/draft | Get Dashboard Draft Handler
[**publish_dashboard_draft**](DashboardsApi.md#publish_dashboard_draft) | **POST** /v1/dashboards/{dashboard_id}/draft/publish | Publish Dashboard Draft Handler
[**query_dashboard_data**](DashboardsApi.md#query_dashboard_data) | **POST** /v1/dashboards/{dashboard_id}/data | Query Dashboard Data Handler
[**search_dashboards**](DashboardsApi.md#search_dashboards) | **POST** /v1/dashboards/search | Search Dashboards Handler


# **check_dashboard_sharing**
> DashboardShareCheckResponse check_dashboard_sharing(dashboard_id, dashboard_share_check_request)

**Synchronous variant:** `check_dashboard_sharing_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Check Dashboard Sharing Handler

Before sharing: who could open the dashboard, and whose tiles would be denied.

A grant on a dashboard does not grant its tables. For each tenant member
named, lists the tables behind the published version they cannot read;
what fails for every viewer because it is gone (a deleted data source, a
table no longer modeled) is listed once. The caller must be allowed to
manage access on the dashboard (owner, admin, or a grant with permission
management); changes nothing.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.dashboard_share_check_request import DashboardShareCheckRequest
from ksapi.models.dashboard_share_check_response import DashboardShareCheckResponse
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
    api_instance = ksapi.DashboardsApi(api_client)
    dashboard_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The dashboard's document id
    dashboard_share_check_request = ksapi.DashboardShareCheckRequest() # DashboardShareCheckRequest | 

    try:
        # Check Dashboard Sharing Handler
        api_response = await api_instance.check_dashboard_sharing(dashboard_id, dashboard_share_check_request)
        print("The response of DashboardsApi->check_dashboard_sharing:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DashboardsApi->check_dashboard_sharing: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dashboard_id** | **UUID**| The dashboard&#39;s document id | 
 **dashboard_share_check_request** | [**DashboardShareCheckRequest**](DashboardShareCheckRequest.md)|  | 

### Return type

[**DashboardShareCheckResponse**](DashboardShareCheckResponse.md)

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

# **create_dashboard**
> DashboardResponse create_dashboard(create_dashboard_request)

**Synchronous variant:** `create_dashboard_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Create Dashboard Handler

Create an empty dashboard in a folder the caller can write to.

Inside a workflow run only its outputs folder (or a folder below it) is
accepted; any other folder in a run is refused with 409
``connector_in_run_refused``. A run's dashboard reaches people as a
published copy, as its other outputs do.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.create_dashboard_request import CreateDashboardRequest
from ksapi.models.dashboard_response import DashboardResponse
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
    api_instance = ksapi.DashboardsApi(api_client)
    create_dashboard_request = ksapi.CreateDashboardRequest() # CreateDashboardRequest | 

    try:
        # Create Dashboard Handler
        api_response = await api_instance.create_dashboard(create_dashboard_request)
        print("The response of DashboardsApi->create_dashboard:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DashboardsApi->create_dashboard: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_dashboard_request** | [**CreateDashboardRequest**](CreateDashboardRequest.md)|  | 

### Return type

[**DashboardResponse**](DashboardResponse.md)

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

# **discard_dashboard_draft**
> discard_dashboard_draft(dashboard_id)

**Synchronous variant:** `discard_dashboard_draft_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Discard Dashboard Draft Handler

Throw the draft away; the published versions are untouched.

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
    api_instance = ksapi.DashboardsApi(api_client)
    dashboard_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The dashboard's document id

    try:
        # Discard Dashboard Draft Handler
        await api_instance.discard_dashboard_draft(dashboard_id)
    except Exception as e:
        print("Exception when calling DashboardsApi->discard_dashboard_draft: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dashboard_id** | **UUID**| The dashboard&#39;s document id | 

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

# **edit_dashboard_draft**
> DashboardDraftResponse edit_dashboard_draft(dashboard_id, edit_dashboard_draft_request)

**Synchronous variant:** `edit_dashboard_draft_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Edit Dashboard Draft Handler

Apply ordered edit operations to the draft, all or nothing.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.dashboard_draft_response import DashboardDraftResponse
from ksapi.models.edit_dashboard_draft_request import EditDashboardDraftRequest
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
    api_instance = ksapi.DashboardsApi(api_client)
    dashboard_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The dashboard's document id
    edit_dashboard_draft_request = ksapi.EditDashboardDraftRequest() # EditDashboardDraftRequest | 

    try:
        # Edit Dashboard Draft Handler
        api_response = await api_instance.edit_dashboard_draft(dashboard_id, edit_dashboard_draft_request)
        print("The response of DashboardsApi->edit_dashboard_draft:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DashboardsApi->edit_dashboard_draft: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dashboard_id** | **UUID**| The dashboard&#39;s document id | 
 **edit_dashboard_draft_request** | [**EditDashboardDraftRequest**](EditDashboardDraftRequest.md)|  | 

### Return type

[**DashboardDraftResponse**](DashboardDraftResponse.md)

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

# **get_dashboard**
> DashboardResponse get_dashboard(dashboard_id, version_id=version_id)

**Synchronous variant:** `get_dashboard_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Dashboard Handler

A dashboard's spec at its active version, or at ``version_id``.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.dashboard_response import DashboardResponse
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
    api_instance = ksapi.DashboardsApi(api_client)
    dashboard_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The dashboard's document id
    version_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | A specific version; the active one when omitted (optional)

    try:
        # Get Dashboard Handler
        api_response = await api_instance.get_dashboard(dashboard_id, version_id=version_id)
        print("The response of DashboardsApi->get_dashboard:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DashboardsApi->get_dashboard: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dashboard_id** | **UUID**| The dashboard&#39;s document id | 
 **version_id** | **UUID**| A specific version; the active one when omitted | [optional] 

### Return type

[**DashboardResponse**](DashboardResponse.md)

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

# **get_dashboard_draft**
> DashboardDraftResponse get_dashboard_draft(dashboard_id)

**Synchronous variant:** `get_dashboard_draft_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Dashboard Draft Handler

The unpublished draft; 404 when there is none. Needs write access.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.dashboard_draft_response import DashboardDraftResponse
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
    api_instance = ksapi.DashboardsApi(api_client)
    dashboard_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The dashboard's document id

    try:
        # Get Dashboard Draft Handler
        api_response = await api_instance.get_dashboard_draft(dashboard_id)
        print("The response of DashboardsApi->get_dashboard_draft:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DashboardsApi->get_dashboard_draft: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dashboard_id** | **UUID**| The dashboard&#39;s document id | 

### Return type

[**DashboardDraftResponse**](DashboardDraftResponse.md)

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

# **publish_dashboard_draft**
> DashboardResponse publish_dashboard_draft(dashboard_id, publish_dashboard_request)

**Synchronous variant:** `publish_dashboard_draft_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Publish Dashboard Draft Handler

Make the draft the next version; it is the active one on return.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.dashboard_response import DashboardResponse
from ksapi.models.publish_dashboard_request import PublishDashboardRequest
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
    api_instance = ksapi.DashboardsApi(api_client)
    dashboard_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The dashboard's document id
    publish_dashboard_request = ksapi.PublishDashboardRequest() # PublishDashboardRequest | 

    try:
        # Publish Dashboard Draft Handler
        api_response = await api_instance.publish_dashboard_draft(dashboard_id, publish_dashboard_request)
        print("The response of DashboardsApi->publish_dashboard_draft:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DashboardsApi->publish_dashboard_draft: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dashboard_id** | **UUID**| The dashboard&#39;s document id | 
 **publish_dashboard_request** | [**PublishDashboardRequest**](PublishDashboardRequest.md)|  | 

### Return type

[**DashboardResponse**](DashboardResponse.md)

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

# **query_dashboard_data**
> DashboardDataResponse query_dashboard_data(dashboard_id, query_dashboard_data_request)

**Synchronous variant:** `query_dashboard_data_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Query Dashboard Data Handler

Run the dashboard's saved queries as the caller.

Only filter values come from the request; the SQL is the saved spec's. A
dataset the caller may not read, or that fails, is reported in place and
does not fail the others.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.dashboard_data_response import DashboardDataResponse
from ksapi.models.query_dashboard_data_request import QueryDashboardDataRequest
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
    api_instance = ksapi.DashboardsApi(api_client)
    dashboard_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The dashboard's document id
    query_dashboard_data_request = ksapi.QueryDashboardDataRequest() # QueryDashboardDataRequest | 

    try:
        # Query Dashboard Data Handler
        api_response = await api_instance.query_dashboard_data(dashboard_id, query_dashboard_data_request)
        print("The response of DashboardsApi->query_dashboard_data:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DashboardsApi->query_dashboard_data: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dashboard_id** | **UUID**| The dashboard&#39;s document id | 
 **query_dashboard_data_request** | [**QueryDashboardDataRequest**](QueryDashboardDataRequest.md)|  | 

### Return type

[**DashboardDataResponse**](DashboardDataResponse.md)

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

# **search_dashboards**
> SearchDashboardsResponse search_dashboards(search_dashboards_request)

**Synchronous variant:** `search_dashboards_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Search Dashboards Handler

Find published dashboards by the meaning of what they show.

Semantic search over each dashboard's name, description, tile titles and
filter labels, within /shared and the caller's personal folder. Read
permissions narrow the search before ranking and are checked again against
live paths on the results. A dashboard that was never published, or is in
the trash, is not returned.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.search_dashboards_request import SearchDashboardsRequest
from ksapi.models.search_dashboards_response import SearchDashboardsResponse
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
    api_instance = ksapi.DashboardsApi(api_client)
    search_dashboards_request = ksapi.SearchDashboardsRequest() # SearchDashboardsRequest | 

    try:
        # Search Dashboards Handler
        api_response = await api_instance.search_dashboards(search_dashboards_request)
        print("The response of DashboardsApi->search_dashboards:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DashboardsApi->search_dashboards: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_dashboards_request** | [**SearchDashboardsRequest**](SearchDashboardsRequest.md)|  | 

### Return type

[**SearchDashboardsResponse**](SearchDashboardsResponse.md)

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

