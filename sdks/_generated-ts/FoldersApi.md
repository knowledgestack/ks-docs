# FoldersApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createFolder**](FoldersApi.md#createfolderoperation) | **POST** /v1/folders | Create Folder Handler |
| [**deleteFolder**](FoldersApi.md#deletefolder) | **DELETE** /v1/folders/{folder_id} | Delete Folder Handler |
| [**folderAction**](FoldersApi.md#folderaction) | **POST** /v1/folders/{folder_id} | Folder Action Handler |
| [**getFolder**](FoldersApi.md#getfolder) | **GET** /v1/folders/{folder_id} | Get Folder Handler |
| [**listFolderContents**](FoldersApi.md#listfoldercontents) | **GET** /v1/folders/{folder_id}/contents | List Folder Contents Handler |
| [**listFolders**](FoldersApi.md#listfolders) | **GET** /v1/folders | List Folders Handler |
| [**searchItems**](FoldersApi.md#searchitems) | **GET** /v1/folders/search | Search Items Handler |
| [**updateFolder**](FoldersApi.md#updatefolderoperation) | **PATCH** /v1/folders/{folder_id} | Update Folder Handler |



## createFolder

> FolderResponse createFolder(createFolderRequest)

Create Folder Handler

Create a new folder.  The folder is created as a child of the specified parent folder. It is automatically added to the end of the parent\&#39;s children list. Nothing new goes into an approved folder or below it (409 &#x60;&#x60;sealed&#x60;&#x60;).

### Example

```ts
import {
  Configuration,
  FoldersApi,
} from '@knowledge-stack/ksapi';
import type { CreateFolderOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FoldersApi(config);

  const body = {
    // CreateFolderRequest
    createFolderRequest: ...,
  } satisfies CreateFolderOperationRequest;

  try {
    const data = await api.createFolder(body);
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
| **createFolderRequest** | [CreateFolderRequest](CreateFolderRequest.md) |  | |

### Return type

[**FolderResponse**](FolderResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteFolder

> deleteFolder(folderId)

Delete Folder Handler

Move a folder and all its contents to trash.  A run output inside with a live published copy outside does not stop it: the copy stays, and a restore brings the output back. Only purging the folder from the trash asks what to do with such copies. A published copy inside is unlinked from its run output, as unpublishing does: Publish is available on the output again, and a restore brings the copy back as an ordinary approved document, not linked again.  409 &#x60;&#x60;sealed&#x60;&#x60; while an approved folder above it seals the folder; the folder\&#39;s own approval does not stop trashing it.

### Example

```ts
import {
  Configuration,
  FoldersApi,
} from '@knowledge-stack/ksapi';
import type { DeleteFolderRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FoldersApi(config);

  const body = {
    // string
    folderId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteFolderRequest;

  try {
    const data = await api.deleteFolder(body);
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
| **folderId** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## folderAction

> FolderActionResponse folderAction(folderId, action)

Folder Action Handler

Perform an action on a folder.  Currently supports: - &#x60;reembed&#x60;: Re-embed all documents in the folder and its subfolders.

### Example

```ts
import {
  Configuration,
  FoldersApi,
} from '@knowledge-stack/ksapi';
import type { FolderActionRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FoldersApi(config);

  const body = {
    // string
    folderId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // FolderAction | Action to perform
    action: ...,
  } satisfies FolderActionRequest;

  try {
    const data = await api.folderAction(body);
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
| **folderId** | `string` |  | [Defaults to `undefined`] |
| **action** | `FolderAction` | Action to perform | [Defaults to `undefined`] [Enum: reembed] |

### Return type

[**FolderActionResponse**](FolderActionResponse.md)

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


## getFolder

> FolderResponse getFolder(folderId, withTags)

Get Folder Handler

### Example

```ts
import {
  Configuration,
  FoldersApi,
} from '@knowledge-stack/ksapi';
import type { GetFolderRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FoldersApi(config);

  const body = {
    // string
    folderId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // boolean | Include tags in the response (default: false) (optional)
    withTags: true,
  } satisfies GetFolderRequest;

  try {
    const data = await api.getFolder(body);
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
| **folderId** | `string` |  | [Defaults to `undefined`] |
| **withTags** | `boolean` | Include tags in the response (default: false) | [Optional] [Defaults to `false`] |

### Return type

[**FolderResponse**](FolderResponse.md)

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


## listFolderContents

> PaginatedResponseAnnotatedUnionFolderResponseDocumentResponseWorkflowDefinitionResponseWorkflowRunResponseDat listFolderContents(folderId, maxDepth, sortOrder, ownerId, nameLike, withTags, limit, offset, approvalState, includeTagIds, excludeTagIds, createdAfter, createdBefore, updatedAfter, updatedBefore, sortDir)

List Folder Contents Handler

List all contents (folders and documents) under a folder.  Returns a discriminated union of FolderResponse and DocumentResponse items, distinguished by the &#x60;part_type&#x60; field (\&quot;FOLDER\&quot; or \&quot;DOCUMENT\&quot;).  When with_tags&#x3D;true, each item includes a tags field with the full tag objects.  &#x60;&#x60;approval_state&#x60;&#x60; / &#x60;&#x60;include_tag_ids&#x60;&#x60; / &#x60;&#x60;exclude_tag_ids&#x60;&#x60; filter the result at the path_part layer: approval state on the item, tags matched by self-or-ancestor inheritance (include &#x3D; OR, exclude wins).  &#x60;&#x60;sort_dir&#x60;&#x60;, &#x60;&#x60;owner_id&#x60;&#x60;, &#x60;&#x60;name_like&#x60;&#x60;, the created_at/updated_at range filters, and the STATUS/OWNER/TAGS sorts apply to the direct-children listing only (&#x60;&#x60;max_depth&#x3D;1&#x60;&#x60;); combining them with a deeper traversal is a 400.  Name, owner, timestamp, tag or approval filters restrict discovery to readable /shared and personal paths for every role, including counts and pagination. Unfiltered browsing retains ordinary read access.  This is the preferred way to list folder contents when you need document metadata. For generic path traversal of folders only, use GET /path-parts.

### Example

```ts
import {
  Configuration,
  FoldersApi,
} from '@knowledge-stack/ksapi';
import type { ListFolderContentsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FoldersApi(config);

  const body = {
    // string
    folderId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | Maximum depth to traverse (1=direct children, default: 1) (optional)
    maxDepth: 56,
    // ContentsSortOrder | Sort order for results (default: LOGICAL) (optional)
    sortOrder: ...,
    // string | Filter to items owned by this user (optional)
    ownerId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Case-insensitive substring filter on the item name (optional)
    nameLike: nameLike_example,
    // boolean | Include tag IDs for each item (default: false) (optional)
    withTags: true,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
    // Array<PathPartApprovalState> | Keep only items in these approval states (repeatable): not_required, pending, approved, rejected (changes requested). (optional)
    approvalState: ...,
    // Array<string> | Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). (optional)
    includeTagIds: ...,
    // Array<string> | Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. (optional)
    excludeTagIds: ...,
    // Date | Only items created at or after this timestamp (inclusive) (optional)
    createdAfter: 2013-10-20T19:20:30+01:00,
    // Date | Only items created strictly before this timestamp (optional)
    createdBefore: 2013-10-20T19:20:30+01:00,
    // Date | Only items updated at or after this timestamp (inclusive) (optional)
    updatedAfter: 2013-10-20T19:20:30+01:00,
    // Date | Only items updated strictly before this timestamp (optional)
    updatedBefore: 2013-10-20T19:20:30+01:00,
    // SortDirection | Sort direction (ASC or DESC); overrides the field\'s natural default. Every sort field supports both directions. (optional)
    sortDir: ...,
  } satisfies ListFolderContentsRequest;

  try {
    const data = await api.listFolderContents(body);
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
| **folderId** | `string` |  | [Defaults to `undefined`] |
| **maxDepth** | `number` | Maximum depth to traverse (1&#x3D;direct children, default: 1) | [Optional] [Defaults to `1`] |
| **sortOrder** | `ContentsSortOrder` | Sort order for results (default: LOGICAL) | [Optional] [Defaults to `undefined`] [Enum: LOGICAL, NAME, UPDATED_AT, CREATED_AT, STATUS, OWNER, TAGS] |
| **ownerId** | `string` | Filter to items owned by this user | [Optional] [Defaults to `undefined`] |
| **nameLike** | `string` | Case-insensitive substring filter on the item name | [Optional] [Defaults to `undefined`] |
| **withTags** | `boolean` | Include tag IDs for each item (default: false) | [Optional] [Defaults to `false`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **approvalState** | `Array<PathPartApprovalState>` | Keep only items in these approval states (repeatable): not_required, pending, approved, rejected (changes requested). | [Optional] |
| **includeTagIds** | `Array<string>` | Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). | [Optional] |
| **excludeTagIds** | `Array<string>` | Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. | [Optional] |
| **createdAfter** | `Date` | Only items created at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **createdBefore** | `Date` | Only items created strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **updatedAfter** | `Date` | Only items updated at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **updatedBefore** | `Date` | Only items updated strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **sortDir** | `SortDirection` | Sort direction (ASC or DESC); overrides the field\&#39;s natural default. Every sort field supports both directions. | [Optional] [Defaults to `undefined`] [Enum: ASC, DESC] |

### Return type

[**PaginatedResponseAnnotatedUnionFolderResponseDocumentResponseWorkflowDefinitionResponseWorkflowRunResponseDat**](PaginatedResponseAnnotatedUnionFolderResponseDocumentResponseWorkflowDefinitionResponseWorkflowRunResponseDat.md)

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


## listFolders

> PaginatedResponseFolderResponse listFolders(parentPathPartId, sortOrder, ownerId, withTags, limit, offset, createdAfter, createdBefore, updatedAfter, updatedBefore, sortDir)

List Folders Handler

List child folders of a parent folder.  Returns only direct child folders (depth&#x3D;1) of the specified parent. If parent_path_part_id is not provided, lists top-level folders.  At root level, the /users folder is hidden and replaced with the current user\&#39;s personal folder (/users/{user_id}) displayed as \&quot;Private\&quot;.  Owner or timestamp filters restrict discovery to readable /shared and personal paths for every role. Unfiltered browsing retains ordinary read access.

### Example

```ts
import {
  Configuration,
  FoldersApi,
} from '@knowledge-stack/ksapi';
import type { ListFoldersRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FoldersApi(config);

  const body = {
    // string | Parent PathPart ID (defaults to root) (optional)
    parentPathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // PathOrder | Sort order for results (default: LOGICAL) (optional)
    sortOrder: ...,
    // string | Filter to folders owned by this user (optional)
    ownerId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // boolean | Include tags in the response (default: false) (optional)
    withTags: true,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
    // Date | Only items created at or after this timestamp (inclusive) (optional)
    createdAfter: 2013-10-20T19:20:30+01:00,
    // Date | Only items created strictly before this timestamp (optional)
    createdBefore: 2013-10-20T19:20:30+01:00,
    // Date | Only items updated at or after this timestamp (inclusive) (optional)
    updatedAfter: 2013-10-20T19:20:30+01:00,
    // Date | Only items updated strictly before this timestamp (optional)
    updatedBefore: 2013-10-20T19:20:30+01:00,
    // SortDirection | Sort direction (ASC or DESC); overrides the field\'s natural default. Every sort field supports both directions. (optional)
    sortDir: ...,
  } satisfies ListFoldersRequest;

  try {
    const data = await api.listFolders(body);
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
| **parentPathPartId** | `string` | Parent PathPart ID (defaults to root) | [Optional] [Defaults to `undefined`] |
| **sortOrder** | `PathOrder` | Sort order for results (default: LOGICAL) | [Optional] [Defaults to `undefined`] [Enum: LOGICAL, NAME, UPDATED_AT, CREATED_AT] |
| **ownerId** | `string` | Filter to folders owned by this user | [Optional] [Defaults to `undefined`] |
| **withTags** | `boolean` | Include tags in the response (default: false) | [Optional] [Defaults to `false`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **createdAfter** | `Date` | Only items created at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **createdBefore** | `Date` | Only items created strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **updatedAfter** | `Date` | Only items updated at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **updatedBefore** | `Date` | Only items updated strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **sortDir** | `SortDirection` | Sort direction (ASC or DESC); overrides the field\&#39;s natural default. Every sort field supports both directions. | [Optional] [Defaults to `undefined`] [Enum: ASC, DESC] |

### Return type

[**PaginatedResponseFolderResponse**](PaginatedResponseFolderResponse.md)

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


## searchItems

> SearchItemsResponse searchItems(nameLike, partType, sortOrder, withTags, parentPathPartId, runPathPartId, limit, offset, documentType, ownerId, createdAfter, createdBefore, updatedAfter, updatedBefore, includeTagIds, excludeTagIds)

Search Items Handler

Search for folders, documents, connectors and workflows.  Every word of the query must appear in the item\&#39;s name or in a folder on the way to it; items named after the query rank above items that merely sit in a folder named after it. Matching is case-insensitive and served by trigram indexes, with a typo-tolerant fallback on names when nothing matches strictly. Results are filtered by the current user\&#39;s path permissions and limited to /shared and the caller\&#39;s personal folder for every role. An explicit parent scope only narrows those discovery roots.  Owner, document type, timestamp and tag filters narrow both the page and &#x60;&#x60;counts_by_type&#x60;&#x60;; &#x60;&#x60;part_type&#x60;&#x60; narrows the page only, so the chips keep every type\&#39;s count.

### Example

```ts
import {
  Configuration,
  FoldersApi,
} from '@knowledge-stack/ksapi';
import type { SearchItemsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FoldersApi(config);

  const body = {
    // string | Case-insensitive partial name search
    nameLike: nameLike_example,
    // Array<SearchablePartType> | Filter by item type; repeat the parameter to select several (default: all searchable types) (optional)
    partType: ...,
    // SearchSortOrder | Sort order for results (default: RELEVANCE) (optional)
    sortOrder: ...,
    // boolean | Include tags in the response (default: false) (optional)
    withTags: true,
    // string | Scope search to descendants of this folder\'s path part (optional)
    parentPathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | The workflow run searching. A run\'s inputs and outputs are found only by a search that names the run or is scoped inside it; their published copies are found by every search. (optional)
    runPathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
    // Array<DocumentType> | Only documents of these types; repeat the parameter to select several (default: every type, every item kind) (optional)
    documentType: ...,
    // string | Only items owned by this user (optional)
    ownerId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // Date | Only items created at or after this timestamp (inclusive) (optional)
    createdAfter: 2013-10-20T19:20:30+01:00,
    // Date | Only items created strictly before this timestamp (optional)
    createdBefore: 2013-10-20T19:20:30+01:00,
    // Date | Only items updated at or after this timestamp (inclusive) (optional)
    updatedAfter: 2013-10-20T19:20:30+01:00,
    // Date | Only items updated strictly before this timestamp (optional)
    updatedBefore: 2013-10-20T19:20:30+01:00,
    // Array<string> | Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). (optional)
    includeTagIds: ...,
    // Array<string> | Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. (optional)
    excludeTagIds: ...,
  } satisfies SearchItemsRequest;

  try {
    const data = await api.searchItems(body);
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
| **nameLike** | `string` | Case-insensitive partial name search | [Defaults to `undefined`] |
| **partType** | `Array<SearchablePartType>` | Filter by item type; repeat the parameter to select several (default: all searchable types) | [Optional] |
| **sortOrder** | `SearchSortOrder` | Sort order for results (default: RELEVANCE) | [Optional] [Defaults to `undefined`] [Enum: RELEVANCE, NAME, UPDATED_AT, CREATED_AT] |
| **withTags** | `boolean` | Include tags in the response (default: false) | [Optional] [Defaults to `false`] |
| **parentPathPartId** | `string` | Scope search to descendants of this folder\&#39;s path part | [Optional] [Defaults to `undefined`] |
| **runPathPartId** | `string` | The workflow run searching. A run\&#39;s inputs and outputs are found only by a search that names the run or is scoped inside it; their published copies are found by every search. | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **documentType** | `Array<DocumentType>` | Only documents of these types; repeat the parameter to select several (default: every type, every item kind) | [Optional] |
| **ownerId** | `string` | Only items owned by this user | [Optional] [Defaults to `undefined`] |
| **createdAfter** | `Date` | Only items created at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **createdBefore** | `Date` | Only items created strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **updatedAfter** | `Date` | Only items updated at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **updatedBefore** | `Date` | Only items updated strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **includeTagIds** | `Array<string>` | Keep only items that carry at least one of these tags on the item itself or any ancestor folder (repeatable, OR / tag inheritance). | [Optional] |
| **excludeTagIds** | `Array<string>` | Drop items that carry any of these tags on the item itself or any ancestor folder (repeatable). Takes precedence over include_tag_ids. | [Optional] |

### Return type

[**SearchItemsResponse**](SearchItemsResponse.md)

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


## updateFolder

> FolderResponse updateFolder(folderId, updateFolderRequest)

Update Folder Handler

Update a folder (rename, move, and/or toggle Qdrant exclusion).  To rename: provide &#x60;name&#x60; field. To move: provide &#x60;parent_path_part_id&#x60; field. To toggle Qdrant exclusion for this folder and its descendants: provide &#x60;exclude_from_qdrant&#x60; field. Any combination can be sent in a single request.  A rename or move returns 409 &#x60;&#x60;sealed&#x60;&#x60; while an approved folder above it seals the folder, and a move to a different parent also while the folder is approved itself or the destination is in an approved folder; &#x60;&#x60;sealed_by&#x60;&#x60; names the approved folder. Toggling Qdrant exclusion is not sealed.

### Example

```ts
import {
  Configuration,
  FoldersApi,
} from '@knowledge-stack/ksapi';
import type { UpdateFolderOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new FoldersApi(config);

  const body = {
    // string
    folderId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // UpdateFolderRequest
    updateFolderRequest: ...,
  } satisfies UpdateFolderOperationRequest;

  try {
    const data = await api.updateFolder(body);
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
| **folderId** | `string` |  | [Defaults to `undefined`] |
| **updateFolderRequest** | [UpdateFolderRequest](UpdateFolderRequest.md) |  | |

### Return type

[**FolderResponse**](FolderResponse.md)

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

