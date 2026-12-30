# DocumentsApi

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**abortDocumentUpload**](DocumentsApi.md#abortdocumentupload) | **DELETE** /v1/documents/uploads | Abort Document Upload Handler |
| [**completeDocumentUpload**](DocumentsApi.md#completedocumentupload) | **POST** /v1/documents/uploads/complete | Complete Document Upload Handler |
| [**createDocument**](DocumentsApi.md#createdocumentoperation) | **POST** /v1/documents | Create Document Handler |
| [**createDocumentUpload**](DocumentsApi.md#createdocumentupload) | **POST** /v1/documents/uploads | Create Document Upload Handler |
| [**deleteDocument**](DocumentsApi.md#deletedocument) | **DELETE** /v1/documents/{document_id} | Delete Document Handler |
| [**downloadDocument**](DocumentsApi.md#downloaddocument) | **POST** /v1/documents/{document_id}/download | Download Document Handler |
| [**getDocument**](DocumentsApi.md#getdocument) | **GET** /v1/documents/{document_id} | Get Document Handler |
| [**getDocumentUploadStatus**](DocumentsApi.md#getdocumentuploadstatus) | **GET** /v1/documents/uploads/parts | Get Document Upload Status Handler |
| [**ingestDocument**](DocumentsApi.md#ingestdocument) | **POST** /v1/documents/ingest | Ingest Document Handler |
| [**ingestDocumentVersion**](DocumentsApi.md#ingestdocumentversion) | **POST** /v1/documents/{document_id}/ingest | Ingest Document Version Handler |
| [**ingestZip**](DocumentsApi.md#ingestzip) | **POST** /v1/documents/ingest-zip | Ingest Zip Handler |
| [**listCitingDocuments**](DocumentsApi.md#listcitingdocuments) | **GET** /v1/documents/{document_id}/citing_documents | List Citing Documents Handler |
| [**listDocuments**](DocumentsApi.md#listdocuments) | **GET** /v1/documents | List Documents Handler |
| [**listRecentDocuments**](DocumentsApi.md#listrecentdocuments) | **GET** /v1/documents/recent | List Recent Documents Handler |
| [**updateDocument**](DocumentsApi.md#updatedocumentoperation) | **PATCH** /v1/documents/{document_id} | Update Document Handler |
| [**uploadDocumentPart**](DocumentsApi.md#uploaddocumentpart) | **PUT** /v1/documents/uploads/parts/{part_number} | Upload Document Part Handler |



## abortDocumentUpload

> abortDocumentUpload(xUploadToken)

Abort Document Upload Handler

Discard an in-progress resumable upload and its parts.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { AbortDocumentUploadRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // string
    xUploadToken: xUploadToken_example,
  } satisfies AbortDocumentUploadRequest;

  try {
    const data = await api.abortDocumentUpload(body);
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
| **xUploadToken** | `string` |  | [Defaults to `undefined`] |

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


## completeDocumentUpload

> IngestDocumentResponse completeDocumentUpload(completeUploadRequest)

Complete Document Upload Handler

Assemble the uploaded parts, create the document, and start ingestion.  A stored-only file returns &#x60;&#x60;workflow_id&#x3D;null&#x60;&#x60; and no &#x60;&#x60;Location&#x60;&#x60; header. A folder approved since the upload opened returns 409 &#x60;&#x60;sealed&#x60;&#x60; before the parts are assembled, so the upload can still be completed after an unapproval, or aborted.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { CompleteDocumentUploadRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // CompleteUploadRequest
    completeUploadRequest: ...,
  } satisfies CompleteDocumentUploadRequest;

  try {
    const data = await api.completeDocumentUpload(body);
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
| **completeUploadRequest** | [CompleteUploadRequest](CompleteUploadRequest.md) |  | |

### Return type

[**IngestDocumentResponse**](IngestDocumentResponse.md)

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


## createDocument

> DocumentResponse createDocument(createDocumentRequest)

Create Document Handler

Create a new document with initial v0 version.  The document is created as a child of the specified parent folder. An initial version (v0) is automatically created. Into an approved folder, or below one, returns 409 &#x60;&#x60;sealed&#x60;&#x60;; in a workflow run waiting for approval, the document waits for approval too.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { CreateDocumentOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // CreateDocumentRequest
    createDocumentRequest: ...,
  } satisfies CreateDocumentOperationRequest;

  try {
    const data = await api.createDocument(body);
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
| **createDocumentRequest** | [CreateDocumentRequest](CreateDocumentRequest.md) |  | |

### Return type

[**DocumentResponse**](DocumentResponse.md)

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


## createDocumentUpload

> CreateUploadResponse createDocumentUpload(createUploadRequest)

Create Document Upload Handler

Begin a resumable multipart upload for a large file (audio/video/…).  Returns an opaque &#x60;&#x60;upload_token&#x60;&#x60;. Stream the file as parts to &#x60;&#x60;PUT /v1/documents/uploads/parts/{part_number}&#x60;&#x60; (every part except the last at least 5 MiB), then &#x60;&#x60;POST /v1/documents/uploads/complete&#x60;&#x60;. A dropped part is re-sent alone — &#x60;&#x60;GET /v1/documents/uploads/parts&#x60;&#x60; reports what landed. Into an approved folder, or below one, returns 409 &#x60;&#x60;sealed&#x60;&#x60; here, before any part is sent, and again at &#x60;&#x60;complete&#x60;&#x60; if it was approved meanwhile. A retry whose &#x60;&#x60;idempotency_key&#x60;&#x60; matches a document that landed before the approval is let through, and &#x60;&#x60;complete&#x60;&#x60; replays that document.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { CreateDocumentUploadRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // CreateUploadRequest
    createUploadRequest: ...,
  } satisfies CreateDocumentUploadRequest;

  try {
    const data = await api.createDocumentUpload(body);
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
| **createUploadRequest** | [CreateUploadRequest](CreateUploadRequest.md) |  | |

### Return type

[**CreateUploadResponse**](CreateUploadResponse.md)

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


## deleteDocument

> deleteDocument(documentId)

Delete Document Handler

Move a document and all its contents to trash.  Requires an active document checkout held by the caller. Acquire one via &#x60;&#x60;POST /v1/documents/{id}/checkout&#x60;&#x60; first; otherwise this returns 409 Conflict (\&quot;A document checkout is required to edit this document.\&quot;).  A published copy is approved, and a run output whose published copy is live is sealed by it, so both answer 409 &#x60;&#x60;sealed&#x60;&#x60; here: unpublish the output, or unapprove it or the copy, first. Trashing a folder above a copy unlinks it from its run output, as unpublishing does: Publish is available on the output again, and a restore brings the copy back as an ordinary approved document, not linked again.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { DeleteDocumentRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // string
    documentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteDocumentRequest;

  try {
    const data = await api.deleteDocument(body);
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
| **documentId** | `string` |  | [Defaults to `undefined`] |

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


## downloadDocument

> DocumentDownloadResponse downloadDocument(documentId, artifact)

Download Document Handler

Issue a short-lived, audited download link for a document\&#39;s active version.  Records a &#x60;&#x60;document.downloaded&#x60;&#x60; audit event so the customer audit log captures who downloaded which document/version and when.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { DownloadDocumentRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // string
    documentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // DownloadArtifact | Artifact to download: source, fast_plaintext, or transcript (media only) (optional)
    artifact: ...,
  } satisfies DownloadDocumentRequest;

  try {
    const data = await api.downloadDocument(body);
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
| **documentId** | `string` |  | [Defaults to `undefined`] |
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


## getDocument

> DocumentResponse getDocument(documentId, withTags)

Get Document Handler

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { GetDocumentRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // string
    documentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // boolean | Include tags in the response (default: false) (optional)
    withTags: true,
  } satisfies GetDocumentRequest;

  try {
    const data = await api.getDocument(body);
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
| **documentId** | `string` |  | [Defaults to `undefined`] |
| **withTags** | `boolean` | Include tags in the response (default: false) | [Optional] [Defaults to `false`] |

### Return type

[**DocumentResponse**](DocumentResponse.md)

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


## getDocumentUploadStatus

> UploadStatusResponse getDocumentUploadStatus(xUploadToken)

Get Document Upload Status Handler

Report which parts S3 already holds so the client resumes the rest.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { GetDocumentUploadStatusRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // string
    xUploadToken: xUploadToken_example,
  } satisfies GetDocumentUploadStatusRequest;

  try {
    const data = await api.getDocumentUploadStatus(body);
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
| **xUploadToken** | `string` |  | [Defaults to `undefined`] |

### Return type

[**UploadStatusResponse**](UploadStatusResponse.md)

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


## ingestDocument

> IngestDocumentResponse ingestDocument(file, pathPartId, name, tagIds, idempotencyKey, ingestUntil, ingestionMode, chunkType, secondaryTaxonomy, pageDpi, workflowRunId, workflowDefinitionId)

Ingest Document Handler

Store a file as a new document and version.  A stored-only file returns 201 with &#x60;&#x60;workflow_id&#x3D;null&#x60;&#x60; when it is ready for download. For asynchronous uploads, poll the ingestion status URL in &#x60;&#x60;Location&#x60;&#x60;. Into an approved folder, or below one, returns 409 &#x60;&#x60;sealed&#x60;&#x60; before anything is stored; &#x60;&#x60;sealed_by&#x60;&#x60; names it.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { IngestDocumentRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // Blob
    file: BINARY_DATA_HERE,
    // string | Parent path part ID (must be a FOLDER type)
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Document name (defaults to filename) (optional)
    name: name_example,
    // Array<string> | Tag IDs applied to the created document. (optional)
    tagIds: ...,
    // string | Opt-in key: a repeat with the same key at the same (parent, name) replays the existing document instead of a 409. (optional)
    idempotencyKey: idempotencyKey_example,
    // IngestUntil (optional)
    ingestUntil: ...,
    // IngestionMode (optional)
    ingestionMode: ...,
    // ChunkType (optional)
    chunkType: ...,
    // ImageTaxonomy (optional)
    secondaryTaxonomy: ...,
    // number | DPI for PDF page screenshots (default 72, min 36, max 216). (optional)
    pageDpi: 56,
    // string | Workflow run context for assumed agent uploads. (optional)
    workflowRunId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Workflow definition context for assumed agent uploads. (optional)
    workflowDefinitionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies IngestDocumentRequest;

  try {
    const data = await api.ingestDocument(body);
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
| **file** | `Blob` |  | [Defaults to `undefined`] |
| **pathPartId** | `string` | Parent path part ID (must be a FOLDER type) | [Defaults to `undefined`] |
| **name** | `string` | Document name (defaults to filename) | [Optional] [Defaults to `undefined`] |
| **tagIds** | `Array<string>` | Tag IDs applied to the created document. | [Optional] |
| **idempotencyKey** | `string` | Opt-in key: a repeat with the same key at the same (parent, name) replays the existing document instead of a 409. | [Optional] [Defaults to `undefined`] |
| **ingestUntil** | `IngestUntil` |  | [Optional] [Defaults to `undefined`] [Enum: NO_PIPELINE, XLSX_RECALC_ONLY, CHUNKS_READY, CHUNKS_ENRICHED, FULL_PIPELINE] |
| **ingestionMode** | `IngestionMode` |  | [Optional] [Defaults to `undefined`] [Enum: high_accuracy, standard, single_chunk, media] |
| **chunkType** | `ChunkType` |  | [Optional] [Defaults to `undefined`] [Enum: TEXT, EMAIL, TABLE, IMAGE, HTML, UNKNOWN] |
| **secondaryTaxonomy** | `ImageTaxonomy` |  | [Optional] [Defaults to `undefined`] [Enum: picture, slide, flowchart] |
| **pageDpi** | `number` | DPI for PDF page screenshots (default 72, min 36, max 216). | [Optional] [Defaults to `72`] |
| **workflowRunId** | `string` | Workflow run context for assumed agent uploads. | [Optional] [Defaults to `undefined`] |
| **workflowDefinitionId** | `string` | Workflow definition context for assumed agent uploads. | [Optional] [Defaults to `undefined`] |

### Return type

[**IngestDocumentResponse**](IngestDocumentResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Successful Response |  * Location - Poll this ingestion-status resource until the pipeline reaches a terminal state. Absent for a stored-only file, which starts no ingestion. <br>  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## ingestDocumentVersion

> IngestDocumentResponse ingestDocumentVersion(documentId, file, baseVersionId, ingestUntil, ingestionMode, chunkType, secondaryTaxonomy, pageDpi, workflowRunId, workflowDefinitionId)

Ingest Document Version Handler

Upload a new file for an existing document, creating a new version and triggering ingestion.  Requires an active document checkout held by the caller. Acquire one via &#x60;&#x60;POST /v1/documents/{id}/checkout&#x60;&#x60; first and release it after; otherwise this returns 409 Conflict (\&quot;A document checkout is required to edit this document.\&quot;).  The file must be the document\&#39;s type (a PDF document takes only PDF versions; &#x60;&#x60;.md&#x60;&#x60; and &#x60;&#x60;.txt&#x60;&#x60; are both PLAINTEXT); any other type is a 400.  Creates a new document version (incrementing the highest version number), uploads the file to S3, and starts the ingestion workflow. Upon successful ingestion, the new version is automatically activated (set as the document\&#39;s active_version) and the old version\&#39;s Qdrant points are deactivated.  A stored-only replacement becomes active at registration and returns &#x60;&#x60;workflow_id&#x3D;null&#x60;&#x60;. For asynchronous uploads, poll the job URL in &#x60;&#x60;Location&#x60;&#x60;.  In-app edits send &#x60;&#x60;base_version_id&#x60;&#x60; to inherit that version\&#39;s citation anchors, including anchors on edited content. A stale base or a newer version still processing returns 409.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { IngestDocumentVersionRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // string | Document ID
    documentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // Blob
    file: BINARY_DATA_HERE,
    // string | Active version opened in the editor. Its citations are inherited. (optional)
    baseVersionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // IngestUntil (optional)
    ingestUntil: ...,
    // IngestionMode (optional)
    ingestionMode: ...,
    // ChunkType (optional)
    chunkType: ...,
    // ImageTaxonomy (optional)
    secondaryTaxonomy: ...,
    // number | DPI for PDF page screenshots (default 72, min 36, max 216). (optional)
    pageDpi: 56,
    // string | Workflow run context for assumed agent uploads. (optional)
    workflowRunId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Workflow definition context for assumed agent uploads. (optional)
    workflowDefinitionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies IngestDocumentVersionRequest;

  try {
    const data = await api.ingestDocumentVersion(body);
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
| **file** | `Blob` |  | [Defaults to `undefined`] |
| **baseVersionId** | `string` | Active version opened in the editor. Its citations are inherited. | [Optional] [Defaults to `undefined`] |
| **ingestUntil** | `IngestUntil` |  | [Optional] [Defaults to `undefined`] [Enum: NO_PIPELINE, XLSX_RECALC_ONLY, CHUNKS_READY, CHUNKS_ENRICHED, FULL_PIPELINE] |
| **ingestionMode** | `IngestionMode` |  | [Optional] [Defaults to `undefined`] [Enum: high_accuracy, standard, single_chunk, media] |
| **chunkType** | `ChunkType` |  | [Optional] [Defaults to `undefined`] [Enum: TEXT, EMAIL, TABLE, IMAGE, HTML, UNKNOWN] |
| **secondaryTaxonomy** | `ImageTaxonomy` |  | [Optional] [Defaults to `undefined`] [Enum: picture, slide, flowchart] |
| **pageDpi** | `number` | DPI for PDF page screenshots (default 72, min 36, max 216). | [Optional] [Defaults to `72`] |
| **workflowRunId** | `string` | Workflow run context for assumed agent uploads. | [Optional] [Defaults to `undefined`] |
| **workflowDefinitionId** | `string` | Workflow definition context for assumed agent uploads. | [Optional] [Defaults to `undefined`] |

### Return type

[**IngestDocumentResponse**](IngestDocumentResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Successful Response |  * Location - Poll this ingestion-status resource until the pipeline reaches a terminal state. Absent for a stored-only file, which starts no ingestion. <br>  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## ingestZip

> IngestZipResponse ingestZip(file, pathPartId, ingestUntil, ingestionMode, tagIds)

Ingest Zip Handler

Upload a ZIP archive; ingest each member asynchronously via a fan-out.  The whole archive nests under a single FOLDER named after the ZIP file (&#x60;&#x60;report.zip&#x60;&#x60; -&gt; &#x60;&#x60;report/&#x60;&#x60;), with the ZIP\&#39;s directory structure mirrored beneath it as FOLDER PathParts — all created synchronously. Returns 202 with the fan-out &#x60;&#x60;workflow_id&#x60;&#x60; (poll &#x60;&#x60;GET /v1/system-jobs/zip-ingestions/{workflow_id}&#x60;&#x60; for per-member outcomes). &#x60;&#x60;skipped&#x60;&#x60; carries OS artifacts (skipped) and the members rejected up front (nested archive, empty, over the size cap) as errors; with nothing left to ingest no workflow starts and &#x60;&#x60;workflow_id&#x60;&#x60; is null.  Whole-archive failures (not a ZIP, zip-bomb, &gt;500 files) return 400 before any DB writes; a re-upload whose ZIP-named folder already exists returns 409. Failures of accepted members (for example an unsupported file type) surface in the polled workflow results, not in this response. Each member reuses the single-file ingest path, so run-enrollment and completion events fire per member there. Into an approved folder, or below one, returns 409 &#x60;&#x60;sealed&#x60;&#x60; before any folder is created.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { IngestZipRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // Blob
    file: BINARY_DATA_HERE,
    // string | Parent path part ID (must be a FOLDER type)
    pathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // IngestUntil (optional)
    ingestUntil: ...,
    // IngestionMode (optional)
    ingestionMode: ...,
    // Array<string> | Tag IDs applied to every ingested member document. (optional)
    tagIds: ...,
  } satisfies IngestZipRequest;

  try {
    const data = await api.ingestZip(body);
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
| **file** | `Blob` |  | [Defaults to `undefined`] |
| **pathPartId** | `string` | Parent path part ID (must be a FOLDER type) | [Defaults to `undefined`] |
| **ingestUntil** | `IngestUntil` |  | [Optional] [Defaults to `undefined`] [Enum: NO_PIPELINE, XLSX_RECALC_ONLY, CHUNKS_READY, CHUNKS_ENRICHED, FULL_PIPELINE] |
| **ingestionMode** | `IngestionMode` |  | [Optional] [Defaults to `undefined`] [Enum: high_accuracy, standard, single_chunk, media] |
| **tagIds** | `Array<string>` | Tag IDs applied to every ingested member document. | [Optional] |

### Return type

[**IngestZipResponse**](IngestZipResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listCitingDocuments

> PaginatedResponseCitingDocumentResponse listCitingDocuments(documentId, limit, offset)

List Citing Documents Handler

List the documents whose citations name this one, newest citation first.  Answers \&quot;what was written from this document?\&quot;. Every version of a citing document counts; &#x60;&#x60;current_version_cites&#x60;&#x60; says whether its active version still does, since a re-upload outside the agent records no citations. Like search, it lists only documents in &#x60;&#x60;/shared&#x60;&#x60; and the caller\&#39;s own folder that they may read, for every role. Documents outside that, trashed documents, the document itself and documents inside a workflow run are left out of both &#x60;&#x60;items&#x60;&#x60; and &#x60;&#x60;total&#x60;&#x60;. Only agent-written documents record citations.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { ListCitingDocumentsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // string
    documentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
  } satisfies ListCitingDocumentsRequest;

  try {
    const data = await api.listCitingDocuments(body);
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
| **documentId** | `string` |  | [Defaults to `undefined`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |

### Return type

[**PaginatedResponseCitingDocumentResponse**](PaginatedResponseCitingDocumentResponse.md)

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


## listDocuments

> PaginatedResponseDocumentResponse listDocuments(parentPathPartId, sortOrder, ownerId, documentType, durationMinMs, durationMaxMs, withTags, limit, offset, createdAfter, createdBefore, updatedAfter, updatedBefore, sortDir)

List Documents Handler

List documents in a folder.  Returns only direct child documents (depth&#x3D;1) of the specified parent folder. If parent_path_part_id is not provided, lists top-level documents.  Owner, timestamp, type or duration filters restrict discovery to readable /shared and personal paths for every role. Unfiltered browsing retains ordinary read access.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { ListDocumentsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // string | Parent PathPart ID (defaults to root) (optional)
    parentPathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // PathOrder | Sort order for results (default: LOGICAL) (optional)
    sortOrder: ...,
    // string | Filter to documents owned by this user (optional)
    ownerId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // DocumentType | Filter to documents of this type (optional)
    documentType: ...,
    // number | Only media whose active version is at least this long (milliseconds). Non-media documents have no duration and are excluded. (optional)
    durationMinMs: 56,
    // number | Only media whose active version is at most this long. (optional)
    durationMaxMs: 56,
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
  } satisfies ListDocumentsRequest;

  try {
    const data = await api.listDocuments(body);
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
| **ownerId** | `string` | Filter to documents owned by this user | [Optional] [Defaults to `undefined`] |
| **documentType** | `DocumentType` | Filter to documents of this type | [Optional] [Defaults to `undefined`] [Enum: PDF, DOCX, PLAINTEXT, IMAGE, XLSX, CSV, PPTX, JSON, YAML, CODE, AUDIO, VIDEO, EMAIL, DASHBOARD, UNKNOWN] |
| **durationMinMs** | `number` | Only media whose active version is at least this long (milliseconds). Non-media documents have no duration and are excluded. | [Optional] [Defaults to `undefined`] |
| **durationMaxMs** | `number` | Only media whose active version is at most this long. | [Optional] [Defaults to `undefined`] |
| **withTags** | `boolean` | Include tags in the response (default: false) | [Optional] [Defaults to `false`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **createdAfter** | `Date` | Only items created at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **createdBefore** | `Date` | Only items created strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **updatedAfter** | `Date` | Only items updated at or after this timestamp (inclusive) | [Optional] [Defaults to `undefined`] |
| **updatedBefore** | `Date` | Only items updated strictly before this timestamp | [Optional] [Defaults to `undefined`] |
| **sortDir** | `SortDirection` | Sort direction (ASC or DESC); overrides the field\&#39;s natural default. Every sort field supports both directions. | [Optional] [Defaults to `undefined`] [Enum: ASC, DESC] |

### Return type

[**PaginatedResponseDocumentResponse**](PaginatedResponseDocumentResponse.md)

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


## listRecentDocuments

> Array&lt;RecentDocumentResponse&gt; listRecentDocuments(limit)

List Recent Documents Handler

Newest readable documents whose active version finished ingesting, with a section title.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { ListRecentDocumentsRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // number | 1 to 10 (optional)
    limit: 56,
  } satisfies ListRecentDocumentsRequest;

  try {
    const data = await api.listRecentDocuments(body);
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
| **limit** | `number` | 1 to 10 | [Optional] [Defaults to `3`] |

### Return type

[**Array&lt;RecentDocumentResponse&gt;**](RecentDocumentResponse.md)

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


## updateDocument

> DocumentResponse updateDocument(documentId, updateDocumentRequest)

Update Document Handler

Update a document (rename, move, change active version, Qdrant exclusion).  To rename: provide &#x60;name&#x60; field. To move: provide &#x60;parent_path_part_id&#x60; field. To change active version: provide &#x60;active_version_id&#x60; field. To toggle Qdrant exclusion: provide &#x60;exclude_from_qdrant&#x60; field. Any combination can be sent in a single request.  A move into an approved folder, or below one, returns 409 &#x60;&#x60;sealed&#x60;&#x60;; &#x60;&#x60;sealed_by&#x60;&#x60; names the approved folder.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { UpdateDocumentOperationRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // string
    documentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // UpdateDocumentRequest
    updateDocumentRequest: ...,
  } satisfies UpdateDocumentOperationRequest;

  try {
    const data = await api.updateDocument(body);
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
| **documentId** | `string` |  | [Defaults to `undefined`] |
| **updateDocumentRequest** | [UpdateDocumentRequest](UpdateDocumentRequest.md) |  | |

### Return type

[**DocumentResponse**](DocumentResponse.md)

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


## uploadDocumentPart

> UploadPartResponse uploadDocumentPart(partNumber, xUploadToken, body)

Upload Document Part Handler

Upload one part (raw octet-stream body) of a resumable upload.

### Example

```ts
import {
  Configuration,
  DocumentsApi,
} from '@knowledge-stack/ksapi';
import type { UploadDocumentPartRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DocumentsApi(config);

  const body = {
    // number
    partNumber: 56,
    // string
    xUploadToken: xUploadToken_example,
    // Blob
    body: BINARY_DATA_HERE,
  } satisfies UploadDocumentPartRequest;

  try {
    const data = await api.uploadDocumentPart(body);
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
| **partNumber** | `number` |  | [Defaults to `undefined`] |
| **xUploadToken** | `string` |  | [Defaults to `undefined`] |
| **body** | `Blob` |  | |

### Return type

[**UploadPartResponse**](UploadPartResponse.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/octet-stream`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

