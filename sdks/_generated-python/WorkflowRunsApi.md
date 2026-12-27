# ksapi.WorkflowRunsApi

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**clone_workflow_run**](WorkflowRunsApi.md#clone_workflow_run) | **POST** /v1/workflow-runs/{run_id}/clone | Clone Workflow Run Handler
[**delete_workflow_run**](WorkflowRunsApi.md#delete_workflow_run) | **DELETE** /v1/workflow-runs/{run_id} | Delete Workflow Run Handler
[**get_workflow_run**](WorkflowRunsApi.md#get_workflow_run) | **GET** /v1/workflow-runs/{run_id} | Get Workflow Run Handler
[**get_workflow_runs_summary**](WorkflowRunsApi.md#get_workflow_runs_summary) | **GET** /v1/workflow-runs/summary | Get Workflow Runs Summary Handler
[**list_workflow_runs_for_tenant**](WorkflowRunsApi.md#list_workflow_runs_for_tenant) | **GET** /v1/workflow-runs | List Workflow Runs For Tenant Handler
[**publish_workflow_run_output**](WorkflowRunsApi.md#publish_workflow_run_output) | **POST** /v1/workflow-runs/{run_id}/outputs/{document_id}/publish | Publish Workflow Run Output Handler
[**resume_workflow_run**](WorkflowRunsApi.md#resume_workflow_run) | **POST** /v1/workflow-runs/{run_id}/resume | Resume Workflow Run Handler
[**retry_workflow_run**](WorkflowRunsApi.md#retry_workflow_run) | **POST** /v1/workflow-runs/{run_id}/retry | Retry Workflow Run Handler
[**set_workflow_run_approval**](WorkflowRunsApi.md#set_workflow_run_approval) | **POST** /v1/workflow-runs/{run_id}/approval | Set Workflow Run Approval Handler
[**start_workflow_run**](WorkflowRunsApi.md#start_workflow_run) | **POST** /v1/workflow-runs/{run_id}/start | Start Workflow Run Handler
[**stop_workflow_run**](WorkflowRunsApi.md#stop_workflow_run) | **POST** /v1/workflow-runs/{run_id}/stop | Stop Workflow Run Handler
[**unpublish_workflow_run_output**](WorkflowRunsApi.md#unpublish_workflow_run_output) | **DELETE** /v1/workflow-runs/{run_id}/outputs/{document_id}/publish | Unpublish Workflow Run Output Handler
[**update_workflow_run**](WorkflowRunsApi.md#update_workflow_run) | **PATCH** /v1/workflow-runs/{run_id} | Update Workflow Run Handler
[**workflow_run_callback**](WorkflowRunsApi.md#workflow_run_callback) | **POST** /v1/workflow-runs/{run_id}/callback | Workflow Run Callback Handler


# **clone_workflow_run**
> WorkflowRunResponse clone_workflow_run(run_id, clone_workflow_run_request)

**Synchronous variant:** `clone_workflow_run_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Clone Workflow Run Handler

Clone a started run into a new NOT_STARTED draft.

``include_inputs=True`` pins the source's snapshotted inputs onto
the new run; uploads stay in the source's ``inputs/`` and are
referenced by path_part_id. No S3 copy. A NOT_STARTED source has
no snapshot to pin → 409. The clone is born NOT_STARTED so the
user can edit it (PATCH) before pressing Start. It keeps the source's
publish folder (or takes the workflow's) and, while it has one, ``auto_publish``; off
otherwise. A workflow that is approved, or in or below an approved
folder, takes no clone: 409 ``sealed``, naming the approved item.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.clone_workflow_run_request import CloneWorkflowRunRequest
from ksapi.models.workflow_run_response import WorkflowRunResponse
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    clone_workflow_run_request = ksapi.CloneWorkflowRunRequest() # CloneWorkflowRunRequest | 

    try:
        # Clone Workflow Run Handler
        api_response = await api_instance.clone_workflow_run(run_id, clone_workflow_run_request)
        print("The response of WorkflowRunsApi->clone_workflow_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->clone_workflow_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 
 **clone_workflow_run_request** | [**CloneWorkflowRunRequest**](CloneWorkflowRunRequest.md)|  | 

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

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

# **delete_workflow_run**
> delete_workflow_run(run_id)

**Synchronous variant:** `delete_workflow_run_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Delete Workflow Run Handler

Move a terminal or draft workflow run, with everything in it, to trash.

Only its triggerer or an OWNER/ADMIN may (403). 409 while the run is
``IN_PROGRESS``. 409 ``sealed`` while an approved folder above it, or its
approved workflow, holds the run, naming that item only to a caller who
can read the run; the run's own approval does not stop it. Outputs with
live published copies do not stop it: the copies stay, and a restore
brings the run back. Only purging the run from the trash asks what to do
with them.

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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Delete Workflow Run Handler
        await api_instance.delete_workflow_run(run_id)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->delete_workflow_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 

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

# **get_workflow_run**
> WorkflowRunResponse get_workflow_run(run_id, expected_user_message_id=expected_user_message_id)

**Synchronous variant:** `get_workflow_run_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Workflow Run Handler

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.workflow_run_response import WorkflowRunResponse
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    expected_user_message_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID |  (optional)

    try:
        # Get Workflow Run Handler
        api_response = await api_instance.get_workflow_run(run_id, expected_user_message_id=expected_user_message_id)
        print("The response of WorkflowRunsApi->get_workflow_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->get_workflow_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 
 **expected_user_message_id** | **UUID**|  | [optional] 

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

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

# **get_workflow_runs_summary**
> WorkflowRunSummaryResponse get_workflow_runs_summary(definition_id=definition_id, since=since, until=until)

**Synchronous variant:** `get_workflow_runs_summary_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Workflow Runs Summary Handler

Aggregate workflow-runs health, read-gated and permission-scoped.

Numbers cover only runs under workflows the caller can read (OWNER/ADMIN
⇒ tenant-wide). Windowed metrics default to the last 7 days; the approval
backlog and active-definition count are point-in-time.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.workflow_run_summary_response import WorkflowRunSummaryResponse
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    definition_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Scope all numbers to one workflow (requires read). (optional)
    since = '2013-10-20T19:20:30+01:00' # datetime | Window start (inclusive). Omit for the endpoint's default range. (optional)
    until = '2013-10-20T19:20:30+01:00' # datetime | Window end. Omit for no explicit upper bound; see the endpoint's boundary semantics. (optional)

    try:
        # Get Workflow Runs Summary Handler
        api_response = await api_instance.get_workflow_runs_summary(definition_id=definition_id, since=since, until=until)
        print("The response of WorkflowRunsApi->get_workflow_runs_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->get_workflow_runs_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **definition_id** | **UUID**| Scope all numbers to one workflow (requires read). | [optional] 
 **since** | **datetime**| Window start (inclusive). Omit for the endpoint&#39;s default range. | [optional] 
 **until** | **datetime**| Window end. Omit for no explicit upper bound; see the endpoint&#39;s boundary semantics. | [optional] 

### Return type

[**WorkflowRunSummaryResponse**](WorkflowRunSummaryResponse.md)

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

# **list_workflow_runs_for_tenant**
> PaginatedResponseWorkflowRunResponse list_workflow_runs_for_tenant(state=state, mine=mine, approvable_by_me=approvable_by_me, definition_id=definition_id, owner_id=owner_id, sort_by=sort_by, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, approval_state=approval_state, include_tag_ids=include_tag_ids, exclude_tag_ids=exclude_tag_ids, sort_dir=sort_dir)

**Synchronous variant:** `list_workflow_runs_for_tenant_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Workflow Runs For Tenant Handler

List runs across every workflow in the tenant, permission-scoped.

The single spine behind the dashboard worklists — the FE composes its
tabs from preset filters (``mine`` + ``state``, and the approval worklist
``approval_state=pending`` + ``approvable_by_me``). Visibility follows the
same model as the per-definition list: OWNER/ADMIN see all; a USER sees
runs under workflows they can read.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.paginated_response_workflow_run_response import PaginatedResponseWorkflowRunResponse
from ksapi.models.path_part_approval_state import PathPartApprovalState
from ksapi.models.sort_direction import SortDirection
from ksapi.models.workflow_execution_state import WorkflowExecutionState
from ksapi.models.workflow_run_order import WorkflowRunOrder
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    state = [ksapi.WorkflowExecutionState()] # List[WorkflowExecutionState] | Keep only runs in these execution states (repeatable). (optional)
    mine = False # bool | Only runs the caller created (owner). Overrides owner_id. (optional) (default to False)
    approvable_by_me = False # bool | Only runs the caller may approve (approve-path scoped). Compose with approval_state=pending for the approval worklist. (optional) (default to False)
    definition_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Only runs under this workflow definition. (optional)
    owner_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Only runs created by this user. (optional)
    sort_by = ksapi.WorkflowRunOrder() # WorkflowRunOrder | Field to sort runs by (default: STARTED_AT) (optional)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    created_after = '2013-10-20T19:20:30+01:00' # datetime | Only items created at or after this timestamp (inclusive) (optional)
    created_before = '2013-10-20T19:20:30+01:00' # datetime | Only items created strictly before this timestamp (optional)
    updated_after = '2013-10-20T19:20:30+01:00' # datetime | Only items updated at or after this timestamp (inclusive) (optional)
    updated_before = '2013-10-20T19:20:30+01:00' # datetime | Only items updated strictly before this timestamp (optional)
    approval_state = [ksapi.PathPartApprovalState()] # List[PathPartApprovalState] | Keep only items in these approval states (repeatable): not_required, pending, approved, rejected (changes requested). (optional)
    include_tag_ids = None # List[UUID] | Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). (optional)
    exclude_tag_ids = None # List[UUID] | Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. (optional)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Workflow Runs For Tenant Handler
        api_response = await api_instance.list_workflow_runs_for_tenant(state=state, mine=mine, approvable_by_me=approvable_by_me, definition_id=definition_id, owner_id=owner_id, sort_by=sort_by, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, approval_state=approval_state, include_tag_ids=include_tag_ids, exclude_tag_ids=exclude_tag_ids, sort_dir=sort_dir)
        print("The response of WorkflowRunsApi->list_workflow_runs_for_tenant:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->list_workflow_runs_for_tenant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **state** | [**List[WorkflowExecutionState]**](WorkflowExecutionState.md)| Keep only runs in these execution states (repeatable). | [optional] 
 **mine** | **bool**| Only runs the caller created (owner). Overrides owner_id. | [optional] [default to False]
 **approvable_by_me** | **bool**| Only runs the caller may approve (approve-path scoped). Compose with approval_state&#x3D;pending for the approval worklist. | [optional] [default to False]
 **definition_id** | **UUID**| Only runs under this workflow definition. | [optional] 
 **owner_id** | **UUID**| Only runs created by this user. | [optional] 
 **sort_by** | [**WorkflowRunOrder**](.md)| Field to sort runs by (default: STARTED_AT) | [optional] 
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **created_after** | **datetime**| Only items created at or after this timestamp (inclusive) | [optional] 
 **created_before** | **datetime**| Only items created strictly before this timestamp | [optional] 
 **updated_after** | **datetime**| Only items updated at or after this timestamp (inclusive) | [optional] 
 **updated_before** | **datetime**| Only items updated strictly before this timestamp | [optional] 
 **approval_state** | [**List[PathPartApprovalState]**](PathPartApprovalState.md)| Keep only items in these approval states (repeatable): not_required, pending, approved, rejected (changes requested). | [optional] 
 **include_tag_ids** | [**List[UUID]**](UUID.md)| Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). | [optional] 
 **exclude_tag_ids** | [**List[UUID]**](UUID.md)| Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. | [optional] 
 **sort_dir** | [**SortDirection**](.md)| Sort direction (ASC or DESC); overrides the field&#39;s natural default. Every sort field supports both directions. | [optional] 

### Return type

[**PaginatedResponseWorkflowRunResponse**](PaginatedResponseWorkflowRunResponse.md)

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

# **publish_workflow_run_output**
> OutputPublication publish_workflow_run_output(run_id, document_id, publish_output_request)

**Synchronous variant:** `publish_workflow_run_output_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Publish Workflow Run Output Handler

Publish a run output into a knowledge-base folder as an independent copy.

Copies the output's active version, with its citations and approval, into
``folder_id`` and starts the copy's ingestion, charged as an upload. A
dashboard output is copied as a dashboard, which is not ingested and is
charged nothing: its published version becomes the copy's version 1, and
chat's dashboard search finds the copy. A dashboard with no published
version, or with unpublished changes, is refused (409
``dashboard_not_ready``), as approving it is. The
run must have ended, ``COMPLETED`` or ``FAILED`` (a stopped one too), with
the output approved for its active version, or needing no approval (409
``run_not_completed`` while it is still going, which may revise the
output). A ``FAILED`` run never asked for approval: where its workflow
needs one, an output is published once a person put it up for review and
it was approved. A ``FAILED`` run's outputs are never published
automatically.
The copy keeps the output's name, numbered if taken (``报告 (2).docx``).
It is owned by the output's reviewer while they are a tenant member, else
by the tenant owner; a copy of an output that needed no approval is owned
by its publisher.

The copy is approved and read-only: it takes the output's approval, or,
for an output that needed no approval, its publisher's. While the copy is
live the copy seals the output as an approval would: a write to it is
refused with 409 ``sealed`` naming the output ("is published; unpublish it
first"), never the copy, unless the output's or its run's own approval
refuses it first (the approval's message), and publishing again is
refused (409 ``already_published``).
Unapproving the output, its run or the copy moves the copy to the trash
and unlinks it, so the output can be edited and published again. Moving
the copy to the trash any other way (its folder, or a folder above it)
unlinks it too: a restore brings it back as an ordinary document.
An output type no
ingestion takes is refused first (400 ``bad_request``). A plan with no
ingestion left refuses any other output before anything is copied (429 ``quota_exceeded``,
403 ``feature_not_available``); the refusal is recorded on the output's
``publication`` unless the output was published before (its copy live, or
taken down, moved to the trash or purged since) or its publication holds a
failure other than a plan refusal, when it is only returned here.
409 ``conflict`` when concurrent writes
took each of the five free names the copy tried; publish again. Requires
read on the output and write on the folder, and a person: an agent is
refused (403). Approve on the output is not needed; an output that needs
approval must be approved first (409 ``approval_required``).
``document_id`` is the output's document id.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.output_publication import OutputPublication
from ksapi.models.publish_output_request import PublishOutputRequest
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    document_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    publish_output_request = ksapi.PublishOutputRequest() # PublishOutputRequest | 

    try:
        # Publish Workflow Run Output Handler
        api_response = await api_instance.publish_workflow_run_output(run_id, document_id, publish_output_request)
        print("The response of WorkflowRunsApi->publish_workflow_run_output:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->publish_workflow_run_output: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 
 **document_id** | **UUID**|  | 
 **publish_output_request** | [**PublishOutputRequest**](PublishOutputRequest.md)|  | 

### Return type

[**OutputPublication**](OutputPublication.md)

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

# **resume_workflow_run**
> WorkflowRunResponse resume_workflow_run(run_id)

**Synchronous variant:** `resume_workflow_run_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Resume Workflow Run Handler

Continue a FAILED run in place instead of restarting it.

Unlike ``retry`` (which restarts the agent cold), ``resume`` loads the run's
surviving thread history — the checkpoint summary and any persisted partial
reply — and re-hydrates ``/work/``, so a run that timed out or was stopped
near the end finishes from where it left off rather than redoing the work.
Same guards and never-started re-arm as retry; triggerer or OWNER/ADMIN only.

Runs in the background — poll ``GET /v1/workflow-runs/{run_id}`` (also given
in the ``Location`` header) until ``execution_state`` is COMPLETED or FAILED.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.workflow_run_response import WorkflowRunResponse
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Resume Workflow Run Handler
        api_response = await api_instance.resume_workflow_run(run_id)
        print("The response of WorkflowRunsApi->resume_workflow_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->resume_workflow_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  * Location - Poll this run resource until &#x60;&#x60;execution_state&#x60;&#x60; is COMPLETED or FAILED. <br>  |
**422** | Validation Error |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retry_workflow_run**
> WorkflowRunResponse retry_workflow_run(run_id)

**Synchronous variant:** `retry_workflow_run_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Retry Workflow Run Handler

Re-run a FAILED run (including a user-stopped one) from scratch.

Restarts the agent cold: flips ``FAILED -> IN_PROGRESS`` against the run's
existing snapshot and re-dispatches with empty history. Use ``resume`` to
continue from surviving history instead. 409 if the run is not FAILED
(NOT_STARTED/PENDING use Start; COMPLETED is cloned); never-started re-arms.
409 ``sealed`` if the workflow is approved or sits below an approved folder.
Triggerer or OWNER/ADMIN only.

Runs in the background — poll ``GET /v1/workflow-runs/{run_id}`` (also given
in the ``Location`` header) until ``execution_state`` is COMPLETED or FAILED.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.workflow_run_response import WorkflowRunResponse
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Retry Workflow Run Handler
        api_response = await api_instance.retry_workflow_run(run_id)
        print("The response of WorkflowRunsApi->retry_workflow_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->retry_workflow_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  * Location - Poll this run resource until &#x60;&#x60;execution_state&#x60;&#x60; is COMPLETED or FAILED. <br>  |
**422** | Validation Error |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_workflow_run_approval**
> WorkflowRunResponse set_workflow_run_approval(run_id, set_workflow_run_approval_request)

**Synchronous variant:** `set_workflow_run_approval_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Set Workflow Run Approval Handler

Approve an entire completed run in one call, or take its approval back.

``approved`` approves the output documents under ``outputs/`` then the
run folder. The run must be ``COMPLETED`` (409 ``run_not_completed``) and
its definition must have required approval. Send the run's ``outputs_digest`` as the reviewer saw
it: if an output was saved, revised, changed or removed since, the call is
refused (409 ``approval_outputs_changed``, giving the digest now) and
nothing changes; a match approves every output awaiting review or never put
up for review, each on the version it serves. Without a digest only the
outputs pending review are approved. Either way an output approved on
another version is approved on the one it serves, also when the run is
approved already, whose own approval then stays as it was; and an output
with changes requested refuses the approval (409 ``conflict``, naming it)
until it is approved. A dashboard output with no published version, or with
unpublished changes, refuses the approval (409 ``dashboard_not_ready``).
A run that auto-publishes then publishes its outputs,
and the response shows each output's publication. ``pending`` takes an
approved run's approval back, and its approved outputs', moving each live
published copy to the trash; it is for OWNER/ADMIN
and the run's reviewer. A USER caller
needs approve access to the run folder (OWNER/ADMIN bypass path
permissions). Agents (assumed identities) are refused — approval is
human-in-the-loop.
``run_id`` is the WorkflowRun id.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.set_workflow_run_approval_request import SetWorkflowRunApprovalRequest
from ksapi.models.workflow_run_response import WorkflowRunResponse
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    set_workflow_run_approval_request = ksapi.SetWorkflowRunApprovalRequest() # SetWorkflowRunApprovalRequest | 

    try:
        # Set Workflow Run Approval Handler
        api_response = await api_instance.set_workflow_run_approval(run_id, set_workflow_run_approval_request)
        print("The response of WorkflowRunsApi->set_workflow_run_approval:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->set_workflow_run_approval: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 
 **set_workflow_run_approval_request** | [**SetWorkflowRunApprovalRequest**](SetWorkflowRunApprovalRequest.md)|  | 

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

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

# **start_workflow_run**
> WorkflowRunResponse start_workflow_run(run_id, start_workflow_run_request=start_workflow_run_request)

**Synchronous variant:** `start_workflow_run_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Start Workflow Run Handler

Flip a NOT_STARTED run to IN_PROGRESS and dispatch its agent run.

Idempotent on IN_PROGRESS (returns the row). Terminal states → 409.
Inputs still ingesting or in a failed terminal state → 409. A run of a
workflow that is approved, or sits below an approved folder → 409 ``sealed``,
before anything is charged. The
snapshot is built at this point (KB DOCUMENTs resolve to active
versions, uploaded DVs are walked from inputs/, KB FOLDERs stay live).

The body is optional; ``user_message`` (when sent) is pinned into the
snapshot and shown in the run thread (see ``StartWorkflowRunRequest``).

The run executes in the background — poll ``GET /v1/workflow-runs/{run_id}``
(also given in the ``Location`` header) until ``execution_state`` is
COMPLETED or FAILED. There is no completion webhook.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.start_workflow_run_request import StartWorkflowRunRequest
from ksapi.models.workflow_run_response import WorkflowRunResponse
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    start_workflow_run_request = ksapi.StartWorkflowRunRequest() # StartWorkflowRunRequest |  (optional)

    try:
        # Start Workflow Run Handler
        api_response = await api_instance.start_workflow_run(run_id, start_workflow_run_request=start_workflow_run_request)
        print("The response of WorkflowRunsApi->start_workflow_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->start_workflow_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 
 **start_workflow_run_request** | [**StartWorkflowRunRequest**](StartWorkflowRunRequest.md)|  | [optional] 

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  * Location - Poll this run resource until &#x60;&#x60;execution_state&#x60;&#x60; is COMPLETED or FAILED. <br>  |
**422** | Validation Error |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stop_workflow_run**
> WorkflowRunResponse stop_workflow_run(run_id)

**Synchronous variant:** `stop_workflow_run_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Stop Workflow Run Handler

Stop a running workflow run, terminalizing it so its thread un-bricks.

Marks the run ``FAILED`` ("Stopped by user") with a pure DB write (no Temporal
dependency, so it also recovers a run stranded ``IN_PROGRESS`` by a lost
cancel callback), then best-effort revokes the streaming reply's lease and
cancels the Temporal workflow. Redis blocks new fragments while the runner
saves interrupted responses. The finalizer publishes the committed outcome.

Idempotent: a terminal or not-yet-started run is returned unchanged (the
``mark_run_stopped`` guard + the callback's ``already_terminal`` no-op keep a
real completion landing concurrently safe).

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.workflow_run_response import WorkflowRunResponse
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Stop Workflow Run Handler
        api_response = await api_instance.stop_workflow_run(run_id)
        print("The response of WorkflowRunsApi->stop_workflow_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->stop_workflow_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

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

# **unpublish_workflow_run_output**
> unpublish_workflow_run_output(run_id, document_id)

**Synchronous variant:** `unpublish_workflow_run_output_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Unpublish Workflow Run Output Handler

Unpublish a run output: it goes back to approved, or to unpublished.

An output that needs no approval goes back to unpublished. Moves the
output's live published copy to the trash and unlinks it, as unapproving
the copy does, but leaves the output's approval in place, so it can be
published again (charged again). Unapproving the output, its run or the
copy unpublishes too. Needs a person (agents get 403) who can read the
output and is OWNER/ADMIN, has approve on the output, or is the copy's
reviewer (the output's approver, or the publisher of an output that
needed no approval) or its publisher, who need no approve grant. 404
when the document is not an output of the run; 403 before 409
``conflict`` when the output has no copy (never published, or its copy
was taken down or moved to the trash); 409 ``sealed`` when an approved
folder holds the copy.
``document_id`` is the output's document id.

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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    document_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Unpublish Workflow Run Output Handler
        await api_instance.unpublish_workflow_run_output(run_id, document_id)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->unpublish_workflow_run_output: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 
 **document_id** | **UUID**|  | 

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

# **update_workflow_run**
> WorkflowRunResponse update_workflow_run(run_id, update_workflow_run_request)

**Synchronous variant:** `update_workflow_run_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Update Workflow Run Handler

Edit a draft (NOT_STARTED or PENDING) run's KB scope, name, auto_start, user_message, publish folder or auto_publish.

Every body field is optional but at least one must be present. The
run must be ``NOT_STARTED`` or ``PENDING`` (409 otherwise). Caller must be
the triggerer or OWNER/ADMIN (403 otherwise). A name collision with a
sibling run under the same definition's ``runs/`` folder maps to a
409 via ``IntegrityError`` translation.

Arming ``auto_start`` on a run that is already ``NOT_STARTED`` (its inputs
have settled) dispatches it immediately — the run would otherwise never
receive an ingestion-completion hook to start it. A ``PENDING`` run is
left to auto-advance when its uploads finish.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.update_workflow_run_request import UpdateWorkflowRunRequest
from ksapi.models.workflow_run_response import WorkflowRunResponse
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    update_workflow_run_request = ksapi.UpdateWorkflowRunRequest() # UpdateWorkflowRunRequest | 

    try:
        # Update Workflow Run Handler
        api_response = await api_instance.update_workflow_run(run_id, update_workflow_run_request)
        print("The response of WorkflowRunsApi->update_workflow_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->update_workflow_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 
 **update_workflow_run_request** | [**UpdateWorkflowRunRequest**](UpdateWorkflowRunRequest.md)|  | 

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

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

# **workflow_run_callback**
> WorkflowCallbackResponse workflow_run_callback(run_id, workflow_run_callback_request)

**Synchronous variant:** `workflow_run_callback_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Workflow Run Callback Handler

Terminal-state write seam for the in-process agent runner.

The gating Temporal activities ``mark_run_completed_activity`` and
``mark_run_failed_activity`` authenticate as the triggering user
(via ``assume_user``) and POST here. Only the user who triggered the
run (or OWNER/ADMIN) may write its terminal state. The handler is
idempotent: a callback against an already-terminal row returns
``already_terminal`` and the activity-level retry treats it as a
no-op.

The terminal write notifies the run's stakeholders in the same transaction
(see ``api.services.workflow_run_notifications``); mail goes out after
commit and is retried by the notification sweep, so it never fails the
callback.

A completed run that auto-publishes then publishes its outputs; a repeated
callback repeats that, which publishes only what is still unpublished.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.workflow_callback_response import WorkflowCallbackResponse
from ksapi.models.workflow_run_callback_request import WorkflowRunCallbackRequest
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
    api_instance = ksapi.WorkflowRunsApi(api_client)
    run_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    workflow_run_callback_request = ksapi.WorkflowRunCallbackRequest() # WorkflowRunCallbackRequest | 

    try:
        # Workflow Run Callback Handler
        api_response = await api_instance.workflow_run_callback(run_id, workflow_run_callback_request)
        print("The response of WorkflowRunsApi->workflow_run_callback:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowRunsApi->workflow_run_callback: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | **UUID**|  | 
 **workflow_run_callback_request** | [**WorkflowRunCallbackRequest**](WorkflowRunCallbackRequest.md)|  | 

### Return type

[**WorkflowCallbackResponse**](WorkflowCallbackResponse.md)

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

