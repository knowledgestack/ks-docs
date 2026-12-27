# ksapi.PathPartApprovalsApi

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_path_part_approval**](PathPartApprovalsApi.md#get_path_part_approval) | **GET** /v1/path-parts/{path_part_id}/approval | Get Path Part Approval Handler
[**set_path_part_approval**](PathPartApprovalsApi.md#set_path_part_approval) | **POST** /v1/path-parts/{path_part_id}/approval | Set Path Part Approval Handler


# **get_path_part_approval**
> PathPartApprovalResponse get_path_part_approval(path_part_id)

**Synchronous variant:** `get_path_part_approval_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Path Part Approval Handler

Return the current approval audit row for a path_part.

Exposes ``reviewer_id`` / ``reason`` and
the decision timestamps so a caller can re-read who decided what and
why. 404 if the path_part has no record: it never entered the approval
flow. A withdrawn review keeps its record (``status: pending``, no
reviewer) while the path_part's ``approval_state`` is ``not_required``.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.path_part_approval_response import PathPartApprovalResponse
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
    api_instance = ksapi.PathPartApprovalsApi(api_client)
    path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Get Path Part Approval Handler
        api_response = await api_instance.get_path_part_approval(path_part_id)
        print("The response of PathPartApprovalsApi->get_path_part_approval:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PathPartApprovalsApi->get_path_part_approval: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **path_part_id** | **UUID**|  | 

### Return type

[**PathPartApprovalResponse**](PathPartApprovalResponse.md)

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

# **set_path_part_approval**
> PathPartApprovalResponse set_path_part_approval(path_part_id, set_approval_state_request)

**Synchronous variant:** `set_path_part_approval_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Set Path Part Approval Handler

Set the approval state on a path_part.

| current ↓ / target → | pending                     | approved                  | rejected                      | not_required                     |
| -------------------- | --------------------------- | ------------------------- | ----------------------------- | -------------------------------- |
| not_required         | 200 request (409 for a run) | 409                       | 409                           | 200 once withdrawn (row), else 409 |
| pending              | 200 (returns current row)   | 200 approve               | 200 request changes (409 run) | 200 withdraw (409 under a review) |
| approved             | 200 unapprove               | 200 (returns current row; recorded on another version: approves the active one) | 409 | 409 |
| rejected             | 200 request again           | 200 approve               | 200 (a repeat: current row; another reviewer, reason or version: records it) | 200 withdraw (409 under a review) |

``reason`` is forwarded to whichever service method handles the
transition and persisted on the audit row (for ``approved`` and
``rejected``) or captured in the corresponding event payload (for
``pending`` and ``not_required``).

A run is approved once it has completed (409 ``run_not_completed``); its
outputs are reviewed in any state, a failed or stopped run's only once a
person puts them up for review. The item and the caller's grants
are read again under the tenant gate, so a move or a reduced grant that
committed while the request waited counts; a request for review that
finds the item approved meanwhile is a 409 ``conflict``.

``rejected`` requests changes, shown as "Changes requested", with a
``reason`` (422 without one): the item stays writable so it can be
revised, and the folder or run above it cannot be approved until it is
approved, directly or after a writer requests approval again. A run is
approved whole: request changes to its outputs.

``not_required`` withdraws a review, pending or with changes requested:
the record keeps no decision (``status: pending``; reviewer, reason and
version cleared) and the ``approval.withdrawn`` event keeps what was
withdrawn. A run's review follows its workflow, so a run, and an item
under a run that is pending or approved, are refused with 409
``approval_required_by_workflow``. An item below a folder in review,
pending or with changes requested, is refused with 409 ``conflict``: the
folder's review covers it. Withdrawing the folder leaves
what its review enrolled in review, each item then withdrawn on its own.

For a USER, requesting and withdrawing need write access and approving,
requesting changes and unapproving need approve access; OWNER and ADMIN
bypass path permissions. Unapproving
is for OWNER/ADMIN and the recorded reviewer. Unapproving a published
copy unpublishes it, so it is for whoever may unpublish its output:
OWNER/ADMIN, anyone with approve access to the output, the copy's
reviewer (the output's approver, or the publisher of an output that
needed no approval) and the copy's publisher, who need no approve grant.
Agents can neither approve, request changes, unapprove nor withdraw a
review (403). A workflow run cannot be
requested (409, after the access check): it is put up for approval when
it completes, if its workflow requires approval.

Approving a document, or requesting changes to it, may name the version
reviewed (``version_id``). If another version is active by then, the call
is refused with 409 ``approval_version_mismatch``, whose
``current_version_id`` names it, and nothing changes. A repeat returns its
row; a request for changes repeats only with the same reviewer and reason.
``version_id`` on any item but a document is a 400, and with ``pending``
or ``not_required`` a 422.

Approving a dashboard that has no published version, or has unpublished
changes, is refused (409 ``dashboard_not_ready``), so what was reviewed
is what is published.

Approving an output of a completed run that auto-publishes then publishes
it (``publishes_on_approval``); a failed or stopped run's approved output
is published by hand.
Unapproving a run output, a run (with its approved outputs) or a published
copy moves the copy to the trash and unlinks it, so the output can be
edited and published again.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.path_part_approval_response import PathPartApprovalResponse
from ksapi.models.set_approval_state_request import SetApprovalStateRequest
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
    api_instance = ksapi.PathPartApprovalsApi(api_client)
    path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    set_approval_state_request = ksapi.SetApprovalStateRequest() # SetApprovalStateRequest | 

    try:
        # Set Path Part Approval Handler
        api_response = await api_instance.set_path_part_approval(path_part_id, set_approval_state_request)
        print("The response of PathPartApprovalsApi->set_path_part_approval:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PathPartApprovalsApi->set_path_part_approval: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **path_part_id** | **UUID**|  | 
 **set_approval_state_request** | [**SetApprovalStateRequest**](SetApprovalStateRequest.md)|  | 

### Return type

[**PathPartApprovalResponse**](PathPartApprovalResponse.md)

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

