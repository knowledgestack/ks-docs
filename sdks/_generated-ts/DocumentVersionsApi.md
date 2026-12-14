# DocumentVersionsApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**attachCitedAsset**](DocumentVersionsApi.md#attachcitedasset) | **POST** /v1/document_versions/{version_id}/cited-asset | Attach Cited Asset Handler |
| [**clearDocumentVersionContents**](DocumentVersionsApi.md#cleardocumentversioncontents) | **DELETE** /v1/document_versions/{version_id}/contents | Clear Document Version Contents Handler |
| [**createDocumentVersion**](DocumentVersionsApi.md#createdocumentversion) | **POST** /v1/documents/{document_id}/versions | Create Document Version Handler |
| [**deleteDocumentVersion**](DocumentVersionsApi.md#deletedocumentversion) | **DELETE** /v1/document_versions/{version_id} | Delete Document Version Handler |
| [**documentVersionAction**](DocumentVersionsApi.md#documentversionaction) | **POST** /v1/document_versions/{version_id} | Document Version Action Handler |
| [**downloadDocumentVersion**](DocumentVersionsApi.md#downloaddocumentversion) | **POST** /v1/document_versions/{version_id}/download | Download Document Version Handler |
| [**getDocumentVersion**](DocumentVersionsApi.md#getdocumentversion) | **GET** /v1/document_versions/{version_id} | Get Document Version Handler |
| [**getDocumentVersionContents**](DocumentVersionsApi.md#getdocumentversioncontents) | **GET** /v1/document_versions/{version_id}/contents | Get Document Version Contents Handler |
| [**getDocumentVersionDiff**](DocumentVersionsApi.md#getdocumentversiondiff) | **GET** /v1/document_versions/{version_id}/diff | Get Document Version Diff Handler |
| [**listCitedDocuments**](DocumentVersionsApi.md#listciteddocuments) | **GET** /v1/document_versions/{version_id}/cited_documents | List Cited Documents Handler |
| [**listDocumentVersions**](DocumentVersionsApi.md#listdocumentversions) | **GET** /v1/document_versions | List Document Versions Handler |
| [**updateDocumentVersionMetadata**](DocumentVersionsApi.md#updatedocumentversionmetadata) | **PATCH** /v1/document_versions/{version_id}/metadata | Update Document Version Metadata Handler |



## attachCitedAsset

> attachCitedAsset(versionId, file)

Attach Cited Asset Handler

Store the agent\&#39;s cited copy of a version\&#39;s source as its cited_source_s3 sibling.  The clean &#x60;&#x60;source_s3&#x60;&#x60; is untouched — chunking, the FE viewer, and downloads keep using it and render citations from &#x60;&#x60;citation_anchors&#x60;&#x60;. The cited copy (KS Citation comments intact) is read only by the agent edit round-trip (&#x60;&#x60;ks_download_to_sandbox&#x60;&#x60;) so a follow-up chat re-extracts anchors instead of losing them. Each attach stores a new object and deletes the cited copy it replaces. Requires write access to the version; refused with 409 while the document is approved, since its citations are what was approved.

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { AttachCitedAssetRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string | DocumentVersion ID
    versionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // Blob
    file: BINARY_DATA_HERE,
  } satisfies AttachCitedAssetRequest;

  try {
    const data = await api.attachCitedAsset(body);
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
| **versionId** | `string` | DocumentVersion ID | [Defaults to `undefined`] |
| **file** | `Blob` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## clearDocumentVersionContents

> ClearVersionContentsResponse clearDocumentVersionContents(versionId)

Clear Document Version Contents Handler

Delete all sections and chunks under a document version.  Removes all content (sections and chunks) from the version while keeping the version itself intact. Used by the ingestion pipeline for idempotent re-processing.

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { ClearDocumentVersionContentsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string | DocumentVersion ID
    versionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies ClearDocumentVersionContentsRequest;

  try {
    const data = await api.clearDocumentVersionContents(body);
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
| **versionId** | `string` | DocumentVersion ID | [Defaults to `undefined`] |

### Return type

[**ClearVersionContentsResponse**](ClearVersionContentsResponse.md)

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


## createDocumentVersion

> DocumentVersionResponse createDocumentVersion(documentId)

Create Document Version Handler

Create a new version for a document.  Requires an active document checkout held by the caller. Acquire one via &#x60;&#x60;POST /v1/documents/{id}/checkout&#x60;&#x60; first and release it after; otherwise this returns 409 Conflict (\&quot;A document checkout is required to edit this document.\&quot;).  The version number is automatically incremented from the highest existing version.

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { CreateDocumentVersionRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string | Document ID
    documentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies CreateDocumentVersionRequest;

  try {
    const data = await api.createDocumentVersion(body);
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
| **documentId** | `string` | Document ID | [Defaults to `undefined`] |

### Return type

[**DocumentVersionResponse**](DocumentVersionResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteDocumentVersion

> deleteDocumentVersion(versionId)

Delete Document Version Handler

Delete a document version by its ID.  Requires an active document checkout held by the caller on the **parent document** (the version itself carries no lock). Acquire one via &#x60;&#x60;POST /v1/documents/{id}/checkout&#x60;&#x60; first; otherwise this returns 409 Conflict (\&quot;A document checkout is required to edit this document.\&quot;).  Cannot delete the active version of a document.

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { DeleteDocumentVersionRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string | DocumentVersion ID
    versionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteDocumentVersionRequest;

  try {
    const data = await api.deleteDocumentVersion(body);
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
| **versionId** | `string` | DocumentVersion ID | [Defaults to `undefined`] |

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


## documentVersionAction

> DocumentVersionActionResponse documentVersionAction(versionId, action)

Document Version Action Handler

Perform an action on a document version.  Supported actions: - &#x60;reembed&#x60;: Re-embed all chunks for this version into Qdrant.

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { DocumentVersionActionRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string | DocumentVersion ID
    versionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // DocumentVersionAction | Action to perform
    action: ...,
  } satisfies DocumentVersionActionRequest;

  try {
    const data = await api.documentVersionAction(body);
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
| **versionId** | `string` | DocumentVersion ID | [Defaults to `undefined`] |
| **action** | `DocumentVersionAction` | Action to perform | [Defaults to `undefined`] [Enum: reembed] |

### Return type

[**DocumentVersionActionResponse**](DocumentVersionActionResponse.md)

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


## downloadDocumentVersion

> DocumentDownloadResponse downloadDocumentVersion(versionId, artifact)

Download Document Version Handler

Issue a short-lived, audited download link for a specific version.  Records a &#x60;&#x60;document.downloaded&#x60;&#x60; audit event anchored to the document so the customer audit log captures who downloaded which version and when.

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { DownloadDocumentVersionRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string | DocumentVersion ID
    versionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // DownloadArtifact | Artifact to download: source, fast_plaintext, or transcript (media only) (optional)
    artifact: ...,
  } satisfies DownloadDocumentVersionRequest;

  try {
    const data = await api.downloadDocumentVersion(body);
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
| **versionId** | `string` | DocumentVersion ID | [Defaults to `undefined`] |
| **artifact** | `DownloadArtifact` | Artifact to download: source, fast_plaintext, or transcript (media only) | [Optional] [Defaults to `undefined`] [Enum: source, fast_plaintext, transcript] |

### Return type

[**DocumentDownloadResponse**](DocumentDownloadResponse.md)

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


## getDocumentVersion

> DocumentVersionResponse getDocumentVersion(versionId, includePageScreenshots)

Get Document Version Handler

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { GetDocumentVersionRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string | DocumentVersion ID
    versionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // boolean | When true, populate page_screenshot_urls with presigned URLs for every per-page WEBP screenshot the ingestion pipeline produced. Off by default to keep typical responses small. (optional)
    includePageScreenshots: true,
  } satisfies GetDocumentVersionRequest;

  try {
    const data = await api.getDocumentVersion(body);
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
| **versionId** | `string` | DocumentVersion ID | [Defaults to `undefined`] |
| **includePageScreenshots** | `boolean` | When true, populate page_screenshot_urls with presigned URLs for every per-page WEBP screenshot the ingestion pipeline produced. Off by default to keep typical responses small. | [Optional] [Defaults to `false`] |

### Return type

[**DocumentVersionResponse**](DocumentVersionResponse.md)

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


## getDocumentVersionContents

> PaginatedResponseAnnotatedUnionSectionContentItemChunkContentItemDiscriminator getDocumentVersionContents(versionId, sectionId, contentType, limit, offset)

Get Document Version Contents Handler

List all sections and chunks for a document version in depth-first logical order.  Returns a discriminated union of SectionContentItem and ChunkContentItem, distinguished by the &#x60;part_type&#x60; field (\&quot;SECTION\&quot; or \&quot;CHUNK\&quot;).  Use &#x60;content_type&#x60; to return only one type (e.g. &#x60;content_type&#x3D;CHUNK&#x60; for chunk-only pagination where offset/limit apply only to chunks).

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { GetDocumentVersionContentsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string | DocumentVersion ID
    versionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Optional section ID to scope traversal to a subtree (optional)
    sectionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // DocumentVersionContentTypeFilter | Filter by content type: SECTION or CHUNK. Omit to return both types. (optional)
    contentType: ...,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
  } satisfies GetDocumentVersionContentsRequest;

  try {
    const data = await api.getDocumentVersionContents(body);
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
| **versionId** | `string` | DocumentVersion ID | [Defaults to `undefined`] |
| **sectionId** | `string` | Optional section ID to scope traversal to a subtree | [Optional] [Defaults to `undefined`] |
| **contentType** | `DocumentVersionContentTypeFilter` | Filter by content type: SECTION or CHUNK. Omit to return both types. | [Optional] [Defaults to `undefined`] [Enum: SECTION, CHUNK] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |

### Return type

[**PaginatedResponseAnnotatedUnionSectionContentItemChunkContentItemDiscriminator**](PaginatedResponseAnnotatedUnionSectionContentItemChunkContentItemDiscriminator.md)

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


## getDocumentVersionDiff

> VersionDiffResponse getDocumentVersionDiff(versionId, fromVersionId)

Get Document Version Diff Handler

Side-by-side diff of a version against a previous one of the same document.  Diffs the two versions on the fly (no stored diff), so any pair of versions can be compared. &#x60;&#x60;from_version_id&#x60;&#x60; defaults to the immediate predecessor; the first version diffs against empty (all additions). Requires read permission on both versions. Viewing a diff is a sensitive read, so it emits a &#x60;&#x60;document.diff.viewed&#x60;&#x60; audit event (a durable write on this GET, by design — like a download).

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { GetDocumentVersionDiffRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string | The new (right) version ID
    versionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | The old (left) version; defaults to the predecessor (optional)
    fromVersionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetDocumentVersionDiffRequest;

  try {
    const data = await api.getDocumentVersionDiff(body);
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
| **versionId** | `string` | The new (right) version ID | [Defaults to `undefined`] |
| **fromVersionId** | `string` | The old (left) version; defaults to the predecessor | [Optional] [Defaults to `undefined`] |

### Return type

[**VersionDiffResponse**](VersionDiffResponse.md)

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


## listCitedDocuments

> PaginatedResponseCitedDocumentResponse listCitedDocuments(versionId, limit, offset)

List Cited Documents Handler

List the documents this version cites, most cited first, then by name.  Answers \&quot;what was this written from, and is it still current?\&quot;. Each cited document the caller may open appears once under its current name and path, with whether it has been replaced (&#x60;&#x60;newer_version_available&#x60;&#x60;) or a cited passage edited (&#x60;&#x60;cited_text_edited&#x60;&#x60;) since. Trashed and unreadable sources are left out of both &#x60;&#x60;items&#x60;&#x60; and &#x60;&#x60;total&#x60;&#x60;; the version\&#39;s citations still show them masked.

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { ListCitedDocumentsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string
    versionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
  } satisfies ListCitedDocumentsRequest;

  try {
    const data = await api.listCitedDocuments(body);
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
| **versionId** | `string` |  | [Defaults to `undefined`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |

### Return type

[**PaginatedResponseCitedDocumentResponse**](PaginatedResponseCitedDocumentResponse.md)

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


## listDocumentVersions

> PaginatedResponseDocumentVersionResponse listDocumentVersions(documentId, sortBy, uploaderUserId, limit, offset, createdAfter, createdBefore, updatedAfter, updatedBefore, sortDir)

List Document Versions Handler

List all versions for a document.  Returns versions ordered by version number ascending (v0, v1, v2...) by default.

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { ListDocumentVersionsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string | Document ID to list versions for
    documentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // DocumentVersionOrder | Field to sort versions by (default: VERSION) (optional)
    sortBy: ...,
    // string | Filter to versions created by this user (optional)
    uploaderUserId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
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
  } satisfies ListDocumentVersionsRequest;

  try {
    const data = await api.listDocumentVersions(body);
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
| **documentId** | `string` | Document ID to list versions for | [Defaults to `undefined`] |
| **sortBy** | `DocumentVersionOrder` | Field to sort versions by (default: VERSION) | [Optional] [Defaults to `undefined`] [Enum: VERSION, CREATED_AT] |
| **uploaderUserId** | `string` | Filter to versions created by this user | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **createdAfter** | `Date` | Only items created at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **createdBefore** | `Date` | Only items created strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **updatedAfter** | `Date` | Only items updated at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **updatedBefore** | `Date` | Only items updated strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **sortDir** | `SortDirection` | Sort direction (ASC or DESC); overrides the field\&#39;s natural default. Every sort field supports both directions. | [Optional] [Defaults to `undefined`] [Enum: ASC, DESC] |

### Return type

[**PaginatedResponseDocumentVersionResponse**](PaginatedResponseDocumentVersionResponse.md)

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


## updateDocumentVersionMetadata

> DocumentVersionResponse updateDocumentVersionMetadata(versionId, documentVersionMetadataUpdate)

Update Document Version Metadata Handler

Merge metadata fields into an existing document version\&#39;s metadata.  Non-null fields in the request body are merged. Existing metadata fields absent from the request are preserved. An explicit null for searchable_preview_s3 clears the preview.  When this PATCH settles an &#x60;&#x60;inputs/&#x60;&#x60; upload\&#39;s ingestion (an in-progress pipeline reaching a terminal state), it drives the parent workflow run forward: the two-step &#x60;&#x60;PENDING &lt;-&gt; NOT_STARTED&#x60;&#x60; toggle, plus auto-start / auto-fail for an &#x60;&#x60;auto_start&#x60;&#x60; run (see &#x60;&#x60;WorkflowRunStartService.auto_advance_on_input_settled&#x60;&#x60;).  Any settle pushes a tenant-wide &#x60;&#x60;document_detail_changed&#x60;&#x60;; a failed, cancelled or quota-limited one does so with the &#x60;&#x60;ingestion_failed&#x60;&#x60; kind so open views (the Ingestions page) refetch.

### Example

```ts
import {
  Configuration,
  DocumentVersionsApi,
} from '@knowledge-stack/ksapi';
import type { UpdateDocumentVersionMetadataRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentVersionsApi(config);

  const body = {
    // string | DocumentVersion ID
    versionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // DocumentVersionMetadataUpdate
    documentVersionMetadataUpdate: ...,
  } satisfies UpdateDocumentVersionMetadataRequest;

  try {
    const data = await api.updateDocumentVersionMetadata(body);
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
| **versionId** | `string` | DocumentVersion ID | [Defaults to `undefined`] |
| **documentVersionMetadataUpdate** | [DocumentVersionMetadataUpdate](DocumentVersionMetadataUpdate.md) |  | |

### Return type

[**DocumentVersionResponse**](DocumentVersionResponse.md)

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

