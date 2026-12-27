# PathPartApprovalsApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getPathPartApproval**](PathPartApprovalsApi.md#getpathpartapproval) | **GET** /v1/path-parts/{path_part_id}/approval | Get Path Part Approval Handler |
| [**setPathPartApproval**](PathPartApprovalsApi.md#setpathpartapproval) | **POST** /v1/path-parts/{path_part_id}/approval | Set Path Part Approval Handler |



## getPathPartApproval

> PathPartApprovalResponse getPathPartApproval(pathPartId)

Get Path Part Approval Handler

Return the current approval audit row for a path_part.  Exposes &#x60;&#x60;reviewer_id&#x60;&#x60; / &#x60;&#x60;reason&#x60;&#x60; and the decision timestamps so a caller can re-read who decided what and why. 404 if the path_part has no record: it never entered the approval flow. A withdrawn review keeps its record (&#x60;&#x60;status: pending&#x60;&#x60;, no reviewer) while the path_part\&#39;s &#x60;&#x60;approval_state&#x60;&#x60; is &#x60;&#x60;not_required&#x60;&#x60;.

### Example

```ts
import {
  Configuration,
  PathPartApprovalsApi,
} from '@knowledge-stack/ksapi';
import type { GetPathPartApprovalRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartApprovalsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetPathPartApprovalRequest;

  try {
    const data = await api.getPathPartApproval(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pathPartId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**PathPartApprovalResponse**](PathPartApprovalResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## setPathPartApproval

> PathPartApprovalResponse setPathPartApproval(pathPartId, setApprovalStateRequest)

Set Path Part Approval Handler

Set the approval state on a path_part.  | current ↓ / target → | pending                     | approved                  | rejected                      | not_required                     | | -------------------- | --------------------------- | ------------------------- | ----------------------------- | -------------------------------- | | not_required         | 200 request (409 for a run) | 409                       | 409                           | 200 once withdrawn (row), else 409 | | pending              | 200 (returns current row)   | 200 approve               | 200 request changes (409 run) | 200 withdraw (409 under a review) | | approved             | 200 unapprove               | 200 (returns current row; recorded on another version: approves the active one) | 409 | 409 | | rejected             | 200 request again           | 200 approve               | 200 (a repeat: current row; another reviewer, reason or version: records it) | 200 withdraw (409 under a review) |  &#x60;&#x60;reason&#x60;&#x60; is forwarded to whichever service method handles the transition and persisted on the audit row (for &#x60;&#x60;approved&#x60;&#x60; and &#x60;&#x60;rejected&#x60;&#x60;) or captured in the corresponding event payload (for &#x60;&#x60;pending&#x60;&#x60; and &#x60;&#x60;not_required&#x60;&#x60;).  A run is approved once it has completed (409 &#x60;&#x60;run_not_completed&#x60;&#x60;); its outputs are reviewed in any state, a failed or stopped run\&#39;s only once a person puts them up for review. The item and the caller\&#39;s grants are read again under the tenant gate, so a move or a reduced grant that committed while the request waited counts; a request for review that finds the item approved meanwhile is a 409 &#x60;&#x60;conflict&#x60;&#x60;.  &#x60;&#x60;rejected&#x60;&#x60; requests changes, shown as \&quot;Changes requested\&quot;, with a &#x60;&#x60;reason&#x60;&#x60; (422 without one): the item stays writable so it can be revised, and the folder or run above it cannot be approved until it is approved, directly or after a writer requests approval again. A run is approved whole: request changes to its outputs.  &#x60;&#x60;not_required&#x60;&#x60; withdraws a review, pending or with changes requested: the record keeps no decision (&#x60;&#x60;status: pending&#x60;&#x60;; reviewer, reason and version cleared) and the &#x60;&#x60;approval.withdrawn&#x60;&#x60; event keeps what was withdrawn. A run\&#39;s review follows its workflow, so a run, and an item under a run that is pending or approved, are refused with 409 &#x60;&#x60;approval_required_by_workflow&#x60;&#x60;. An item below a folder in review, pending or with changes requested, is refused with 409 &#x60;&#x60;conflict&#x60;&#x60;: the folder\&#39;s review covers it. Withdrawing the folder leaves what its review enrolled in review, each item then withdrawn on its own.  For a USER, requesting and withdrawing need write access and approving, requesting changes and unapproving need approve access; OWNER and ADMIN bypass path permissions. Unapproving is for OWNER/ADMIN and the recorded reviewer. Unapproving a published copy unpublishes it, so it is for whoever may unpublish its output: OWNER/ADMIN, anyone with approve access to the output, the copy\&#39;s reviewer (the output\&#39;s approver, or the publisher of an output that needed no approval) and the copy\&#39;s publisher, who need no approve grant. Agents can neither approve, request changes, unapprove nor withdraw a review (403). A workflow run cannot be requested (409, after the access check): it is put up for approval when it completes, if its workflow requires approval.  Approving a document, or requesting changes to it, may name the version reviewed (&#x60;&#x60;version_id&#x60;&#x60;). If another version is active by then, the call is refused with 409 &#x60;&#x60;approval_version_mismatch&#x60;&#x60;, whose &#x60;&#x60;current_version_id&#x60;&#x60; names it, and nothing changes. A repeat returns its row; a request for changes repeats only with the same reviewer and reason. &#x60;&#x60;version_id&#x60;&#x60; on any item but a document is a 400, and with &#x60;&#x60;pending&#x60;&#x60; or &#x60;&#x60;not_required&#x60;&#x60; a 422.  Approving a dashboard that has no published version, or has unpublished changes, is refused (409 &#x60;&#x60;dashboard_not_ready&#x60;&#x60;), so what was reviewed is what is published.  Approving an output of a completed run that auto-publishes then publishes it (&#x60;&#x60;publishes_on_approval&#x60;&#x60;); a failed or stopped run\&#39;s approved output is published by hand. Unapproving a run output, a run (with its approved outputs) or a published copy moves the copy to the trash and unlinks it, so the output can be edited and published again.

### Example

```ts
import {
  Configuration,
  PathPartApprovalsApi,
} from '@knowledge-stack/ksapi';
import type { SetPathPartApprovalRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PathPartApprovalsApi(config);

  const body = {
    // string
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // SetApprovalStateRequest
    setApprovalStateRequest: ...,
  } satisfies SetPathPartApprovalRequest;

  try {
    const data = await api.setPathPartApproval(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pathPartId** | `string` |  | [Defaults to `undefined`] |
| **setApprovalStateRequest** | [SetApprovalStateRequest](SetApprovalStateRequest.md) |  | |

### Return type

[**PathPartApprovalResponse**](PathPartApprovalResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

