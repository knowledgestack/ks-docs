# ksapi.WorkflowDefinitionsApi

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_workflow_definition**](WorkflowDefinitionsApi.md#create_workflow_definition) | **POST** /v1/workflow-definitions | Create Workflow Definition Handler
[**create_workflow_run**](WorkflowDefinitionsApi.md#create_workflow_run) | **POST** /v1/workflow-definitions/{definition_id}/runs | Create Workflow Run Handler
[**delete_workflow_definition**](WorkflowDefinitionsApi.md#delete_workflow_definition) | **DELETE** /v1/workflow-definitions/{definition_id} | Delete Workflow Definition Handler
[**get_workflow_definition**](WorkflowDefinitionsApi.md#get_workflow_definition) | **GET** /v1/workflow-definitions/{definition_id} | Get Workflow Definition Handler
[**instantiate_workflow_template**](WorkflowDefinitionsApi.md#instantiate_workflow_template) | **POST** /v1/workflow-definitions/{template_id}/instantiate | Instantiate Workflow Template Handler
[**list_workflow_definitions**](WorkflowDefinitionsApi.md#list_workflow_definitions) | **GET** /v1/workflow-definitions | List Workflow Definitions Handler
[**list_workflow_runs**](WorkflowDefinitionsApi.md#list_workflow_runs) | **GET** /v1/workflow-definitions/{definition_id}/runs | List Workflow Runs Handler
[**update_workflow_definition**](WorkflowDefinitionsApi.md#update_workflow_definition) | **PUT** /v1/workflow-definitions/{definition_id} | Update Workflow Definition Handler


# **create_workflow_definition**
> WorkflowDefinitionResponse create_workflow_definition(create_workflow_definition_request)

**Synchronous variant:** `create_workflow_definition_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Create Workflow Definition Handler

Create a workflow under a writable folder.

Under an approved folder, or below one, returns 409 ``sealed``.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.create_workflow_definition_request import CreateWorkflowDefinitionRequest
from ksapi.models.workflow_definition_response import WorkflowDefinitionResponse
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
    api_instance = ksapi.WorkflowDefinitionsApi(api_client)
    create_workflow_definition_request = ksapi.CreateWorkflowDefinitionRequest() # CreateWorkflowDefinitionRequest | 

    try:
        # Create Workflow Definition Handler
        api_response = await api_instance.create_workflow_definition(create_workflow_definition_request)
        print("The response of WorkflowDefinitionsApi->create_workflow_definition:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowDefinitionsApi->create_workflow_definition: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_workflow_definition_request** | [**CreateWorkflowDefinitionRequest**](CreateWorkflowDefinitionRequest.md)|  | 

### Return type

[**WorkflowDefinitionResponse**](WorkflowDefinitionResponse.md)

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

# **create_workflow_run**
> WorkflowRunResponse create_workflow_run(definition_id, files=files, input_scope=input_scope, idempotency_key=idempotency_key, auto_start=auto_start, user_message=user_message, name=name, selected_skill_ids=selected_skill_ids, publish_path_part_id=publish_path_part_id, auto_publish=auto_publish)

**Synchronous variant:** `create_workflow_run_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Create Workflow Run Handler

Create a NOT_STARTED run draft, optionally seeded with KB references.

All three fields are optional: an empty request creates an empty
draft instantly (the two-step flow — the FE then uploads files into
the run's ``inputs/`` folder and/or PATCHes ``input_scope`` before
Start). Each ``input_scope`` entry is resolved per its part_type: a
DOCUMENT is pinned to its active ``DOCUMENT_VERSION``; a FOLDER is
pinned by reference only and read live by the runner.

``files`` is DEPRECATED — see the field description. When supplied,
uploads are still ingested under ``runs/<id>/inputs/`` so callers
mid-migration keep working, but the call blocks on synchronous S3
upload.

A workflow that is approved, or in or below an approved folder, takes no
new run: 409 ``sealed``, naming the approved item, after the replay of an
idempotent create.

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
    api_instance = ksapi.WorkflowDefinitionsApi(api_client)
    definition_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    files = None # List[bytes] | DEPRECATED — do not send files here. Carrying file bytes on run creation makes the call block on synchronous S3 upload (the ~30s 'Create run' wait). Instead create an empty draft (omit this field), then upload each file to the run's ``inputs/`` folder via ``POST /v1/documents/ingest`` with ``path_part_id`` set to the run's ``inputs_path_part_id``; that path ingests asynchronously and auto-syncs the run's state. This field will be removed once the FE has migrated. (optional)
    input_scope = 'input_scope_example' # str | JSON array of ``DOCUMENT`` or ``FOLDER`` path_part UUIDs referenced from the existing knowledge base, pinned onto the new draft's input scope. Optional — omit for an empty draft and add references later via PATCH. (optional)
    idempotency_key = 'idempotency_key_example' # str | Optional key to prevent duplicate runs from retries. (optional)
    auto_start = False # bool | When true, the run starts itself once its ``inputs/`` uploads finish preparing content, eliminating the separate Start call. If preparation fails, the run is marked FAILED. Default false (two-step flow). When sending files through separate upload requests, arm only after all uploads are queued. (optional) (default to False)
    user_message = 'user_message_example' # str | Optional note carried to the auto-start dispatch (the equivalent of the Start endpoint's ``user_message`` for a self-starting run). Applied only when ``auto_start`` fires. (optional)
    name = 'name_example' # str | Optional display name for the run. Omit to default to the run's UUID; rename later via PATCH. Must be unique among sibling runs under this definition's ``runs/`` folder — a collision returns 409. (optional)
    selected_skill_ids = 'selected_skill_ids_example' # str | JSON array of SKILL PDO UUIDs to force-load into this run ON TOP of the definition's prefill — the run's skills are the definition's list plus these additions. Each must be a SKILL the caller can read (else 400/403). Optional; omit to run with just the definition's skills. (optional)
    publish_path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | FOLDER path_part this run's outputs are published into. Omit to start with the workflow's ``default_publish_path_part_id``. A folder sent here is checked as the workflow's is: the caller needs write access to it (403), a trashed or unknown one is a 404, one inside a workflow run, sealed by an approval or otherwise system-managed a 422 ``invalid_publish_destination``, and one in a skill or memory tree a 409 ``managed_path``. (optional)
    auto_publish = True # bool | Whether the run publishes its outputs into its publish folder on its own. Omit to use the workflow's ``auto_publish``, off while the workflow has no folder (never set, or purged); an explicit true needs a folder, sent here or the workflow's (422). (optional)

    try:
        # Create Workflow Run Handler
        api_response = await api_instance.create_workflow_run(definition_id, files=files, input_scope=input_scope, idempotency_key=idempotency_key, auto_start=auto_start, user_message=user_message, name=name, selected_skill_ids=selected_skill_ids, publish_path_part_id=publish_path_part_id, auto_publish=auto_publish)
        print("The response of WorkflowDefinitionsApi->create_workflow_run:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowDefinitionsApi->create_workflow_run: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **definition_id** | **UUID**|  | 
 **files** | **List[bytes]**| DEPRECATED — do not send files here. Carrying file bytes on run creation makes the call block on synchronous S3 upload (the ~30s &#39;Create run&#39; wait). Instead create an empty draft (omit this field), then upload each file to the run&#39;s &#x60;&#x60;inputs/&#x60;&#x60; folder via &#x60;&#x60;POST /v1/documents/ingest&#x60;&#x60; with &#x60;&#x60;path_part_id&#x60;&#x60; set to the run&#39;s &#x60;&#x60;inputs_path_part_id&#x60;&#x60;; that path ingests asynchronously and auto-syncs the run&#39;s state. This field will be removed once the FE has migrated. | [optional] 
 **input_scope** | **str**| JSON array of &#x60;&#x60;DOCUMENT&#x60;&#x60; or &#x60;&#x60;FOLDER&#x60;&#x60; path_part UUIDs referenced from the existing knowledge base, pinned onto the new draft&#39;s input scope. Optional — omit for an empty draft and add references later via PATCH. | [optional] 
 **idempotency_key** | **str**| Optional key to prevent duplicate runs from retries. | [optional] 
 **auto_start** | **bool**| When true, the run starts itself once its &#x60;&#x60;inputs/&#x60;&#x60; uploads finish preparing content, eliminating the separate Start call. If preparation fails, the run is marked FAILED. Default false (two-step flow). When sending files through separate upload requests, arm only after all uploads are queued. | [optional] [default to False]
 **user_message** | **str**| Optional note carried to the auto-start dispatch (the equivalent of the Start endpoint&#39;s &#x60;&#x60;user_message&#x60;&#x60; for a self-starting run). Applied only when &#x60;&#x60;auto_start&#x60;&#x60; fires. | [optional] 
 **name** | **str**| Optional display name for the run. Omit to default to the run&#39;s UUID; rename later via PATCH. Must be unique among sibling runs under this definition&#39;s &#x60;&#x60;runs/&#x60;&#x60; folder — a collision returns 409. | [optional] 
 **selected_skill_ids** | **str**| JSON array of SKILL PDO UUIDs to force-load into this run ON TOP of the definition&#39;s prefill — the run&#39;s skills are the definition&#39;s list plus these additions. Each must be a SKILL the caller can read (else 400/403). Optional; omit to run with just the definition&#39;s skills. | [optional] 
 **publish_path_part_id** | **UUID**| FOLDER path_part this run&#39;s outputs are published into. Omit to start with the workflow&#39;s &#x60;&#x60;default_publish_path_part_id&#x60;&#x60;. A folder sent here is checked as the workflow&#39;s is: the caller needs write access to it (403), a trashed or unknown one is a 404, one inside a workflow run, sealed by an approval or otherwise system-managed a 422 &#x60;&#x60;invalid_publish_destination&#x60;&#x60;, and one in a skill or memory tree a 409 &#x60;&#x60;managed_path&#x60;&#x60;. | [optional] 
 **auto_publish** | **bool**| Whether the run publishes its outputs into its publish folder on its own. Omit to use the workflow&#39;s &#x60;&#x60;auto_publish&#x60;&#x60;, off while the workflow has no folder (never set, or purged); an explicit true needs a folder, sent here or the workflow&#39;s (422). | [optional] 

### Return type

[**WorkflowRunResponse**](WorkflowRunResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**422** | Validation Error |  -  |
**0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_workflow_definition**
> delete_workflow_definition(definition_id)

**Synchronous variant:** `delete_workflow_definition_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Delete Workflow Definition Handler

Move a workflow definition and its runs to trash.

409 while one of its runs is ``IN_PROGRESS``. Run outputs with live
published copies do not stop it: the copies stay, and a restore brings
the workflow back. Only purging it from the trash asks what to do with them.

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
    api_instance = ksapi.WorkflowDefinitionsApi(api_client)
    definition_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Delete Workflow Definition Handler
        await api_instance.delete_workflow_definition(definition_id)
    except Exception as e:
        print("Exception when calling WorkflowDefinitionsApi->delete_workflow_definition: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **definition_id** | **UUID**|  | 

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

# **get_workflow_definition**
> WorkflowDefinitionResponse get_workflow_definition(definition_id)

**Synchronous variant:** `get_workflow_definition_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Workflow Definition Handler

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.workflow_definition_response import WorkflowDefinitionResponse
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
    api_instance = ksapi.WorkflowDefinitionsApi(api_client)
    definition_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Get Workflow Definition Handler
        api_response = await api_instance.get_workflow_definition(definition_id)
        print("The response of WorkflowDefinitionsApi->get_workflow_definition:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowDefinitionsApi->get_workflow_definition: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **definition_id** | **UUID**|  | 

### Return type

[**WorkflowDefinitionResponse**](WorkflowDefinitionResponse.md)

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

# **instantiate_workflow_template**
> WorkflowDefinitionResponse instantiate_workflow_template(template_id, instantiate_workflow_template_request)

**Synchronous variant:** `instantiate_workflow_template_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Instantiate Workflow Template Handler

Copy a workflow, or create one from a template, under a writable folder.

Under an approved folder, or below one, returns 409 ``sealed``.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.instantiate_workflow_template_request import InstantiateWorkflowTemplateRequest
from ksapi.models.workflow_definition_response import WorkflowDefinitionResponse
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
    api_instance = ksapi.WorkflowDefinitionsApi(api_client)
    template_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    instantiate_workflow_template_request = ksapi.InstantiateWorkflowTemplateRequest() # InstantiateWorkflowTemplateRequest | 

    try:
        # Instantiate Workflow Template Handler
        api_response = await api_instance.instantiate_workflow_template(template_id, instantiate_workflow_template_request)
        print("The response of WorkflowDefinitionsApi->instantiate_workflow_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowDefinitionsApi->instantiate_workflow_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **UUID**|  | 
 **instantiate_workflow_template_request** | [**InstantiateWorkflowTemplateRequest**](InstantiateWorkflowTemplateRequest.md)|  | 

### Return type

[**WorkflowDefinitionResponse**](WorkflowDefinitionResponse.md)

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

# **list_workflow_definitions**
> PaginatedResponseWorkflowDefinitionResponse list_workflow_definitions(mine=mine, search=search, sort_by=sort_by, is_template=is_template, needs_approval=needs_approval, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, include_tag_ids=include_tag_ids, exclude_tag_ids=exclude_tag_ids, sort_dir=sort_dir)

**Synchronous variant:** `list_workflow_definitions_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Workflow Definitions Handler

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.paginated_response_workflow_definition_response import PaginatedResponseWorkflowDefinitionResponse
from ksapi.models.sort_direction import SortDirection
from ksapi.models.workflow_definition_order import WorkflowDefinitionOrder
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
    api_instance = ksapi.WorkflowDefinitionsApi(api_client)
    mine = False # bool | Only definitions the caller created (owner). (optional) (default to False)
    search = 'search_example' # str | Case-insensitive substring over name and description. (optional)
    sort_by = ksapi.WorkflowDefinitionOrder() # WorkflowDefinitionOrder | Field to sort definitions by (default: CREATED_AT) (optional)
    is_template = False # bool |  (optional) (default to False)
    needs_approval = False # bool | Only definitions with a run awaiting approval. (optional) (default to False)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    created_after = '2013-10-20T19:20:30+01:00' # datetime | Only items created at or after this timestamp (inclusive) (optional)
    created_before = '2013-10-20T19:20:30+01:00' # datetime | Only items created strictly before this timestamp (optional)
    updated_after = '2013-10-20T19:20:30+01:00' # datetime | Only items updated at or after this timestamp (inclusive) (optional)
    updated_before = '2013-10-20T19:20:30+01:00' # datetime | Only items updated strictly before this timestamp (optional)
    include_tag_ids = None # List[UUID] | Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). (optional)
    exclude_tag_ids = None # List[UUID] | Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. (optional)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Workflow Definitions Handler
        api_response = await api_instance.list_workflow_definitions(mine=mine, search=search, sort_by=sort_by, is_template=is_template, needs_approval=needs_approval, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, include_tag_ids=include_tag_ids, exclude_tag_ids=exclude_tag_ids, sort_dir=sort_dir)
        print("The response of WorkflowDefinitionsApi->list_workflow_definitions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowDefinitionsApi->list_workflow_definitions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mine** | **bool**| Only definitions the caller created (owner). | [optional] [default to False]
 **search** | **str**| Case-insensitive substring over name and description. | [optional] 
 **sort_by** | [**WorkflowDefinitionOrder**](.md)| Field to sort definitions by (default: CREATED_AT) | [optional] 
 **is_template** | **bool**|  | [optional] [default to False]
 **needs_approval** | **bool**| Only definitions with a run awaiting approval. | [optional] [default to False]
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **created_after** | **datetime**| Only items created at or after this timestamp (inclusive) | [optional] 
 **created_before** | **datetime**| Only items created strictly before this timestamp | [optional] 
 **updated_after** | **datetime**| Only items updated at or after this timestamp (inclusive) | [optional] 
 **updated_before** | **datetime**| Only items updated strictly before this timestamp | [optional] 
 **include_tag_ids** | [**List[UUID]**](UUID.md)| Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). | [optional] 
 **exclude_tag_ids** | [**List[UUID]**](UUID.md)| Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. | [optional] 
 **sort_dir** | [**SortDirection**](.md)| Sort direction (ASC or DESC); overrides the field&#39;s natural default. Every sort field supports both directions. | [optional] 

### Return type

[**PaginatedResponseWorkflowDefinitionResponse**](PaginatedResponseWorkflowDefinitionResponse.md)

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

# **list_workflow_runs**
> PaginatedResponseWorkflowRunResponse list_workflow_runs(definition_id, sort_by=sort_by, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, sort_dir=sort_dir)

**Synchronous variant:** `list_workflow_runs_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Workflow Runs Handler

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.paginated_response_workflow_run_response import PaginatedResponseWorkflowRunResponse
from ksapi.models.sort_direction import SortDirection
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
    api_instance = ksapi.WorkflowDefinitionsApi(api_client)
    definition_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    sort_by = ksapi.WorkflowRunOrder() # WorkflowRunOrder | Field to sort runs by (default: STARTED_AT) (optional)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    created_after = '2013-10-20T19:20:30+01:00' # datetime | Only items created at or after this timestamp (inclusive) (optional)
    created_before = '2013-10-20T19:20:30+01:00' # datetime | Only items created strictly before this timestamp (optional)
    updated_after = '2013-10-20T19:20:30+01:00' # datetime | Only items updated at or after this timestamp (inclusive) (optional)
    updated_before = '2013-10-20T19:20:30+01:00' # datetime | Only items updated strictly before this timestamp (optional)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Workflow Runs Handler
        api_response = await api_instance.list_workflow_runs(definition_id, sort_by=sort_by, limit=limit, offset=offset, created_after=created_after, created_before=created_before, updated_after=updated_after, updated_before=updated_before, sort_dir=sort_dir)
        print("The response of WorkflowDefinitionsApi->list_workflow_runs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowDefinitionsApi->list_workflow_runs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **definition_id** | **UUID**|  | 
 **sort_by** | [**WorkflowRunOrder**](.md)| Field to sort runs by (default: STARTED_AT) | [optional] 
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **created_after** | **datetime**| Only items created at or after this timestamp (inclusive) | [optional] 
 **created_before** | **datetime**| Only items created strictly before this timestamp | [optional] 
 **updated_after** | **datetime**| Only items updated at or after this timestamp (inclusive) | [optional] 
 **updated_before** | **datetime**| Only items updated strictly before this timestamp | [optional] 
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

# **update_workflow_definition**
> WorkflowDefinitionResponse update_workflow_definition(definition_id, update_workflow_definition_request)

**Synchronous variant:** `update_workflow_definition_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Update Workflow Definition Handler

Update a workflow definition (PUT semantics).

To move: provide ``parent_path_part_id``. Rejected with 409 while a
run is IN_PROGRESS, and with 409 ``sealed`` into an approved folder or
below one. Renaming or moving a workflow that is approved, or sits in an
approved folder, also returns 409 ``sealed``. The FOR UPDATE load serializes the move against run start,
which takes the same definition-row lock.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.update_workflow_definition_request import UpdateWorkflowDefinitionRequest
from ksapi.models.workflow_definition_response import WorkflowDefinitionResponse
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
    api_instance = ksapi.WorkflowDefinitionsApi(api_client)
    definition_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    update_workflow_definition_request = ksapi.UpdateWorkflowDefinitionRequest() # UpdateWorkflowDefinitionRequest | 

    try:
        # Update Workflow Definition Handler
        api_response = await api_instance.update_workflow_definition(definition_id, update_workflow_definition_request)
        print("The response of WorkflowDefinitionsApi->update_workflow_definition:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkflowDefinitionsApi->update_workflow_definition: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **definition_id** | **UUID**|  | 
 **update_workflow_definition_request** | [**UpdateWorkflowDefinitionRequest**](UpdateWorkflowDefinitionRequest.md)|  | 

### Return type

[**WorkflowDefinitionResponse**](WorkflowDefinitionResponse.md)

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

