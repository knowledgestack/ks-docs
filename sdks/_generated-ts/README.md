# @knowledge-stack/ksapi — Knowledge Stack TypeScript SDK

> **Focus on agents. We handle document intelligence.**
>
> TypeScript / JavaScript client for the Knowledge Stack API.

[![npm](https://img.shields.io/npm/v/@knowledge-stack/ksapi)](https://www.npmjs.com/package/@knowledge-stack/ksapi)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Discord](https://img.shields.io/badge/Discord-join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/McHmxUeS)

## Install

```bash
npm install @knowledge-stack/ksapi
# or
pnpm add @knowledge-stack/ksapi
# or
yarn add @knowledge-stack/ksapi
# or
bun add @knowledge-stack/ksapi
```

## Quickstart

```ts
import { Configuration, FoldersApi, DocumentsApi } from "@knowledge-stack/ksapi";

const config = new Configuration({
  basePath: process.env.KS_BASE_URL ?? "https://api.knowledgestack.ai",
  accessToken: process.env.KS_API_KEY, // sk-user-...
});

const folders = new FoldersApi(config);
const result = await folders.listFolderContents({ folderId: "..." });
console.log(result.data);
```

Runs in Node.js ≥ 18, Bun, Deno, Cloudflare Workers, and modern browsers.

## Related repos

- **[ks-cookbook](https://github.com/knowledgestack/ks-cookbook)** — 32 production-style agent demos.
- **[ks-mcp](https://github.com/knowledgestack/ks-mcp)** — MCP server for agent frameworks (recommended for most agent use cases).
- **[ks-sdk-python](https://github.com/knowledgestack/ks-sdk-python)** — Python counterpart of this SDK (`ksapi` on PyPI).
- **[ks-docs](https://github.com/knowledgestack/ks-docs)** — cross-SDK reference docs.

For **agent / RAG workflows**, prefer the MCP server (`ks-mcp`). Use this SDK when you need admin / write operations or are building infrastructure (ingestion pipelines, schedulers, tenant management).

## Generation

This package is **generated from the Knowledge Stack OpenAPI spec** by [OpenAPI Generator](https://openapi-generator.tech). API-shape issues belong upstream; client-side wrapper / packaging bugs belong here.

Below this line is auto-generated reference content.

---

# @knowledge-stack/ksapi@3.52.0

A TypeScript SDK client for the localhost API.

## Usage

First, install the SDK from npm.

```bash
npm install @knowledge-stack/ksapi --save
```

Next, try it out.


```ts
import {
  Configuration,
  AdminKbApi,
} from '@knowledge-stack/ksapi';
import type { GetAdminKbSummaryRequest } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AdminKbApi(config);

  try {
    const data = await api.getAdminKbSummary();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```


## Documentation

### API Endpoints

All URIs are relative to *http://localhost:8000*

| Class | Method | HTTP request | Description
| ----- | ------ | ------------ | -------------
*AdminKbApi* | [**getAdminKbSummary**](docs/AdminKbApi.md#getadminkbsummary) | **GET** /v1/admin/kb/summary | Get Admin Kb Summary Handler
*AdminKbApi* | [**getAdminKbTimeseries**](docs/AdminKbApi.md#getadminkbtimeseries) | **GET** /v1/admin/kb/timeseries | Get Admin Kb Timeseries Handler
*AdminWorkflowsApi* | [**getAdminWorkflowByHour**](docs/AdminWorkflowsApi.md#getadminworkflowbyhour) | **GET** /v1/admin/workflows/by-hour | Get Admin Workflow By Hour Handler
*AdminWorkflowsApi* | [**getAdminWorkflowLeaderboard**](docs/AdminWorkflowsApi.md#getadminworkflowleaderboard) | **GET** /v1/admin/workflows/leaderboard | Get Admin Workflow Leaderboard Handler
*AdminWorkflowsApi* | [**getAdminWorkflowOutputStats**](docs/AdminWorkflowsApi.md#getadminworkflowoutputstats) | **GET** /v1/admin/workflows/output-stats | Get Admin Workflow Output Stats Handler
*AdminWorkflowsApi* | [**getAdminWorkflowSummary**](docs/AdminWorkflowsApi.md#getadminworkflowsummary) | **GET** /v1/admin/workflows/summary | Get Admin Workflow Summary Handler
*AdminWorkflowsApi* | [**getAdminWorkflowTimeseries**](docs/AdminWorkflowsApi.md#getadminworkflowtimeseries) | **GET** /v1/admin/workflows/timeseries | Get Admin Workflow Timeseries Handler
*AgentApi* | [**agentAsk**](docs/AgentApi.md#agentask) | **POST** /v1/agent/ask | Agent Ask Handler
*AgentApi* | [**agentExtract**](docs/AgentApi.md#agentextract) | **POST** /v1/agent/extract | Agent Extract Handler
*ApiConnectionsApi* | [**acceptApiConnectionDisclaimer**](docs/ApiConnectionsApi.md#acceptapiconnectiondisclaimer) | **POST** /v1/api-connections/{connection_id}/disclaimer | Accept Api Connection Disclaimer Handler
*ApiConnectionsApi* | [**createApiConnection**](docs/ApiConnectionsApi.md#createapiconnectionoperation) | **POST** /v1/api-connections | Create Api Connection Handler
*ApiConnectionsApi* | [**deleteApiConnection**](docs/ApiConnectionsApi.md#deleteapiconnection) | **DELETE** /v1/api-connections/{connection_id} | Delete Api Connection Handler
*ApiConnectionsApi* | [**executeApiConnectionRequest**](docs/ApiConnectionsApi.md#executeapiconnectionrequest) | **POST** /v1/api-connections/{connection_id}/request | Execute Api Connection Request Handler
*ApiConnectionsApi* | [**getApiConnection**](docs/ApiConnectionsApi.md#getapiconnection) | **GET** /v1/api-connections/{connection_id} | Get Api Connection Handler
*ApiConnectionsApi* | [**updateApiConnection**](docs/ApiConnectionsApi.md#updateapiconnectionoperation) | **PATCH** /v1/api-connections/{connection_id} | Update Api Connection Handler
*ApiKeysApi* | [**createApiKey**](docs/ApiKeysApi.md#createapikeyoperation) | **POST** /v1/api-keys | Create Api Key Handler
*ApiKeysApi* | [**deleteApiKey**](docs/ApiKeysApi.md#deleteapikey) | **DELETE** /v1/api-keys/{api_key_id} | Delete Api Key Handler
*ApiKeysApi* | [**getApiKey**](docs/ApiKeysApi.md#getapikey) | **GET** /v1/api-keys/{api_key_id} | Get Api Key Handler
*ApiKeysApi* | [**listApiKeys**](docs/ApiKeysApi.md#listapikeys) | **GET** /v1/api-keys | List Api Keys Handler
*AuditEventsApi* | [**exportAuditEvents**](docs/AuditEventsApi.md#exportauditevents) | **GET** /v1/audit-events/export | Export Audit Events Handler
*AuditEventsApi* | [**listAuditEvents**](docs/AuditEventsApi.md#listauditevents) | **GET** /v1/audit-events | List Audit Events Handler
*AuthApi* | [**changePhoneNumber**](docs/AuthApi.md#changephonenumberoperation) | **PUT** /v1/auth/pw/me/phone_number | Change Phone Number Handler
*AuthApi* | [**createPasswordUser**](docs/AuthApi.md#createpassworduseroperation) | **POST** /v1/auth/pw/user | Create Password User Handler
*AuthApi* | [**createPhonePasswordUser**](docs/AuthApi.md#createphonepassworduseroperation) | **POST** /v1/auth/pw/phone_user | Create Phone Password User Handler
*AuthApi* | [**fanweiDirectorySync**](docs/AuthApi.md#fanweidirectorysync) | **POST** /v1/auth/sso/{tenant_id}/directory_sync | Directory Sync Handler
*AuthApi* | [**fanweiDirectorySync_0**](docs/AuthApi.md#fanweidirectorysync_0) | **POST** /v1/auth/sso/{tenant_id}/directory_sync | Directory Sync Handler
*AuthApi* | [**initiateSso**](docs/AuthApi.md#initiatesso) | **POST** /v1/auth/sso/initiate | Initiate Sso Handler
*AuthApi* | [**oauth2Callback**](docs/AuthApi.md#oauth2callback) | **GET** /v1/auth/sso/oauth2/callback | Oauth2 Callback Handler
*AuthApi* | [**pwEmailVerification**](docs/AuthApi.md#pwemailverification) | **POST** /v1/auth/pw/email_verification | Pw Email Verification Handler
*AuthApi* | [**pwPhoneVerification**](docs/AuthApi.md#pwphoneverification) | **POST** /v1/auth/pw/phone_verification | Pw Phone Verification Handler
*AuthApi* | [**pwSignin**](docs/AuthApi.md#pwsignin) | **POST** /v1/auth/pw/signin | Signin Handler
*AuthApi* | [**refreshUat**](docs/AuthApi.md#refreshuat) | **POST** /v1/auth/uat | Refresh Uat Handler
*AuthApi* | [**requestPhoneChange**](docs/AuthApi.md#requestphonechangeoperation) | **POST** /v1/auth/pw/me/phone_number/verify | Request Phone Change Handler
*AuthApi* | [**resetPassword**](docs/AuthApi.md#resetpassword) | **POST** /v1/auth/pw/reset | Reset Password Handler
*AuthApi* | [**resetPasswordWithToken**](docs/AuthApi.md#resetpasswordwithtoken) | **POST** /v1/auth/pw/reset_with_token | Reset Password With Token Handler
*AuthApi* | [**sendPwResetEmail**](docs/AuthApi.md#sendpwresetemail) | **POST** /v1/auth/pw/send_reset_email | Send Pw Reset Email Handler
*AuthApi* | [**signout**](docs/AuthApi.md#signout) | **POST** /v1/auth/signout | Signout Handler
*AuthApi* | [**ssoSignin**](docs/AuthApi.md#ssosignin) | **GET** /v1/auth/sso/{tenant_id}/signin | Sso Login Handler
*AuthApi* | [**validatePwResetCode**](docs/AuthApi.md#validatepwresetcode) | **POST** /v1/auth/pw/validate_reset_code | Validate Reset Code Handler
*BillingApi* | [**createBillingPortal**](docs/BillingApi.md#createbillingportal) | **POST** /v1/tenants/{tenant_id}/billing/portal | Create Billing Portal Handler
*BillingApi* | [**createPlanChange**](docs/BillingApi.md#createplanchange) | **POST** /v1/tenants/{tenant_id}/billing/plan-change | Create Plan Change Handler
*BillingApi* | [**createPlanCheckout**](docs/BillingApi.md#createplancheckout) | **POST** /v1/tenants/{tenant_id}/billing/checkout | Create Plan Checkout Handler
*BillingApi* | [**createTopupCheckout**](docs/BillingApi.md#createtopupcheckout) | **POST** /v1/tenants/{tenant_id}/billing/topups | Create Topup Checkout Handler
*BillingApi* | [**listPlans**](docs/BillingApi.md#listplans) | **GET** /v1/plans | List Plans Handler
*BulkDeleteApi* | [**bulkDelete**](docs/BulkDeleteApi.md#bulkdeleteoperation) | **POST** /v1/bulk-delete | Bulk Delete Handler
*BulkDownloadApi* | [**startBulkDownload**](docs/BulkDownloadApi.md#startbulkdownload) | **POST** /v1/bulk-download | Start Bulk Download Handler
*BulkMoveApi* | [**bulkMove**](docs/BulkMoveApi.md#bulkmoveoperation) | **POST** /v1/bulk-move | Bulk Move Handler
*ChunkLineagesApi* | [**createChunkLineage**](docs/ChunkLineagesApi.md#createchunklineageoperation) | **POST** /v1/chunk-lineages | Create Chunk Lineage Handler
*ChunkLineagesApi* | [**deleteChunkLineage**](docs/ChunkLineagesApi.md#deletechunklineage) | **DELETE** /v1/chunk-lineages | Delete Chunk Lineage Handler
*ChunkLineagesApi* | [**getChunkLineage**](docs/ChunkLineagesApi.md#getchunklineage) | **GET** /v1/chunk-lineages/{chunk_id} | Get Chunk Lineage Handler
*ChunksApi* | [**createChunk**](docs/ChunksApi.md#createchunkoperation) | **POST** /v1/chunks | Create Chunk Handler
*ChunksApi* | [**deleteChunk**](docs/ChunksApi.md#deletechunk) | **DELETE** /v1/chunks/{chunk_id} | Delete Chunk Handler
*ChunksApi* | [**getChunk**](docs/ChunksApi.md#getchunk) | **GET** /v1/chunks/{chunk_id} | Get Chunk Handler
*ChunksApi* | [**getChunkNeighbors**](docs/ChunksApi.md#getchunkneighbors) | **GET** /v1/chunks/{chunk_id}/neighbors | Get Chunk Neighbors Handler
*ChunksApi* | [**getChunksBulk**](docs/ChunksApi.md#getchunksbulk) | **GET** /v1/chunks/bulk | Get Chunks Bulk Handler
*ChunksApi* | [**getVersionChunkIds**](docs/ChunksApi.md#getversionchunkids) | **GET** /v1/chunks/version-chunk-ids | Get Version Chunk Ids Handler
*ChunksApi* | [**searchChunks**](docs/ChunksApi.md#searchchunks) | **POST** /v1/chunks/search | Search Chunks Handler
*ChunksApi* | [**updateChunkContent**](docs/ChunksApi.md#updatechunkcontentoperation) | **PATCH** /v1/chunks/{chunk_id}/content | Update Chunk Content Handler
*ChunksApi* | [**updateChunkMetadata**](docs/ChunksApi.md#updatechunkmetadataoperation) | **PATCH** /v1/chunks/{chunk_id} | Update Chunk Metadata Handler
*DashboardsApi* | [**checkDashboardSharing**](docs/DashboardsApi.md#checkdashboardsharing) | **POST** /v1/dashboards/{dashboard_id}/share-check | Check Dashboard Sharing Handler
*DashboardsApi* | [**createDashboard**](docs/DashboardsApi.md#createdashboardoperation) | **POST** /v1/dashboards | Create Dashboard Handler
*DashboardsApi* | [**discardDashboardDraft**](docs/DashboardsApi.md#discarddashboarddraft) | **DELETE** /v1/dashboards/{dashboard_id}/draft | Discard Dashboard Draft Handler
*DashboardsApi* | [**editDashboardDraft**](docs/DashboardsApi.md#editdashboarddraftoperation) | **POST** /v1/dashboards/{dashboard_id}/draft/edits | Edit Dashboard Draft Handler
*DashboardsApi* | [**getDashboard**](docs/DashboardsApi.md#getdashboard) | **GET** /v1/dashboards/{dashboard_id} | Get Dashboard Handler
*DashboardsApi* | [**getDashboardDraft**](docs/DashboardsApi.md#getdashboarddraft) | **GET** /v1/dashboards/{dashboard_id}/draft | Get Dashboard Draft Handler
*DashboardsApi* | [**publishDashboardDraft**](docs/DashboardsApi.md#publishdashboarddraft) | **POST** /v1/dashboards/{dashboard_id}/draft/publish | Publish Dashboard Draft Handler
*DashboardsApi* | [**queryDashboardData**](docs/DashboardsApi.md#querydashboarddataoperation) | **POST** /v1/dashboards/{dashboard_id}/data | Query Dashboard Data Handler
*DashboardsApi* | [**searchDashboards**](docs/DashboardsApi.md#searchdashboardsoperation) | **POST** /v1/dashboards/search | Search Dashboards Handler
*DataSourcesApi* | [**createDataSource**](docs/DataSourcesApi.md#createdatasourceoperation) | **POST** /v1/data-sources | Create Data Source Handler
*DataSourcesApi* | [**deleteDataSource**](docs/DataSourcesApi.md#deletedatasource) | **DELETE** /v1/data-sources/{data_source_id} | Delete Data Source Handler
*DataSourcesApi* | [**deleteDataSourceSchema**](docs/DataSourcesApi.md#deletedatasourceschema) | **DELETE** /v1/data-sources/{data_source_id}/schemas/{schema_id} | Delete Data Source Schema Handler
*DataSourcesApi* | [**deleteDataSourceTable**](docs/DataSourcesApi.md#deletedatasourcetable) | **DELETE** /v1/data-sources/{data_source_id}/tables/{table_id} | Delete Data Source Table Handler
*DataSourcesApi* | [**describeDataSourceTables**](docs/DataSourcesApi.md#describedatasourcetables) | **POST** /v1/data-sources/{data_source_id}/describe | Describe Data Source Tables Handler
*DataSourcesApi* | [**getDataSource**](docs/DataSourcesApi.md#getdatasource) | **GET** /v1/data-sources/{data_source_id} | Get Data Source Handler
*DataSourcesApi* | [**getDataSourceCatalog**](docs/DataSourcesApi.md#getdatasourcecatalog) | **GET** /v1/data-sources/{data_source_id}/catalog | Get Data Source Catalog Handler
*DataSourcesApi* | [**getSpreadsheetTable**](docs/DataSourcesApi.md#getspreadsheettable) | **GET** /v1/data-sources/spreadsheet-tables/{table_id} | Get Spreadsheet Table Handler
*DataSourcesApi* | [**landSpreadsheetTable**](docs/DataSourcesApi.md#landspreadsheettableoperation) | **POST** /v1/data-sources/spreadsheet-tables | Land Spreadsheet Table Handler
*DataSourcesApi* | [**listDataSourceSchemas**](docs/DataSourcesApi.md#listdatasourceschemas) | **GET** /v1/data-sources/{data_source_id}/schemas | List Data Source Schemas Handler
*DataSourcesApi* | [**modelDataSourceTable**](docs/DataSourcesApi.md#modeldatasourcetable) | **POST** /v1/data-sources/{data_source_id}/tables | Model Data Source Table Handler
*DataSourcesApi* | [**modelDataSourceTables**](docs/DataSourcesApi.md#modeldatasourcetables) | **POST** /v1/data-sources/{data_source_id}/tables/batch | Model Data Source Tables Handler
*DataSourcesApi* | [**queryDataSource**](docs/DataSourcesApi.md#querydatasource) | **POST** /v1/data-sources/{data_source_id}/query | Query Data Source Handler
*DataSourcesApi* | [**refreshSpreadsheetTable**](docs/DataSourcesApi.md#refreshspreadsheettable) | **POST** /v1/data-sources/spreadsheet-tables/{table_id}/refresh | Refresh Spreadsheet Table Handler
*DataSourcesApi* | [**searchDataSourceTables**](docs/DataSourcesApi.md#searchdatasourcetables) | **POST** /v1/data-sources/tables/search | Search Data Source Tables Handler
*DataSourcesApi* | [**syncDataSource**](docs/DataSourcesApi.md#syncdatasource) | **POST** /v1/data-sources/{data_source_id}/sync | Sync Data Source Handler
*DataSourcesApi* | [**testDataSourceConnection**](docs/DataSourcesApi.md#testdatasourceconnection) | **POST** /v1/data-sources/{data_source_id}/test | Test Data Source Connection Handler
*DataSourcesApi* | [**testDataSourceConnectionFresh**](docs/DataSourcesApi.md#testdatasourceconnectionfresh) | **POST** /v1/data-sources/test-connection | Test Data Source Connection Fresh Handler
*DataSourcesApi* | [**updateDataSource**](docs/DataSourcesApi.md#updatedatasourceoperation) | **PATCH** /v1/data-sources/{data_source_id} | Update Data Source Handler
*DataSourcesApi* | [**updateDataSourceTable**](docs/DataSourcesApi.md#updatedatasourcetable) | **PATCH** /v1/data-sources/{data_source_id}/tables/{table_id} | Update Data Source Table Handler
*DefaultApi* | [**healthCheck**](docs/DefaultApi.md#healthcheck) | **GET** /healthz | Health Check Handler
*DefaultApi* | [**hello**](docs/DefaultApi.md#hello) | **GET** / | Root Handler
*DiagnosticsApi* | [**computeThreadDiagnostics**](docs/DiagnosticsApi.md#computethreaddiagnostics) | **POST** /v1/diagnostics/threads/{thread_id} | Compute Thread Diagnostics Handler
*DiagnosticsApi* | [**computeWorkflowRunDiagnostics**](docs/DiagnosticsApi.md#computeworkflowrundiagnostics) | **POST** /v1/diagnostics/workflow-runs/{run_id} | Compute Workflow Run Diagnostics Handler
*DocumentCheckoutApi* | [**acquireDocumentCheckout**](docs/DocumentCheckoutApi.md#acquiredocumentcheckout) | **POST** /v1/documents/{document_id}/checkout | Acquire Document Checkout Handler
*DocumentCheckoutApi* | [**getDocumentCheckout**](docs/DocumentCheckoutApi.md#getdocumentcheckout) | **GET** /v1/documents/{document_id}/checkout | Get Document Checkout Handler
*DocumentCheckoutApi* | [**releaseDocumentCheckout**](docs/DocumentCheckoutApi.md#releasedocumentcheckout) | **DELETE** /v1/documents/{document_id}/checkout | Release Document Checkout Handler
*DocumentVersionsApi* | [**attachCitedAsset**](docs/DocumentVersionsApi.md#attachcitedasset) | **POST** /v1/document_versions/{version_id}/cited-asset | Attach Cited Asset Handler
*DocumentVersionsApi* | [**clearDocumentVersionContents**](docs/DocumentVersionsApi.md#cleardocumentversioncontents) | **DELETE** /v1/document_versions/{version_id}/contents | Clear Document Version Contents Handler
*DocumentVersionsApi* | [**createDocumentVersion**](docs/DocumentVersionsApi.md#createdocumentversion) | **POST** /v1/documents/{document_id}/versions | Create Document Version Handler
*DocumentVersionsApi* | [**deleteDocumentVersion**](docs/DocumentVersionsApi.md#deletedocumentversion) | **DELETE** /v1/document_versions/{version_id} | Delete Document Version Handler
*DocumentVersionsApi* | [**documentVersionAction**](docs/DocumentVersionsApi.md#documentversionaction) | **POST** /v1/document_versions/{version_id} | Document Version Action Handler
*DocumentVersionsApi* | [**downloadDocumentVersion**](docs/DocumentVersionsApi.md#downloaddocumentversion) | **POST** /v1/document_versions/{version_id}/download | Download Document Version Handler
*DocumentVersionsApi* | [**getDocumentVersion**](docs/DocumentVersionsApi.md#getdocumentversion) | **GET** /v1/document_versions/{version_id} | Get Document Version Handler
*DocumentVersionsApi* | [**getDocumentVersionContents**](docs/DocumentVersionsApi.md#getdocumentversioncontents) | **GET** /v1/document_versions/{version_id}/contents | Get Document Version Contents Handler
*DocumentVersionsApi* | [**getDocumentVersionDiff**](docs/DocumentVersionsApi.md#getdocumentversiondiff) | **GET** /v1/document_versions/{version_id}/diff | Get Document Version Diff Handler
*DocumentVersionsApi* | [**listCitedDocuments**](docs/DocumentVersionsApi.md#listciteddocuments) | **GET** /v1/document_versions/{version_id}/cited_documents | List Cited Documents Handler
*DocumentVersionsApi* | [**listDocumentVersions**](docs/DocumentVersionsApi.md#listdocumentversions) | **GET** /v1/document_versions | List Document Versions Handler
*DocumentVersionsApi* | [**updateDocumentVersionMetadata**](docs/DocumentVersionsApi.md#updatedocumentversionmetadata) | **PATCH** /v1/document_versions/{version_id}/metadata | Update Document Version Metadata Handler
*DocumentsApi* | [**abortDocumentUpload**](docs/DocumentsApi.md#abortdocumentupload) | **DELETE** /v1/documents/uploads | Abort Document Upload Handler
*DocumentsApi* | [**completeDocumentUpload**](docs/DocumentsApi.md#completedocumentupload) | **POST** /v1/documents/uploads/complete | Complete Document Upload Handler
*DocumentsApi* | [**createDocument**](docs/DocumentsApi.md#createdocumentoperation) | **POST** /v1/documents | Create Document Handler
*DocumentsApi* | [**createDocumentUpload**](docs/DocumentsApi.md#createdocumentupload) | **POST** /v1/documents/uploads | Create Document Upload Handler
*DocumentsApi* | [**deleteDocument**](docs/DocumentsApi.md#deletedocument) | **DELETE** /v1/documents/{document_id} | Delete Document Handler
*DocumentsApi* | [**downloadDocument**](docs/DocumentsApi.md#downloaddocument) | **POST** /v1/documents/{document_id}/download | Download Document Handler
*DocumentsApi* | [**getDocument**](docs/DocumentsApi.md#getdocument) | **GET** /v1/documents/{document_id} | Get Document Handler
*DocumentsApi* | [**getDocumentUploadStatus**](docs/DocumentsApi.md#getdocumentuploadstatus) | **GET** /v1/documents/uploads/parts | Get Document Upload Status Handler
*DocumentsApi* | [**ingestDocument**](docs/DocumentsApi.md#ingestdocument) | **POST** /v1/documents/ingest | Ingest Document Handler
*DocumentsApi* | [**ingestDocumentVersion**](docs/DocumentsApi.md#ingestdocumentversion) | **POST** /v1/documents/{document_id}/ingest | Ingest Document Version Handler
*DocumentsApi* | [**ingestZip**](docs/DocumentsApi.md#ingestzip) | **POST** /v1/documents/ingest-zip | Ingest Zip Handler
*DocumentsApi* | [**listCitingDocuments**](docs/DocumentsApi.md#listcitingdocuments) | **GET** /v1/documents/{document_id}/citing_documents | List Citing Documents Handler
*DocumentsApi* | [**listDocuments**](docs/DocumentsApi.md#listdocuments) | **GET** /v1/documents | List Documents Handler
*DocumentsApi* | [**listRecentDocuments**](docs/DocumentsApi.md#listrecentdocuments) | **GET** /v1/documents/recent | List Recent Documents Handler
*DocumentsApi* | [**updateDocument**](docs/DocumentsApi.md#updatedocumentoperation) | **PATCH** /v1/documents/{document_id} | Update Document Handler
*DocumentsApi* | [**uploadDocumentPart**](docs/DocumentsApi.md#uploaddocumentpart) | **PUT** /v1/documents/uploads/parts/{part_number} | Upload Document Part Handler
*EmailConnectorsApi* | [**completeEmailConnectorAuthorization**](docs/EmailConnectorsApi.md#completeemailconnectorauthorization) | **POST** /v1/email-connectors/callback | Complete Email Connector Authorization Handler
*EmailConnectorsApi* | [**emailRemoved**](docs/EmailConnectorsApi.md#emailremovedoperation) | **POST** /v1/email-connectors/{data_source_id}/removed | Email Removed Handler
*EmailConnectorsApi* | [**emailStoredIds**](docs/EmailConnectorsApi.md#emailstoredidsoperation) | **POST** /v1/email-connectors/{data_source_id}/stored-ids | Email Stored Ids Handler
*EmailConnectorsApi* | [**mintEmailAccessToken**](docs/EmailConnectorsApi.md#mintemailaccesstoken) | **POST** /v1/email-connectors/{data_source_id}/access-token | Mint Email Access Token Handler
*EmailConnectorsApi* | [**recordEmailDeltaLink**](docs/EmailConnectorsApi.md#recordemaildeltalink) | **POST** /v1/email-connectors/{data_source_id}/delta-link | Record Email Delta Link Handler
*EmailConnectorsApi* | [**recordEmailUnfinished**](docs/EmailConnectorsApi.md#recordemailunfinished) | **POST** /v1/email-connectors/{data_source_id}/unfinished | Record Email Unfinished Handler
*EmailConnectorsApi* | [**startEmailConnectorAuthorization**](docs/EmailConnectorsApi.md#startemailconnectorauthorization) | **POST** /v1/email-connectors/{data_source_id}/authorize | Start Email Connector Authorization Handler
*EmailConnectorsApi* | [**syncEmailConnector**](docs/EmailConnectorsApi.md#syncemailconnector) | **POST** /v1/email-connectors/{data_source_id}/sync | Sync Email Connector Handler
*EmailConnectorsApi* | [**testEmailConnector**](docs/EmailConnectorsApi.md#testemailconnector) | **POST** /v1/email-connectors/{data_source_id}/test | Test Email Connector Handler
*EmailMessagesApi* | [**createEmailMessage**](docs/EmailMessagesApi.md#createemailmessage) | **POST** /v1/email-messages | Create Email Message Handler
*EmailMessagesApi* | [**deleteEmailMessage**](docs/EmailMessagesApi.md#deleteemailmessage) | **DELETE** /v1/email-messages/{message_id} | Delete Email Message Handler
*EmailMessagesApi* | [**getEmailMessage**](docs/EmailMessagesApi.md#getemailmessage) | **GET** /v1/email-messages/{message_id} | Get Email Message Handler
*EmailMessagesApi* | [**listEmailMessages**](docs/EmailMessagesApi.md#listemailmessages) | **GET** /v1/email-messages | List Email Messages Handler
*EmailMessagesApi* | [**updateEmailMessage**](docs/EmailMessagesApi.md#updateemailmessageoperation) | **PATCH** /v1/email-messages/{message_id} | Update Email Message Handler
*EmailMessagesV2Api* | [**createEmailMessageV2**](docs/EmailMessagesV2Api.md#createemailmessagev2) | **POST** /v1/email-messages-v2 | Create Email Message V2 Handler
*EmailMessagesV2Api* | [**deleteEmailMessageV2**](docs/EmailMessagesV2Api.md#deleteemailmessagev2) | **DELETE** /v1/email-messages-v2/{message_id} | Delete Email Message V2 Handler
*EmailMessagesV2Api* | [**getEmailMessageV2**](docs/EmailMessagesV2Api.md#getemailmessagev2) | **GET** /v1/email-messages-v2/{message_id} | Get Email Message V2 Handler
*EmailMessagesV2Api* | [**ingestEmailMessageV2**](docs/EmailMessagesV2Api.md#ingestemailmessagev2) | **POST** /v1/email-messages-v2/ingest | Store one uploaded .msg/.eml as a mail
*EmailMessagesV2Api* | [**listEmailMessagesV2**](docs/EmailMessagesV2Api.md#listemailmessagesv2) | **GET** /v1/email-messages-v2 | List Email Messages V2 Handler
*EmailThreadsApi* | [**createEmailThread**](docs/EmailThreadsApi.md#createemailthreadoperation) | **POST** /v1/email-threads | Create Email Thread Handler
*EmailThreadsApi* | [**deleteEmailThread**](docs/EmailThreadsApi.md#deleteemailthread) | **DELETE** /v1/email-threads/{thread_id} | Delete Email Thread Handler
*EmailThreadsApi* | [**getEmailThread**](docs/EmailThreadsApi.md#getemailthread) | **GET** /v1/email-threads/{thread_id} | Get Email Thread Handler
*EmailThreadsApi* | [**listEmailThreads**](docs/EmailThreadsApi.md#listemailthreads) | **GET** /v1/email-threads | List Email Threads Handler
*EmailThreadsApi* | [**updateEmailThread**](docs/EmailThreadsApi.md#updateemailthreadoperation) | **PATCH** /v1/email-threads/{thread_id} | Update Email Thread Handler
*FeaturesApi* | [**getFeatures**](docs/FeaturesApi.md#getfeatures) | **GET** /v1/features | Get Features Handler
*FeedbackApi* | [**deleteFeedback**](docs/FeedbackApi.md#deletefeedback) | **DELETE** /v1/feedback/{feedback_id} | Delete Feedback Handler
*FeedbackApi* | [**listFeedback**](docs/FeedbackApi.md#listfeedback) | **GET** /v1/feedback | List Feedback Handler
*FeedbackApi* | [**submitFeedback**](docs/FeedbackApi.md#submitfeedbackoperation) | **POST** /v1/feedback | Submit Feedback Handler
*FoldersApi* | [**createFolder**](docs/FoldersApi.md#createfolderoperation) | **POST** /v1/folders | Create Folder Handler
*FoldersApi* | [**deleteFolder**](docs/FoldersApi.md#deletefolder) | **DELETE** /v1/folders/{folder_id} | Delete Folder Handler
*FoldersApi* | [**folderAction**](docs/FoldersApi.md#folderaction) | **POST** /v1/folders/{folder_id} | Folder Action Handler
*FoldersApi* | [**getFolder**](docs/FoldersApi.md#getfolder) | **GET** /v1/folders/{folder_id} | Get Folder Handler
*FoldersApi* | [**listFolderContents**](docs/FoldersApi.md#listfoldercontents) | **GET** /v1/folders/{folder_id}/contents | List Folder Contents Handler
*FoldersApi* | [**listFolders**](docs/FoldersApi.md#listfolders) | **GET** /v1/folders | List Folders Handler
*FoldersApi* | [**searchItems**](docs/FoldersApi.md#searchitems) | **GET** /v1/folders/search | Search Items Handler
*FoldersApi* | [**updateFolder**](docs/FoldersApi.md#updatefolderoperation) | **PATCH** /v1/folders/{folder_id} | Update Folder Handler
*InvitesApi* | [**acceptInvite**](docs/InvitesApi.md#acceptinvite) | **POST** /v1/invites/{invite_id}/accept | Accept Invite
*InvitesApi* | [**createInvite**](docs/InvitesApi.md#createinvite) | **POST** /v1/invites | Create Invite
*InvitesApi* | [**deleteInvite**](docs/InvitesApi.md#deleteinvite) | **DELETE** /v1/invites/{invite_id} | Delete Invite
*InvitesApi* | [**listInvites**](docs/InvitesApi.md#listinvites) | **GET** /v1/invites | List Invites Handler
*InvitesApi* | [**previewInvite**](docs/InvitesApi.md#previewinvite) | **GET** /v1/invites/{invite_id}/preview | Preview Invite Handler
*InvitesApi* | [**updateInvite**](docs/InvitesApi.md#updateinviteoperation) | **PATCH** /v1/invites/{invite_id} | Update Invite Handler
*MailCredentialsApi* | [**createMailCredential**](docs/MailCredentialsApi.md#createmailcredentialoperation) | **POST** /v1/mail-credentials | Create Mail Credential Handler
*MailCredentialsApi* | [**getMailCredential**](docs/MailCredentialsApi.md#getmailcredential) | **GET** /v1/mail-credentials/{credential_id} | Get Mail Credential Handler
*MailCredentialsApi* | [**listMailCredentialOptions**](docs/MailCredentialsApi.md#listmailcredentialoptions) | **GET** /v1/mail-credentials/options | List Mail Credential Options Handler
*MailCredentialsApi* | [**listMailCredentials**](docs/MailCredentialsApi.md#listmailcredentials) | **GET** /v1/mail-credentials | List Mail Credentials Handler
*MailCredentialsApi* | [**retireMailCredential**](docs/MailCredentialsApi.md#retiremailcredential) | **DELETE** /v1/mail-credentials/{credential_id} | Retire Mail Credential Handler
*MailCredentialsApi* | [**rotateMailCredential**](docs/MailCredentialsApi.md#rotatemailcredentialoperation) | **POST** /v1/mail-credentials/{credential_id}/rotate | Rotate Mail Credential Handler
*MailCredentialsApi* | [**updateMailCredential**](docs/MailCredentialsApi.md#updatemailcredentialoperation) | **PATCH** /v1/mail-credentials/{credential_id} | Update Mail Credential Handler
*MemoryApi* | [**approveMemoryProposal**](docs/MemoryApi.md#approvememoryproposal) | **POST** /v1/memory/proposals/{chunk_id}/approve | Approve Memory Proposal Handler
*MemoryApi* | [**getMemoryBody**](docs/MemoryApi.md#getmemorybody) | **GET** /v1/memory/body | Get Memory Body Handler
*MemoryApi* | [**listMemoryProposals**](docs/MemoryApi.md#listmemoryproposals) | **GET** /v1/memory/proposals | List Memory Proposals Handler
*MemoryApi* | [**proposeMemoryChunk**](docs/MemoryApi.md#proposememorychunkoperation) | **POST** /v1/memory/proposals | Propose Memory Chunk Handler
*MemoryApi* | [**rejectMemoryProposal**](docs/MemoryApi.md#rejectmemoryproposal) | **POST** /v1/memory/proposals/{chunk_id}/reject | Reject Memory Proposal Handler
*NotificationsApi* | [**getNotificationPreferences**](docs/NotificationsApi.md#getnotificationpreferences) | **GET** /v1/notifications/preferences | Get Notification Preferences Handler
*NotificationsApi* | [**getUnreadNotificationCount**](docs/NotificationsApi.md#getunreadnotificationcount) | **GET** /v1/notifications/unread-count | Get Unread Notification Count Handler
*NotificationsApi* | [**listNotifications**](docs/NotificationsApi.md#listnotifications) | **GET** /v1/notifications | List Notifications Handler
*NotificationsApi* | [**markAllNotificationsRead**](docs/NotificationsApi.md#markallnotificationsread) | **POST** /v1/notifications/read-all | Mark All Notifications Read Handler
*NotificationsApi* | [**markNotificationRead**](docs/NotificationsApi.md#marknotificationread) | **POST** /v1/notifications/{notification_id}/read | Mark Notification Read Handler
*NotificationsApi* | [**updateNotificationPreferences**](docs/NotificationsApi.md#updatenotificationpreferencesoperation) | **PUT** /v1/notifications/preferences | Update Notification Preferences Handler
*PathPartApprovalsApi* | [**getPathPartApproval**](docs/PathPartApprovalsApi.md#getpathpartapproval) | **GET** /v1/path-parts/{path_part_id}/approval | Get Path Part Approval Handler
*PathPartApprovalsApi* | [**setPathPartApproval**](docs/PathPartApprovalsApi.md#setpathpartapproval) | **POST** /v1/path-parts/{path_part_id}/approval | Set Path Part Approval Handler
*PathPartsApi* | [**appendPathPartEvent**](docs/PathPartsApi.md#appendpathpartevent) | **POST** /v1/path-parts/{path_part_id}/events | Append Path Part Event Handler
*PathPartsApi* | [**bulkRemovePathPartTags**](docs/PathPartsApi.md#bulkremovepathparttags) | **DELETE** /v1/path-parts/{path_part_id}/tags | Bulk Remove Path Part Tags Handler
*PathPartsApi* | [**checkPathPartAccess**](docs/PathPartsApi.md#checkpathpartaccess) | **GET** /v1/path-parts/{path_part_id}/access-check | Check Path Part Access Handler
*PathPartsApi* | [**getPathPart**](docs/PathPartsApi.md#getpathpart) | **GET** /v1/path-parts/{path_part_id} | Get Path Part Handler
*PathPartsApi* | [**getPathPartAncestry**](docs/PathPartsApi.md#getpathpartancestry) | **GET** /v1/path-parts/{path_part_id}/ancestry | Get Path Part Ancestry Handler
*PathPartsApi* | [**getPathPartSubtreeChunks**](docs/PathPartsApi.md#getpathpartsubtreechunks) | **GET** /v1/path-parts/{path_part_id}/subtree_chunks | Get Path Part Subtree Chunks Handler
*PathPartsApi* | [**getPathPartTags**](docs/PathPartsApi.md#getpathparttags) | **GET** /v1/path-parts/{path_part_id}/tags | Get Path Part Tags Handler
*PathPartsApi* | [**listPathPartEvents**](docs/PathPartsApi.md#listpathpartevents) | **GET** /v1/path-parts/{path_part_id}/events | List Path Part Events Handler
*PathPartsApi* | [**listPathParts**](docs/PathPartsApi.md#listpathparts) | **GET** /v1/path-parts | List Path Parts Handler
*PathPartsApi* | [**reorderPathPart**](docs/PathPartsApi.md#reorderpathpartoperation) | **POST** /v1/path-parts/{path_part_id}/reorder | Reorder Path Part Handler
*PathPartsApi* | [**setPathPartTags**](docs/PathPartsApi.md#setpathparttags) | **POST** /v1/path-parts/{path_part_id}/tags | Set Path Part Tags Handler
*PathPartsApi* | [**transferPathPartOwner**](docs/PathPartsApi.md#transferpathpartowner) | **PUT** /v1/path-parts/{path_part_id}/owner | Transfer Path Part Owner Handler
*PinsApi* | [**listPins**](docs/PinsApi.md#listpins) | **GET** /v1/pins | List Pins Handler
*PinsApi* | [**pinPathPart**](docs/PinsApi.md#pinpathpart) | **PUT** /v1/pins/{path_part_id} | Pin Path Part Handler
*PinsApi* | [**unpinPathPart**](docs/PinsApi.md#unpinpathpart) | **DELETE** /v1/pins/{path_part_id} | Unpin Path Part Handler
*SectionsApi* | [**createSection**](docs/SectionsApi.md#createsectionoperation) | **POST** /v1/sections | Create Section Handler
*SectionsApi* | [**deleteSection**](docs/SectionsApi.md#deletesection) | **DELETE** /v1/sections/{section_id} | Delete Section Handler
*SectionsApi* | [**dissolveSection**](docs/SectionsApi.md#dissolvesection) | **POST** /v1/sections/{section_id}/dissolve | Dissolve Section Handler
*SectionsApi* | [**getSection**](docs/SectionsApi.md#getsection) | **GET** /v1/sections/{section_id} | Get Section Handler
*SectionsApi* | [**getSectionsBulk**](docs/SectionsApi.md#getsectionsbulk) | **GET** /v1/sections/bulk | Get Sections Bulk Handler
*SectionsApi* | [**updateSection**](docs/SectionsApi.md#updatesectionoperation) | **PATCH** /v1/sections/{section_id} | Update Section Handler
*SkillsApi* | [**activateSkillVersion**](docs/SkillsApi.md#activateskillversionoperation) | **POST** /v1/skills/{skill_id}/versions/{version_id}/activate | Activate Skill Version Handler
*SkillsApi* | [**checkinSkill**](docs/SkillsApi.md#checkinskill) | **POST** /v1/skills/{skill_id}/checkin | Checkin Skill Handler
*SkillsApi* | [**checkoutSkill**](docs/SkillsApi.md#checkoutskill) | **POST** /v1/skills/{skill_id}/checkout | Checkout Skill Handler
*SkillsApi* | [**createSkill**](docs/SkillsApi.md#createskilloperation) | **POST** /v1/skills | Create Skill Handler
*SkillsApi* | [**deleteSkill**](docs/SkillsApi.md#deleteskill) | **DELETE** /v1/skills/{skill_id} | Delete Skill Handler
*SkillsApi* | [**discardSkillDraft**](docs/SkillsApi.md#discardskilldraft) | **POST** /v1/skills/{skill_id}/discard-draft | Discard Skill Draft Handler
*SkillsApi* | [**exportSkill**](docs/SkillsApi.md#exportskill) | **GET** /v1/skills/{skill_id}/export | Export Skill Handler
*SkillsApi* | [**exportSkills**](docs/SkillsApi.md#exportskillsoperation) | **POST** /v1/skills/export | Export Skills Handler
*SkillsApi* | [**getSkill**](docs/SkillsApi.md#getskill) | **GET** /v1/skills/{skill_id} | Get Skill Handler
*SkillsApi* | [**importSkill**](docs/SkillsApi.md#importskill) | **POST** /v1/skills/import | Import Skill Handler
*SkillsApi* | [**listSkillVersions**](docs/SkillsApi.md#listskillversions) | **GET** /v1/skills/{skill_id}/versions | List Skill Versions Handler
*SkillsApi* | [**listSkills**](docs/SkillsApi.md#listskills) | **GET** /v1/skills | List Skills Handler
*SkillsApi* | [**publishSkillVersion**](docs/SkillsApi.md#publishskillversion) | **POST** /v1/skills/{skill_id}/versions | Publish Skill Version Handler
*SkillsApi* | [**searchSkills**](docs/SkillsApi.md#searchskillsoperation) | **POST** /v1/skills/search | Search Skills Handler
*SkillsApi* | [**updateSkill**](docs/SkillsApi.md#updateskilloperation) | **PATCH** /v1/skills/{skill_id} | Update Skill Handler
*SystemJobsApi* | [**bulkRerunDvWorkflows**](docs/SystemJobsApi.md#bulkrerundvworkflows) | **POST** /v1/system-jobs/document_versions/bulk-rerun | Bulk Rerun Dv Workflows Handler
*SystemJobsApi* | [**cancelTemporalWorkflow**](docs/SystemJobsApi.md#canceltemporalworkflow) | **DELETE** /v1/system-jobs/{workflow_id} | Cancel Temporal Workflow Handler
*SystemJobsApi* | [**dvWorkflowRerun**](docs/SystemJobsApi.md#dvworkflowrerun) | **POST** /v1/system-jobs/document_versions/{workflow_id} | Dv Workflow Rerun Handler
*SystemJobsApi* | [**getDvWorkflow**](docs/SystemJobsApi.md#getdvworkflow) | **GET** /v1/system-jobs/document_versions/{workflow_id} | Get Dv Workflow Handler
*SystemJobsApi* | [**getTemporalWorkflowStatus**](docs/SystemJobsApi.md#gettemporalworkflowstatus) | **GET** /v1/system-jobs/{workflow_id} | Get Temporal Workflow Status Handler
*SystemJobsApi* | [**getZipIngestionStatus**](docs/SystemJobsApi.md#getzipingestionstatus) | **GET** /v1/system-jobs/zip-ingestions/{workflow_id} | Get Zip Ingestion Status Handler
*SystemJobsApi* | [**listDvWorkflowUploaders**](docs/SystemJobsApi.md#listdvworkflowuploaders) | **GET** /v1/system-jobs/document_versions/uploaders | List Dv Workflow Uploaders Handler
*SystemJobsApi* | [**listDvWorkflows**](docs/SystemJobsApi.md#listdvworkflows) | **GET** /v1/system-jobs/document_versions | List Dv Workflows Handler
*TagsApi* | [**createTag**](docs/TagsApi.md#createtagoperation) | **POST** /v1/tags | Create Tag Handler
*TagsApi* | [**deleteTag**](docs/TagsApi.md#deletetag) | **DELETE** /v1/tags/{tag_id} | Delete Tag Handler
*TagsApi* | [**getTag**](docs/TagsApi.md#gettag) | **GET** /v1/tags/{tag_id} | Get Tag Handler
*TagsApi* | [**listTags**](docs/TagsApi.md#listtags) | **GET** /v1/tags | List Tags Handler
*TagsApi* | [**updateTag**](docs/TagsApi.md#updatetagoperation) | **PATCH** /v1/tags/{tag_id} | Update Tag Handler
*TenantGroupsApi* | [**addGroupMember**](docs/TenantGroupsApi.md#addgroupmember) | **POST** /v1/tenant-groups/{group_id}/members | Add Group Member Handler
*TenantGroupsApi* | [**createGroupPermission**](docs/TenantGroupsApi.md#creategrouppermissionoperation) | **POST** /v1/tenant-groups/{group_id}/permissions | Create Group Permission Handler
*TenantGroupsApi* | [**createTenantGroup**](docs/TenantGroupsApi.md#createtenantgroup) | **POST** /v1/tenant-groups | Create Tenant Group Handler
*TenantGroupsApi* | [**deleteGroupPermission**](docs/TenantGroupsApi.md#deletegrouppermission) | **DELETE** /v1/tenant-groups/{group_id}/permissions/{permission_id} | Delete Group Permission Handler
*TenantGroupsApi* | [**deleteTenantGroup**](docs/TenantGroupsApi.md#deletetenantgroup) | **DELETE** /v1/tenant-groups/{group_id} | Delete Tenant Group Handler
*TenantGroupsApi* | [**getTenantGroup**](docs/TenantGroupsApi.md#gettenantgroup) | **GET** /v1/tenant-groups/{group_id} | Get Tenant Group Handler
*TenantGroupsApi* | [**listGroupMembers**](docs/TenantGroupsApi.md#listgroupmembers) | **GET** /v1/tenant-groups/{group_id}/members | List Group Members Handler
*TenantGroupsApi* | [**listGroupPermissions**](docs/TenantGroupsApi.md#listgrouppermissions) | **GET** /v1/tenant-groups/{group_id}/permissions | List Group Permissions Handler
*TenantGroupsApi* | [**listMyGroups**](docs/TenantGroupsApi.md#listmygroups) | **GET** /v1/tenant-groups/my-group | List My Groups Handler
*TenantGroupsApi* | [**listTenantGroups**](docs/TenantGroupsApi.md#listtenantgroups) | **GET** /v1/tenant-groups | List Tenant Groups Handler
*TenantGroupsApi* | [**removeGroupMember**](docs/TenantGroupsApi.md#removegroupmember) | **DELETE** /v1/tenant-groups/{group_id}/members/{user_id} | Remove Group Member Handler
*TenantGroupsApi* | [**updateGroupPermission**](docs/TenantGroupsApi.md#updategrouppermissionoperation) | **PATCH** /v1/tenant-groups/{group_id}/permissions/{permission_id} | Update Group Permission Handler
*TenantGroupsApi* | [**updateTenantGroup**](docs/TenantGroupsApi.md#updatetenantgroup) | **PATCH** /v1/tenant-groups/{group_id} | Update Tenant Group Handler
*TenantsApi* | [**activateTenantUser**](docs/TenantsApi.md#activatetenantuser) | **POST** /v1/tenants/{tenant_id}/users/{user_id}/activate | Activate Tenant User Handler
*TenantsApi* | [**deactivateTenantUser**](docs/TenantsApi.md#deactivatetenantuser) | **POST** /v1/tenants/{tenant_id}/users/{user_id}/deactivate | Deactivate Tenant User Handler
*TenantsApi* | [**deleteTenant**](docs/TenantsApi.md#deletetenant) | **DELETE** /v1/tenants/{tenant_id} | Delete Tenant
*TenantsApi* | [**deleteTenantLogo**](docs/TenantsApi.md#deletetenantlogo) | **DELETE** /v1/tenants/{tenant_id}/branding/logo | Delete Tenant Logo
*TenantsApi* | [**deleteTenantUser**](docs/TenantsApi.md#deletetenantuser) | **DELETE** /v1/tenants/{tenant_id}/users/{user_id} | Delete Tenant User Handler
*TenantsApi* | [**getTenant**](docs/TenantsApi.md#gettenant) | **GET** /v1/tenants/{tenant_id} | Get Tenant
*TenantsApi* | [**getTenantPlan**](docs/TenantsApi.md#gettenantplan) | **GET** /v1/tenants/{tenant_id}/plan | Get Tenant Plan Handler
*TenantsApi* | [**getTenantQuotaState**](docs/TenantsApi.md#gettenantquotastate) | **GET** /v1/tenants/{tenant_id}/quota | Get Tenant Quota State Handler
*TenantsApi* | [**listTenantUsers**](docs/TenantsApi.md#listtenantusers) | **GET** /v1/tenants/{tenant_id}/users | List Tenant Users
*TenantsApi* | [**listTenants**](docs/TenantsApi.md#listtenants) | **GET** /v1/tenants | List Tenants
*TenantsApi* | [**updateTenant**](docs/TenantsApi.md#updatetenantoperation) | **PATCH** /v1/tenants/{tenant_id} | Update Tenant
*TenantsApi* | [**updateTenantUser**](docs/TenantsApi.md#updatetenantuser) | **PATCH** /v1/tenants/{tenant_id}/users/{user_id} | Update Tenant User
*TenantsApi* | [**uploadTenantLogo**](docs/TenantsApi.md#uploadtenantlogo) | **POST** /v1/tenants/{tenant_id}/branding/logo | Upload Tenant Logo
*ThreadMessagesApi* | [**controlThreadSteering**](docs/ThreadMessagesApi.md#controlthreadsteering) | **POST** /v1/threads/{thread_id}/messages/steering | Control Thread Steering Handler
*ThreadMessagesApi* | [**createThreadMessage**](docs/ThreadMessagesApi.md#createthreadmessageoperation) | **POST** /v1/threads/{thread_id}/messages | Create Thread Message Handler
*ThreadMessagesApi* | [**finalizeChatTurn**](docs/ThreadMessagesApi.md#finalizechatturnoperation) | **POST** /v1/threads/{thread_id}/messages/finalize | Finalize a thread turn
*ThreadMessagesApi* | [**getThreadMessage**](docs/ThreadMessagesApi.md#getthreadmessage) | **GET** /v1/threads/{thread_id}/messages/{message_id} | Get Thread Message Handler
*ThreadMessagesApi* | [**listThreadMessages**](docs/ThreadMessagesApi.md#listthreadmessages) | **GET** /v1/threads/{thread_id}/messages | List Thread Messages Handler
*ThreadMessagesApi* | [**listThreadModelHistory**](docs/ThreadMessagesApi.md#listthreadmodelhistory) | **GET** /v1/threads/{thread_id}/messages/history | List Thread Model History Handler
*ThreadMessagesApi* | [**saveTurnResponses**](docs/ThreadMessagesApi.md#saveturnresponsesoperation) | **POST** /v1/threads/{thread_id}/messages/responses | Save Turn Responses Handler
*ThreadsApi* | [**createThread**](docs/ThreadsApi.md#createthreadoperation) | **POST** /v1/threads | Create Thread Handler
*ThreadsApi* | [**deleteThread**](docs/ThreadsApi.md#deletethread) | **DELETE** /v1/threads/{thread_id} | Delete Thread Handler
*ThreadsApi* | [**getThread**](docs/ThreadsApi.md#getthread) | **GET** /v1/threads/{thread_id} | Get Thread Handler
*ThreadsApi* | [**listThreadDocuments**](docs/ThreadsApi.md#listthreaddocuments) | **GET** /v1/threads/{thread_id}/documents | List Thread Documents Handler
*ThreadsApi* | [**listThreads**](docs/ThreadsApi.md#listthreads) | **GET** /v1/threads | List Threads Handler
*ThreadsApi* | [**sendUserMessage**](docs/ThreadsApi.md#sendusermessage) | **POST** /v1/threads/{thread_id}/user_message | Send User Message Handler
*ThreadsApi* | [**steerThread**](docs/ThreadsApi.md#steerthreadoperation) | **POST** /v1/threads/{thread_id}/steer | Steer Thread Handler
*ThreadsApi* | [**streamThread**](docs/ThreadsApi.md#streamthread) | **GET** /v1/threads/{thread_id}/stream | Stream Thread Handler
*ThreadsApi* | [**updateThread**](docs/ThreadsApi.md#updatethreadoperation) | **PATCH** /v1/threads/{thread_id} | Update Thread Handler
*TranscriptionsApi* | [**createTranscription**](docs/TranscriptionsApi.md#createtranscription) | **POST** /v1/transcriptions | Create Transcription Handler
*TrashApi* | [**bulkPermanentlyDeleteTrash**](docs/TrashApi.md#bulkpermanentlydeletetrash) | **POST** /v1/trash/bulk-delete | Bulk Permanently Delete Trash Handler
*TrashApi* | [**bulkRestoreTrash**](docs/TrashApi.md#bulkrestoretrash) | **POST** /v1/trash/bulk-restore | Bulk Restore Trash Handler
*TrashApi* | [**getTrashItem**](docs/TrashApi.md#gettrashitem) | **GET** /v1/trash/{path_part_id} | Get Trash Item Handler
*TrashApi* | [**listTrash**](docs/TrashApi.md#listtrash) | **GET** /v1/trash | List Trash Handler
*TrashApi* | [**permanentlyDeleteTrashItem**](docs/TrashApi.md#permanentlydeletetrashitem) | **DELETE** /v1/trash/{path_part_id} | Permanently Delete Trash Item Handler
*TrashApi* | [**restoreTrashItem**](docs/TrashApi.md#restoretrashitem) | **POST** /v1/trash/{path_part_id}/restore | Restore Trash Item Handler
*UserPermissionsApi* | [**bulkGrantUserPermissions**](docs/UserPermissionsApi.md#bulkgrantuserpermissions) | **POST** /v1/user-permissions/bulk | Bulk Grant User Permissions Handler
*UserPermissionsApi* | [**bulkRevokeUserPermissions**](docs/UserPermissionsApi.md#bulkrevokeuserpermissions) | **POST** /v1/user-permissions/bulk-delete | Bulk Revoke User Permissions Handler
*UserPermissionsApi* | [**createUserPermission**](docs/UserPermissionsApi.md#createuserpermission) | **POST** /v1/user-permissions | Create User Permission Handler
*UserPermissionsApi* | [**deleteUserPermission**](docs/UserPermissionsApi.md#deleteuserpermission) | **DELETE** /v1/user-permissions/{permission_id} | Delete User Permission Handler
*UserPermissionsApi* | [**listUserPermissions**](docs/UserPermissionsApi.md#listuserpermissions) | **GET** /v1/user-permissions | List User Permissions Handler
*UserPermissionsApi* | [**updateUserPermission**](docs/UserPermissionsApi.md#updateuserpermission) | **PATCH** /v1/user-permissions/{permission_id} | Update User Permission Handler
*UsersApi* | [**deleteMyAvatar**](docs/UsersApi.md#deletemyavatar) | **DELETE** /v1/users/me/avatar | Delete My Avatar Handler
*UsersApi* | [**getMe**](docs/UsersApi.md#getme) | **GET** /v1/users/me | Get Me Handler
*UsersApi* | [**requestAccess**](docs/UsersApi.md#requestaccess) | **POST** /v1/users/me/access_requests | Request Access Handler
*UsersApi* | [**skipOnboarding**](docs/UsersApi.md#skiponboarding) | **POST** /v1/users/me/onboarding/skip | Skip Onboarding Handler
*UsersApi* | [**updateMe**](docs/UsersApi.md#updateme) | **PATCH** /v1/users | Update Me Handler
*UsersApi* | [**updateOnboardingState**](docs/UsersApi.md#updateonboardingstate) | **PATCH** /v1/users/me/onboarding | Update Onboarding State Handler
*UsersApi* | [**uploadMyAvatar**](docs/UsersApi.md#uploadmyavatar) | **POST** /v1/users/me/avatar | Upload My Avatar Handler
*WorkflowDefinitionsApi* | [**createWorkflowDefinition**](docs/WorkflowDefinitionsApi.md#createworkflowdefinitionoperation) | **POST** /v1/workflow-definitions | Create Workflow Definition Handler
*WorkflowDefinitionsApi* | [**createWorkflowRun**](docs/WorkflowDefinitionsApi.md#createworkflowrun) | **POST** /v1/workflow-definitions/{definition_id}/runs | Create Workflow Run Handler
*WorkflowDefinitionsApi* | [**deleteWorkflowDefinition**](docs/WorkflowDefinitionsApi.md#deleteworkflowdefinition) | **DELETE** /v1/workflow-definitions/{definition_id} | Delete Workflow Definition Handler
*WorkflowDefinitionsApi* | [**getWorkflowDefinition**](docs/WorkflowDefinitionsApi.md#getworkflowdefinition) | **GET** /v1/workflow-definitions/{definition_id} | Get Workflow Definition Handler
*WorkflowDefinitionsApi* | [**instantiateWorkflowTemplate**](docs/WorkflowDefinitionsApi.md#instantiateworkflowtemplateoperation) | **POST** /v1/workflow-definitions/{template_id}/instantiate | Instantiate Workflow Template Handler
*WorkflowDefinitionsApi* | [**listWorkflowDefinitions**](docs/WorkflowDefinitionsApi.md#listworkflowdefinitions) | **GET** /v1/workflow-definitions | List Workflow Definitions Handler
*WorkflowDefinitionsApi* | [**listWorkflowRuns**](docs/WorkflowDefinitionsApi.md#listworkflowruns) | **GET** /v1/workflow-definitions/{definition_id}/runs | List Workflow Runs Handler
*WorkflowDefinitionsApi* | [**updateWorkflowDefinition**](docs/WorkflowDefinitionsApi.md#updateworkflowdefinitionoperation) | **PUT** /v1/workflow-definitions/{definition_id} | Update Workflow Definition Handler
*WorkflowMemoryApi* | [**appendWorkflowMemoryChunk**](docs/WorkflowMemoryApi.md#appendworkflowmemorychunk) | **POST** /v1/workflow-definitions/{definition_id}/memory/chunks | Append Workflow Memory Chunk Handler
*WorkflowMemoryApi* | [**editWorkflowMemoryChunk**](docs/WorkflowMemoryApi.md#editworkflowmemorychunk) | **PATCH** /v1/workflow-definitions/{definition_id}/memory/chunks/{chunk_id} | Edit Workflow Memory Chunk Handler
*WorkflowMemoryApi* | [**forgetWorkflowMemoryChunk**](docs/WorkflowMemoryApi.md#forgetworkflowmemorychunk) | **DELETE** /v1/workflow-definitions/{definition_id}/memory/chunks/{chunk_id} | Forget Workflow Memory Chunk Handler
*WorkflowMemoryApi* | [**getWorkflowMemoryChunk**](docs/WorkflowMemoryApi.md#getworkflowmemorychunk) | **GET** /v1/workflow-definitions/{definition_id}/memory/chunks/{chunk_id} | Get Workflow Memory Chunk Handler
*WorkflowMemoryApi* | [**listWorkflowMemoryChunks**](docs/WorkflowMemoryApi.md#listworkflowmemorychunks) | **GET** /v1/workflow-definitions/{definition_id}/memory | List Workflow Memory Chunks Handler
*WorkflowRepositoryApi* | [**downloadWorkflowRepoBranchBundle**](docs/WorkflowRepositoryApi.md#downloadworkflowrepobranchbundle) | **GET** /v1/workflow-definitions/{definition_id}/memory/repo/branches/{run_id}/bundle | Download Workflow Repo Branch Bundle Handler
*WorkflowRepositoryApi* | [**downloadWorkflowRepoBundle**](docs/WorkflowRepositoryApi.md#downloadworkflowrepobundle) | **GET** /v1/workflow-definitions/{definition_id}/memory/repo/bundle | Download Workflow Repo Bundle Handler
*WorkflowRepositoryApi* | [**getWorkflowRepo**](docs/WorkflowRepositoryApi.md#getworkflowrepo) | **GET** /v1/workflow-definitions/{definition_id}/memory/repo | Get Workflow Repo Handler
*WorkflowRepositoryApi* | [**getWorkflowRepoBranch**](docs/WorkflowRepositoryApi.md#getworkflowrepobranch) | **GET** /v1/workflow-definitions/{definition_id}/memory/repo/branches/{run_id} | Get Workflow Repo Branch Handler
*WorkflowRepositoryApi* | [**getWorkflowRepoTree**](docs/WorkflowRepositoryApi.md#getworkflowrepotree) | **GET** /v1/workflow-definitions/{definition_id}/memory/repo/tree | Get Workflow Repo Tree Handler
*WorkflowRepositoryApi* | [**listWorkflowRepoVersions**](docs/WorkflowRepositoryApi.md#listworkflowrepoversions) | **GET** /v1/workflow-definitions/{definition_id}/memory/repo/versions | List Workflow Repo Versions Handler
*WorkflowRepositoryApi* | [**recordWorkflowRepoSkippedSave**](docs/WorkflowRepositoryApi.md#recordworkflowreposkippedsave) | **POST** /v1/workflow-definitions/{definition_id}/memory/repo/skipped-saves | Record Workflow Repo Skipped Save Handler
*WorkflowRepositoryApi* | [**saveWorkflowRepoBranch**](docs/WorkflowRepositoryApi.md#saveworkflowrepobranch) | **POST** /v1/workflow-definitions/{definition_id}/memory/repo/branches/{run_id}/versions | Save Workflow Repo Branch Handler
*WorkflowRepositoryApi* | [**saveWorkflowRepoVersion**](docs/WorkflowRepositoryApi.md#saveworkflowrepoversion) | **POST** /v1/workflow-definitions/{definition_id}/memory/repo/versions | Save Workflow Repo Version Handler
*WorkflowRunsApi* | [**cloneWorkflowRun**](docs/WorkflowRunsApi.md#cloneworkflowrunoperation) | **POST** /v1/workflow-runs/{run_id}/clone | Clone Workflow Run Handler
*WorkflowRunsApi* | [**deleteWorkflowRun**](docs/WorkflowRunsApi.md#deleteworkflowrun) | **DELETE** /v1/workflow-runs/{run_id} | Delete Workflow Run Handler
*WorkflowRunsApi* | [**getWorkflowRun**](docs/WorkflowRunsApi.md#getworkflowrun) | **GET** /v1/workflow-runs/{run_id} | Get Workflow Run Handler
*WorkflowRunsApi* | [**getWorkflowRunsSummary**](docs/WorkflowRunsApi.md#getworkflowrunssummary) | **GET** /v1/workflow-runs/summary | Get Workflow Runs Summary Handler
*WorkflowRunsApi* | [**listWorkflowRunsForTenant**](docs/WorkflowRunsApi.md#listworkflowrunsfortenant) | **GET** /v1/workflow-runs | List Workflow Runs For Tenant Handler
*WorkflowRunsApi* | [**publishWorkflowRunOutput**](docs/WorkflowRunsApi.md#publishworkflowrunoutput) | **POST** /v1/workflow-runs/{run_id}/outputs/{document_id}/publish | Publish Workflow Run Output Handler
*WorkflowRunsApi* | [**resumeWorkflowRun**](docs/WorkflowRunsApi.md#resumeworkflowrun) | **POST** /v1/workflow-runs/{run_id}/resume | Resume Workflow Run Handler
*WorkflowRunsApi* | [**retryWorkflowRun**](docs/WorkflowRunsApi.md#retryworkflowrun) | **POST** /v1/workflow-runs/{run_id}/retry | Retry Workflow Run Handler
*WorkflowRunsApi* | [**setWorkflowRunApproval**](docs/WorkflowRunsApi.md#setworkflowrunapprovaloperation) | **POST** /v1/workflow-runs/{run_id}/approval | Set Workflow Run Approval Handler
*WorkflowRunsApi* | [**startWorkflowRun**](docs/WorkflowRunsApi.md#startworkflowrunoperation) | **POST** /v1/workflow-runs/{run_id}/start | Start Workflow Run Handler
*WorkflowRunsApi* | [**stopWorkflowRun**](docs/WorkflowRunsApi.md#stopworkflowrun) | **POST** /v1/workflow-runs/{run_id}/stop | Stop Workflow Run Handler
*WorkflowRunsApi* | [**unpublishWorkflowRunOutput**](docs/WorkflowRunsApi.md#unpublishworkflowrunoutput) | **DELETE** /v1/workflow-runs/{run_id}/outputs/{document_id}/publish | Unpublish Workflow Run Output Handler
*WorkflowRunsApi* | [**updateWorkflowRun**](docs/WorkflowRunsApi.md#updateworkflowrunoperation) | **PATCH** /v1/workflow-runs/{run_id} | Update Workflow Run Handler
*WorkflowRunsApi* | [**workflowRunCallback**](docs/WorkflowRunsApi.md#workflowruncallbackoperation) | **POST** /v1/workflow-runs/{run_id}/callback | Workflow Run Callback Handler


### Models

- [AcceptDisclaimerRequest](docs/AcceptDisclaimerRequest.md)
- [AcceptInviteResponse](docs/AcceptInviteResponse.md)
- [AccessCheckResponse](docs/AccessCheckResponse.md)
- [AccessRequestResponse](docs/AccessRequestResponse.md)
- [ActivateSkillVersionRequest](docs/ActivateSkillVersionRequest.md)
- [ActiveTurn](docs/ActiveTurn.md)
- [AddMemberRequest](docs/AddMemberRequest.md)
- [AddedBy](docs/AddedBy.md)
- [AncestryResponse](docs/AncestryResponse.md)
- [ApiAuthConfig](docs/ApiAuthConfig.md)
- [ApiConnectionRequestRequest](docs/ApiConnectionRequestRequest.md)
- [ApiConnectionRequestResponse](docs/ApiConnectionRequestResponse.md)
- [ApiConnectionResponse](docs/ApiConnectionResponse.md)
- [ApiKeyResponse](docs/ApiKeyResponse.md)
- [AppendEventRequest](docs/AppendEventRequest.md)
- [AppendMemoryChunkRequest](docs/AppendMemoryChunkRequest.md)
- [Args](docs/Args.md)
- [AskRequest](docs/AskRequest.md)
- [AskResponse](docs/AskResponse.md)
- [AssistantResponseItem](docs/AssistantResponseItem.md)
- [BillingInterval](docs/BillingInterval.md)
- [BillingRedirectResponse](docs/BillingRedirectResponse.md)
- [BlockChangeType](docs/BlockChangeType.md)
- [BlockKind](docs/BlockKind.md)
- [BrandingLogoType](docs/BrandingLogoType.md)
- [BulkDeleteRequest](docs/BulkDeleteRequest.md)
- [BulkDownloadRequest](docs/BulkDownloadRequest.md)
- [BulkFailureReason](docs/BulkFailureReason.md)
- [BulkGrantItem](docs/BulkGrantItem.md)
- [BulkGrantItemFailure](docs/BulkGrantItemFailure.md)
- [BulkGrantRequest](docs/BulkGrantRequest.md)
- [BulkGrantResponse](docs/BulkGrantResponse.md)
- [BulkGrantSuccess](docs/BulkGrantSuccess.md)
- [BulkItemFailure](docs/BulkItemFailure.md)
- [BulkModelTablesRequest](docs/BulkModelTablesRequest.md)
- [BulkModelTablesResponse](docs/BulkModelTablesResponse.md)
- [BulkMoveRequest](docs/BulkMoveRequest.md)
- [BulkOperationResponse](docs/BulkOperationResponse.md)
- [BulkRerunRequest](docs/BulkRerunRequest.md)
- [BulkRevokeRequest](docs/BulkRevokeRequest.md)
- [BulkTagRequest](docs/BulkTagRequest.md)
- [BulkTrashRequest](docs/BulkTrashRequest.md)
- [CatalogColumnResponse](docs/CatalogColumnResponse.md)
- [CatalogTableResponse](docs/CatalogTableResponse.md)
- [CellChange](docs/CellChange.md)
- [CellChangeType](docs/CellChangeType.md)
- [CellDiff](docs/CellDiff.md)
- [ChangeClass](docs/ChangeClass.md)
- [ChangePhoneNumberRequest](docs/ChangePhoneNumberRequest.md)
- [CheckpointDetails](docs/CheckpointDetails.md)
- [ChunkBulkResponse](docs/ChunkBulkResponse.md)
- [ChunkContentItem](docs/ChunkContentItem.md)
- [ChunkDocumentResponse](docs/ChunkDocumentResponse.md)
- [ChunkDocumentVersionResponse](docs/ChunkDocumentVersionResponse.md)
- [ChunkLineageResponse](docs/ChunkLineageResponse.md)
- [ChunkMetadata](docs/ChunkMetadata.md)
- [ChunkNeighborsResponse](docs/ChunkNeighborsResponse.md)
- [ChunkResponse](docs/ChunkResponse.md)
- [ChunkSearchRequest](docs/ChunkSearchRequest.md)
- [ChunkType](docs/ChunkType.md)
- [Citation](docs/Citation.md)
- [CitationSourceState](docs/CitationSourceState.md)
- [CitedChunk](docs/CitedChunk.md)
- [CitedDocumentResponse](docs/CitedDocumentResponse.md)
- [CitingDocumentResponse](docs/CitingDocumentResponse.md)
- [ClearVersionContentsResponse](docs/ClearVersionContentsResponse.md)
- [CloneWorkflowRunRequest](docs/CloneWorkflowRunRequest.md)
- [ColumnConfig](docs/ColumnConfig.md)
- [ColumnReference](docs/ColumnReference.md)
- [CommonFileExclusionReason](docs/CommonFileExclusionReason.md)
- [CompleteAuthorizationRequest](docs/CompleteAuthorizationRequest.md)
- [CompleteAuthorizationResponse](docs/CompleteAuthorizationResponse.md)
- [CompleteUploadRequest](docs/CompleteUploadRequest.md)
- [ConnectionConfig](docs/ConnectionConfig.md)
- [ConnectionSummary](docs/ConnectionSummary.md)
- [ConnectorSyncStatus](docs/ConnectorSyncStatus.md)
- [ContentsSortOrder](docs/ContentsSortOrder.md)
- [CreateApiConnectionRequest](docs/CreateApiConnectionRequest.md)
- [CreateApiKeyRequest](docs/CreateApiKeyRequest.md)
- [CreateApiKeyResponse](docs/CreateApiKeyResponse.md)
- [CreateChunkLineageRequest](docs/CreateChunkLineageRequest.md)
- [CreateChunkRequest](docs/CreateChunkRequest.md)
- [CreateDashboardRequest](docs/CreateDashboardRequest.md)
- [CreateDataSourceRequest](docs/CreateDataSourceRequest.md)
- [CreateDocumentRequest](docs/CreateDocumentRequest.md)
- [CreateEmailMessageResponse](docs/CreateEmailMessageResponse.md)
- [CreateEmailMessageV2Response](docs/CreateEmailMessageV2Response.md)
- [CreateEmailThreadRequest](docs/CreateEmailThreadRequest.md)
- [CreateFolderRequest](docs/CreateFolderRequest.md)
- [CreateGroupPermissionRequest](docs/CreateGroupPermissionRequest.md)
- [CreateGroupRequest](docs/CreateGroupRequest.md)
- [CreateMailCredentialRequest](docs/CreateMailCredentialRequest.md)
- [CreatePasswordUserRequest](docs/CreatePasswordUserRequest.md)
- [CreatePermissionRequest](docs/CreatePermissionRequest.md)
- [CreatePhonePasswordUserRequest](docs/CreatePhonePasswordUserRequest.md)
- [CreateSectionRequest](docs/CreateSectionRequest.md)
- [CreateSkillRequest](docs/CreateSkillRequest.md)
- [CreateTagRequest](docs/CreateTagRequest.md)
- [CreateThreadMessageRequest](docs/CreateThreadMessageRequest.md)
- [CreateThreadRequest](docs/CreateThreadRequest.md)
- [CreateUploadRequest](docs/CreateUploadRequest.md)
- [CreateUploadResponse](docs/CreateUploadResponse.md)
- [CreateWorkflowDefinitionRequest](docs/CreateWorkflowDefinitionRequest.md)
- [CurrentUserResponse](docs/CurrentUserResponse.md)
- [DashboardAreaView](docs/DashboardAreaView.md)
- [DashboardArrangeTiles](docs/DashboardArrangeTiles.md)
- [DashboardBarView](docs/DashboardBarView.md)
- [DashboardChangedIds](docs/DashboardChangedIds.md)
- [DashboardComboView](docs/DashboardComboView.md)
- [DashboardDataResponse](docs/DashboardDataResponse.md)
- [DashboardDataset](docs/DashboardDataset.md)
- [DashboardDatasetResult](docs/DashboardDatasetResult.md)
- [DashboardDatasetRun](docs/DashboardDatasetRun.md)
- [DashboardDatasetStatus](docs/DashboardDatasetStatus.md)
- [DashboardDiagramView](docs/DashboardDiagramView.md)
- [DashboardDraftResponse](docs/DashboardDraftResponse.md)
- [DashboardFilter](docs/DashboardFilter.md)
- [DashboardFilterKind](docs/DashboardFilterKind.md)
- [DashboardFunnelView](docs/DashboardFunnelView.md)
- [DashboardGaugeView](docs/DashboardGaugeView.md)
- [DashboardHeatmapView](docs/DashboardHeatmapView.md)
- [DashboardKpiView](docs/DashboardKpiView.md)
- [DashboardLayout](docs/DashboardLayout.md)
- [DashboardLineView](docs/DashboardLineView.md)
- [DashboardMissingDataSource](docs/DashboardMissingDataSource.md)
- [DashboardMissingTable](docs/DashboardMissingTable.md)
- [DashboardMoveSection](docs/DashboardMoveSection.md)
- [DashboardOperation](docs/DashboardOperation.md)
- [DashboardOptionsSource](docs/DashboardOptionsSource.md)
- [DashboardPieView](docs/DashboardPieView.md)
- [DashboardPlaceTiles](docs/DashboardPlaceTiles.md)
- [DashboardPlaceholderView](docs/DashboardPlaceholderView.md)
- [DashboardPlacement](docs/DashboardPlacement.md)
- [DashboardRadarView](docs/DashboardRadarView.md)
- [DashboardRangeValue](docs/DashboardRangeValue.md)
- [DashboardRemoveDataset](docs/DashboardRemoveDataset.md)
- [DashboardRemoveFilter](docs/DashboardRemoveFilter.md)
- [DashboardRemoveSection](docs/DashboardRemoveSection.md)
- [DashboardRemoveTile](docs/DashboardRemoveTile.md)
- [DashboardResponse](docs/DashboardResponse.md)
- [DashboardScatterView](docs/DashboardScatterView.md)
- [DashboardSearchResult](docs/DashboardSearchResult.md)
- [DashboardSection](docs/DashboardSection.md)
- [DashboardSetMeta](docs/DashboardSetMeta.md)
- [DashboardSetSections](docs/DashboardSetSections.md)
- [DashboardShareCheckRequest](docs/DashboardShareCheckRequest.md)
- [DashboardShareCheckResponse](docs/DashboardShareCheckResponse.md)
- [DashboardShareRecipient](docs/DashboardShareRecipient.md)
- [DashboardSpec](docs/DashboardSpec.md)
- [DashboardTableColumn](docs/DashboardTableColumn.md)
- [DashboardTableSort](docs/DashboardTableSort.md)
- [DashboardTableView](docs/DashboardTableView.md)
- [DashboardTextView](docs/DashboardTextView.md)
- [DashboardTile](docs/DashboardTile.md)
- [DashboardTileCitation](docs/DashboardTileCitation.md)
- [DashboardTileSize](docs/DashboardTileSize.md)
- [DashboardUnreadableTable](docs/DashboardUnreadableTable.md)
- [DashboardUpsertDataset](docs/DashboardUpsertDataset.md)
- [DashboardUpsertFilter](docs/DashboardUpsertFilter.md)
- [DashboardUpsertTile](docs/DashboardUpsertTile.md)
- [DashboardValueFormat](docs/DashboardValueFormat.md)
- [DashboardView](docs/DashboardView.md)
- [DataSourceCatalogResponse](docs/DataSourceCatalogResponse.md)
- [DataSourceDescribeResponse](docs/DataSourceDescribeResponse.md)
- [DataSourceDetailResponse](docs/DataSourceDetailResponse.md)
- [DataSourceEngine](docs/DataSourceEngine.md)
- [DataSourceQueryRequest](docs/DataSourceQueryRequest.md)
- [DataSourceQueryResponse](docs/DataSourceQueryResponse.md)
- [DataSourceResponse](docs/DataSourceResponse.md)
- [DataSourceSchemaListItem](docs/DataSourceSchemaListItem.md)
- [DataSourceSchemaListResponse](docs/DataSourceSchemaListResponse.md)
- [DataSourceSchemaResponse](docs/DataSourceSchemaResponse.md)
- [DataSourceSyncResponse](docs/DataSourceSyncResponse.md)
- [DataSourceTableResponse](docs/DataSourceTableResponse.md)
- [DefinitionOutputStat](docs/DefinitionOutputStat.md)
- [DiagnosticTraceFailureReason](docs/DiagnosticTraceFailureReason.md)
- [DiagnosticTraceItem](docs/DiagnosticTraceItem.md)
- [DiagnosticTraceStatus](docs/DiagnosticTraceStatus.md)
- [DiagnosticsResponse](docs/DiagnosticsResponse.md)
- [DiffFormat](docs/DiffFormat.md)
- [DiffRow](docs/DiffRow.md)
- [DiffRowType](docs/DiffRowType.md)
- [DiffSpan](docs/DiffSpan.md)
- [DirectorySyncResponse](docs/DirectorySyncResponse.md)
- [DisplayNameFormat](docs/DisplayNameFormat.md)
- [DissolveSectionResponse](docs/DissolveSectionResponse.md)
- [DocEditPart](docs/DocEditPart.md)
- [DocumentApproval](docs/DocumentApproval.md)
- [DocumentBlockChange](docs/DocumentBlockChange.md)
- [DocumentCheckoutResponse](docs/DocumentCheckoutResponse.md)
- [DocumentDiff](docs/DocumentDiff.md)
- [DocumentDownloadResponse](docs/DocumentDownloadResponse.md)
- [DocumentOrigin](docs/DocumentOrigin.md)
- [DocumentResponse](docs/DocumentResponse.md)
- [DocumentType](docs/DocumentType.md)
- [DocumentVersionAction](docs/DocumentVersionAction.md)
- [DocumentVersionActionResponse](docs/DocumentVersionActionResponse.md)
- [DocumentVersionContentTypeFilter](docs/DocumentVersionContentTypeFilter.md)
- [DocumentVersionMetadata](docs/DocumentVersionMetadata.md)
- [DocumentVersionMetadataUpdate](docs/DocumentVersionMetadataUpdate.md)
- [DocumentVersionOrder](docs/DocumentVersionOrder.md)
- [DocumentVersionResponse](docs/DocumentVersionResponse.md)
- [DocxParagraphAnchorInput](docs/DocxParagraphAnchorInput.md)
- [DocxParagraphAnchorOutput](docs/DocxParagraphAnchorOutput.md)
- [DownloadArtifact](docs/DownloadArtifact.md)
- [DraftConflict](docs/DraftConflict.md)
- [DraftConflictReason](docs/DraftConflictReason.md)
- [EditDashboardDraftRequest](docs/EditDashboardDraftRequest.md)
- [EditMemoryChunkRequest](docs/EditMemoryChunkRequest.md)
- [EmailAccessToken](docs/EmailAccessToken.md)
- [EmailAttachmentError](docs/EmailAttachmentError.md)
- [EmailAttachmentResponse](docs/EmailAttachmentResponse.md)
- [EmailAttachmentV2Response](docs/EmailAttachmentV2Response.md)
- [EmailConfigChange](docs/EmailConfigChange.md)
- [EmailConfigSummary](docs/EmailConfigSummary.md)
- [EmailDeltaLinkRequest](docs/EmailDeltaLinkRequest.md)
- [EmailMessageDetailResponse](docs/EmailMessageDetailResponse.md)
- [EmailMessageOrder](docs/EmailMessageOrder.md)
- [EmailMessageResponse](docs/EmailMessageResponse.md)
- [EmailMessageV2DetailResponse](docs/EmailMessageV2DetailResponse.md)
- [EmailMessageV2Order](docs/EmailMessageV2Order.md)
- [EmailMessageV2Response](docs/EmailMessageV2Response.md)
- [EmailRemovedRequest](docs/EmailRemovedRequest.md)
- [EmailRemovedResponse](docs/EmailRemovedResponse.md)
- [EmailSentResponse](docs/EmailSentResponse.md)
- [EmailStoredIdsRequest](docs/EmailStoredIdsRequest.md)
- [EmailStoredIdsResponse](docs/EmailStoredIdsResponse.md)
- [EmailSyncConfig](docs/EmailSyncConfig.md)
- [EmailSyncProgress](docs/EmailSyncProgress.md)
- [EmailThreadLastMessage](docs/EmailThreadLastMessage.md)
- [EmailThreadOrder](docs/EmailThreadOrder.md)
- [EmailThreadResponse](docs/EmailThreadResponse.md)
- [EmailUnfinishedRequest](docs/EmailUnfinishedRequest.md)
- [EmailVerificationRequest](docs/EmailVerificationRequest.md)
- [EnrichedCitation](docs/EnrichedCitation.md)
- [EnrichedDashboardTileCitation](docs/EnrichedDashboardTileCitation.md)
- [EnrichedThreadMessageContent](docs/EnrichedThreadMessageContent.md)
- [EntitlementDefinitionResponse](docs/EntitlementDefinitionResponse.md)
- [EntitlementError](docs/EntitlementError.md)
- [EntitlementKey](docs/EntitlementKey.md)
- [EntitlementKind](docs/EntitlementKind.md)
- [EntitlementQuotaStatus](docs/EntitlementQuotaStatus.md)
- [EntitlementUsage](docs/EntitlementUsage.md)
- [ErrorResponse](docs/ErrorResponse.md)
- [EventResponse](docs/EventResponse.md)
- [ExcludedCommonFile](docs/ExcludedCommonFile.md)
- [ExportSkillsRequest](docs/ExportSkillsRequest.md)
- [ExtractRequest](docs/ExtractRequest.md)
- [ExtractResponse](docs/ExtractResponse.md)
- [FeaturesResponse](docs/FeaturesResponse.md)
- [FeedbackEventResponse](docs/FeedbackEventResponse.md)
- [FeedbackOrder](docs/FeedbackOrder.md)
- [FeedbackRating](docs/FeedbackRating.md)
- [FeedbackReason](docs/FeedbackReason.md)
- [FeedbackTargetType](docs/FeedbackTargetType.md)
- [FinalizeChatTurnRequest](docs/FinalizeChatTurnRequest.md)
- [FolderAction](docs/FolderAction.md)
- [FolderActionResponse](docs/FolderActionResponse.md)
- [FolderResponse](docs/FolderResponse.md)
- [FolderResponseOrDocumentResponseOrWorkflowDefinitionResponseOrWorkflowRunResponseOrDataSourceResponseOrDataSourceSchemaR](docs/FolderResponseOrDocumentResponseOrWorkflowDefinitionResponseOrWorkflowRunResponseOrDataSourceResponseOrDataSourceSchemaR.md)
- [GroupMemberOrder](docs/GroupMemberOrder.md)
- [GroupPermissionOrder](docs/GroupPermissionOrder.md)
- [GroupPermissionResponse](docs/GroupPermissionResponse.md)
- [GroupResponse](docs/GroupResponse.md)
- [GuideModuleProgress](docs/GuideModuleProgress.md)
- [GuideModuleStatus](docs/GuideModuleStatus.md)
- [GuideModules](docs/GuideModules.md)
- [HTTPValidationError](docs/HTTPValidationError.md)
- [HealthCheckResponse](docs/HealthCheckResponse.md)
- [HourHistogramResponse](docs/HourHistogramResponse.md)
- [HybridSearchProfile](docs/HybridSearchProfile.md)
- [IdpConfig](docs/IdpConfig.md)
- [IdpType](docs/IdpType.md)
- [ImageTaxonomy](docs/ImageTaxonomy.md)
- [IndexActivation](docs/IndexActivation.md)
- [InformationStatistics](docs/InformationStatistics.md)
- [IngestDocumentResponse](docs/IngestDocumentResponse.md)
- [IngestUntil](docs/IngestUntil.md)
- [IngestZipResponse](docs/IngestZipResponse.md)
- [IngestionMode](docs/IngestionMode.md)
- [Input](docs/Input.md)
- [InputOrigin](docs/InputOrigin.md)
- [InputSnapshot](docs/InputSnapshot.md)
- [InstantiateWorkflowTemplateRequest](docs/InstantiateWorkflowTemplateRequest.md)
- [InstructionSnapshot](docs/InstructionSnapshot.md)
- [InviteLinkSettingsRequest](docs/InviteLinkSettingsRequest.md)
- [InviteLinkSettingsResponse](docs/InviteLinkSettingsResponse.md)
- [InviteOrder](docs/InviteOrder.md)
- [InvitePreviewResponse](docs/InvitePreviewResponse.md)
- [InvitePreviewState](docs/InvitePreviewState.md)
- [InviteRejection](docs/InviteRejection.md)
- [InviteResponse](docs/InviteResponse.md)
- [InviteStatus](docs/InviteStatus.md)
- [InviteUserRequest](docs/InviteUserRequest.md)
- [ItemPermissions](docs/ItemPermissions.md)
- [KbMetric](docs/KbMetric.md)
- [KbSummaryResponse](docs/KbSummaryResponse.md)
- [KbTimeseriesResponse](docs/KbTimeseriesResponse.md)
- [LabeledSeries](docs/LabeledSeries.md)
- [LandSpreadsheetTableRequest](docs/LandSpreadsheetTableRequest.md)
- [LastRunSummary](docs/LastRunSummary.md)
- [LeaderboardEntry](docs/LeaderboardEntry.md)
- [LineageEdgeResponse](docs/LineageEdgeResponse.md)
- [LineageGraphResponse](docs/LineageGraphResponse.md)
- [LineageNodeResponse](docs/LineageNodeResponse.md)
- [ListedItem](docs/ListedItem.md)
- [LocalizedTextResponse](docs/LocalizedTextResponse.md)
- [LocationInner](docs/LocationInner.md)
- [MailCredentialListResponse](docs/MailCredentialListResponse.md)
- [MailCredentialOption](docs/MailCredentialOption.md)
- [MailCredentialResponse](docs/MailCredentialResponse.md)
- [MailEmbedState](docs/MailEmbedState.md)
- [MailIngestionState](docs/MailIngestionState.md)
- [MarkAllNotificationsReadResponse](docs/MarkAllNotificationsReadResponse.md)
- [MembershipResponse](docs/MembershipResponse.md)
- [MemoryBodyResponse](docs/MemoryBodyResponse.md)
- [MemoryEntryResponse](docs/MemoryEntryResponse.md)
- [MemoryKind](docs/MemoryKind.md)
- [MemoryScope](docs/MemoryScope.md)
- [MessageRole](docs/MessageRole.md)
- [MessageUsage](docs/MessageUsage.md)
- [ModelTableRequest](docs/ModelTableRequest.md)
- [ModelTableResult](docs/ModelTableResult.md)
- [NetworkClass](docs/NetworkClass.md)
- [NonFilesystemReferenceType](docs/NonFilesystemReferenceType.md)
- [NotificationCategoryResponse](docs/NotificationCategoryResponse.md)
- [NotificationChannelResponse](docs/NotificationChannelResponse.md)
- [NotificationPreferenceResponse](docs/NotificationPreferenceResponse.md)
- [NotificationPreferenceUpdate](docs/NotificationPreferenceUpdate.md)
- [NotificationPreferencesResponse](docs/NotificationPreferencesResponse.md)
- [NotificationResponse](docs/NotificationResponse.md)
- [NotificationSubjectResponse](docs/NotificationSubjectResponse.md)
- [NotificationTypeResponse](docs/NotificationTypeResponse.md)
- [OnboardingState](docs/OnboardingState.md)
- [OnboardingStateUpdate](docs/OnboardingStateUpdate.md)
- [OnboardingStep](docs/OnboardingStep.md)
- [OutputPublication](docs/OutputPublication.md)
- [OutputStatus](docs/OutputStatus.md)
- [PaginatedResponseAnnotatedUnionFolderResponseDocumentResponseWorkflowDefinitionResponseWorkflowRunResponseDat](docs/PaginatedResponseAnnotatedUnionFolderResponseDocumentResponseWorkflowDefinitionResponseWorkflowRunResponseDat.md)
- [PaginatedResponseAnnotatedUnionSectionContentItemChunkContentItemDiscriminator](docs/PaginatedResponseAnnotatedUnionSectionContentItemChunkContentItemDiscriminator.md)
- [PaginatedResponseCitedDocumentResponse](docs/PaginatedResponseCitedDocumentResponse.md)
- [PaginatedResponseCitingDocumentResponse](docs/PaginatedResponseCitingDocumentResponse.md)
- [PaginatedResponseDocumentResponse](docs/PaginatedResponseDocumentResponse.md)
- [PaginatedResponseDocumentVersionResponse](docs/PaginatedResponseDocumentVersionResponse.md)
- [PaginatedResponseEmailMessageResponse](docs/PaginatedResponseEmailMessageResponse.md)
- [PaginatedResponseEmailMessageV2Response](docs/PaginatedResponseEmailMessageV2Response.md)
- [PaginatedResponseEmailThreadResponse](docs/PaginatedResponseEmailThreadResponse.md)
- [PaginatedResponseEventResponse](docs/PaginatedResponseEventResponse.md)
- [PaginatedResponseFeedbackEventResponse](docs/PaginatedResponseFeedbackEventResponse.md)
- [PaginatedResponseFolderResponse](docs/PaginatedResponseFolderResponse.md)
- [PaginatedResponseGroupPermissionResponse](docs/PaginatedResponseGroupPermissionResponse.md)
- [PaginatedResponseGroupResponse](docs/PaginatedResponseGroupResponse.md)
- [PaginatedResponseInviteResponse](docs/PaginatedResponseInviteResponse.md)
- [PaginatedResponseListedItem](docs/PaginatedResponseListedItem.md)
- [PaginatedResponseMembershipResponse](docs/PaginatedResponseMembershipResponse.md)
- [PaginatedResponseMemoryEntryResponse](docs/PaginatedResponseMemoryEntryResponse.md)
- [PaginatedResponseNotificationResponse](docs/PaginatedResponseNotificationResponse.md)
- [PaginatedResponsePathPartResponse](docs/PaginatedResponsePathPartResponse.md)
- [PaginatedResponsePendingMemoryChunkResponse](docs/PaginatedResponsePendingMemoryChunkResponse.md)
- [PaginatedResponsePermissionResponse](docs/PaginatedResponsePermissionResponse.md)
- [PaginatedResponsePlanResponse](docs/PaginatedResponsePlanResponse.md)
- [PaginatedResponseRepoVersionResponse](docs/PaginatedResponseRepoVersionResponse.md)
- [PaginatedResponseSkillResponse](docs/PaginatedResponseSkillResponse.md)
- [PaginatedResponseTagResponse](docs/PaginatedResponseTagResponse.md)
- [PaginatedResponseTenantResponse](docs/PaginatedResponseTenantResponse.md)
- [PaginatedResponseTenantUserResponse](docs/PaginatedResponseTenantUserResponse.md)
- [PaginatedResponseThreadDocumentResponse](docs/PaginatedResponseThreadDocumentResponse.md)
- [PaginatedResponseThreadMessageResponse](docs/PaginatedResponseThreadMessageResponse.md)
- [PaginatedResponseThreadResponse](docs/PaginatedResponseThreadResponse.md)
- [PaginatedResponseTrashItemResponse](docs/PaginatedResponseTrashItemResponse.md)
- [PaginatedResponseUserInfo](docs/PaginatedResponseUserInfo.md)
- [PaginatedResponseWorkflowDefinitionResponse](docs/PaginatedResponseWorkflowDefinitionResponse.md)
- [PaginatedResponseWorkflowRunResponse](docs/PaginatedResponseWorkflowRunResponse.md)
- [PaginatedResponseWorkflowSummaryResponse](docs/PaginatedResponseWorkflowSummaryResponse.md)
- [PartType](docs/PartType.md)
- [PasswordResetRequest](docs/PasswordResetRequest.md)
- [PasswordResetTokenResponse](docs/PasswordResetTokenResponse.md)
- [PasswordResetWithTokenRequest](docs/PasswordResetWithTokenRequest.md)
- [PathOrder](docs/PathOrder.md)
- [PathPartAncestorItem](docs/PathPartAncestorItem.md)
- [PathPartApprovalDecision](docs/PathPartApprovalDecision.md)
- [PathPartApprovalResponse](docs/PathPartApprovalResponse.md)
- [PathPartApprovalState](docs/PathPartApprovalState.md)
- [PathPartResponse](docs/PathPartResponse.md)
- [PathPartTagsResponse](docs/PathPartTagsResponse.md)
- [PendingMemoryChunkResponse](docs/PendingMemoryChunkResponse.md)
- [PendingSteer](docs/PendingSteer.md)
- [PermissionAction](docs/PermissionAction.md)
- [PermissionResponse](docs/PermissionResponse.md)
- [PhoneValidationResponse](docs/PhoneValidationResponse.md)
- [PhoneVerificationRequest](docs/PhoneVerificationRequest.md)
- [PinnablePartType](docs/PinnablePartType.md)
- [PipelineState](docs/PipelineState.md)
- [PipelineStatus](docs/PipelineStatus.md)
- [PixelRegion](docs/PixelRegion.md)
- [PlanChangeRequest](docs/PlanChangeRequest.md)
- [PlanCheckoutRequest](docs/PlanCheckoutRequest.md)
- [PlanEntitlementResponse](docs/PlanEntitlementResponse.md)
- [PlanRef](docs/PlanRef.md)
- [PlanResponse](docs/PlanResponse.md)
- [Polygon](docs/Polygon.md)
- [PolygonReference](docs/PolygonReference.md)
- [ProposeMemoryChunkRequest](docs/ProposeMemoryChunkRequest.md)
- [PublicationLink](docs/PublicationLink.md)
- [PublishDashboardRequest](docs/PublishDashboardRequest.md)
- [PublishFailureCode](docs/PublishFailureCode.md)
- [PublishOutputRequest](docs/PublishOutputRequest.md)
- [PublishedCopies](docs/PublishedCopies.md)
- [PublishedCopiesChoice](docs/PublishedCopiesChoice.md)
- [PublishedCopy](docs/PublishedCopy.md)
- [QueryDashboardDataRequest](docs/QueryDashboardDataRequest.md)
- [RateLimit](docs/RateLimit.md)
- [RateLimitUsage](docs/RateLimitUsage.md)
- [ReasoningPart](docs/ReasoningPart.md)
- [RecentDocumentResponse](docs/RecentDocumentResponse.md)
- [RecordRepoSaveSkipRequest](docs/RecordRepoSaveSkipRequest.md)
- [ReferenceType](docs/ReferenceType.md)
- [ReorderPathPartRequest](docs/ReorderPathPartRequest.md)
- [RepoBranchResponse](docs/RepoBranchResponse.md)
- [RepoCommitSummary](docs/RepoCommitSummary.md)
- [RepoSaveSkipReason](docs/RepoSaveSkipReason.md)
- [RepoSnapshot](docs/RepoSnapshot.md)
- [RepoTreeEntry](docs/RepoTreeEntry.md)
- [RepoTreeResponse](docs/RepoTreeResponse.md)
- [RepoVersionResponse](docs/RepoVersionResponse.md)
- [RequestPhoneChangeRequest](docs/RequestPhoneChangeRequest.md)
- [ResolvedRef](docs/ResolvedRef.md)
- [ResolvedReferenceInput](docs/ResolvedReferenceInput.md)
- [ResolvedReferenceOutput](docs/ResolvedReferenceOutput.md)
- [ResponseSendPwResetEmail](docs/ResponseSendPwResetEmail.md)
- [RetireMailCredentialResponse](docs/RetireMailCredentialResponse.md)
- [RevisionEdit](docs/RevisionEdit.md)
- [RootResponse](docs/RootResponse.md)
- [RotateMailCredentialRequest](docs/RotateMailCredentialRequest.md)
- [RotateMailCredentialResponse](docs/RotateMailCredentialResponse.md)
- [RunFailureCode](docs/RunFailureCode.md)
- [RunFolder](docs/RunFolder.md)
- [RunFolderRef](docs/RunFolderRef.md)
- [RunTimeseriesResponse](docs/RunTimeseriesResponse.md)
- [RunsInProgressStatus](docs/RunsInProgressStatus.md)
- [SSOInitiateResponse](docs/SSOInitiateResponse.md)
- [SaveTurnResponsesRequest](docs/SaveTurnResponsesRequest.md)
- [ScheduleCadence](docs/ScheduleCadence.md)
- [ScheduledChange](docs/ScheduledChange.md)
- [ScoredChunkResponse](docs/ScoredChunkResponse.md)
- [SealedBy](docs/SealedBy.md)
- [SearchDashboardsRequest](docs/SearchDashboardsRequest.md)
- [SearchDashboardsResponse](docs/SearchDashboardsResponse.md)
- [SearchItemsResponse](docs/SearchItemsResponse.md)
- [SearchSkillsRequest](docs/SearchSkillsRequest.md)
- [SearchSkillsResponse](docs/SearchSkillsResponse.md)
- [SearchSortOrder](docs/SearchSortOrder.md)
- [SearchTablesRequest](docs/SearchTablesRequest.md)
- [SearchTablesResponse](docs/SearchTablesResponse.md)
- [SearchType](docs/SearchType.md)
- [SearchablePartType](docs/SearchablePartType.md)
- [SeatQuotaStatus](docs/SeatQuotaStatus.md)
- [SeatsError](docs/SeatsError.md)
- [SectionContentItem](docs/SectionContentItem.md)
- [SectionContentItemOrChunkContentItem](docs/SectionContentItemOrChunkContentItem.md)
- [SectionResponse](docs/SectionResponse.md)
- [SectionSystemMetadata](docs/SectionSystemMetadata.md)
- [SegmentSpan](docs/SegmentSpan.md)
- [SendPasswordResetRequest](docs/SendPasswordResetRequest.md)
- [SetApprovalStateRequest](docs/SetApprovalStateRequest.md)
- [SetWorkflowRunApprovalRequest](docs/SetWorkflowRunApprovalRequest.md)
- [SheetVisibilityChange](docs/SheetVisibilityChange.md)
- [SignInRequest](docs/SignInRequest.md)
- [SignUpResponse](docs/SignUpResponse.md)
- [SkillFile](docs/SkillFile.md)
- [SkillFileDocument](docs/SkillFileDocument.md)
- [SkillOrder](docs/SkillOrder.md)
- [SkillResponse](docs/SkillResponse.md)
- [SkillSearchResult](docs/SkillSearchResult.md)
- [SkillVersionResponse](docs/SkillVersionResponse.md)
- [SortDirection](docs/SortDirection.md)
- [SourceConfigSummary](docs/SourceConfigSummary.md)
- [SourceType](docs/SourceType.md)
- [SpreadsheetColumn](docs/SpreadsheetColumn.md)
- [SpreadsheetColumnRequest](docs/SpreadsheetColumnRequest.md)
- [SpreadsheetColumnType](docs/SpreadsheetColumnType.md)
- [SpreadsheetTableResponse](docs/SpreadsheetTableResponse.md)
- [SpreadsheetTableStatus](docs/SpreadsheetTableStatus.md)
- [StartAuthorizationResponse](docs/StartAuthorizationResponse.md)
- [StartWorkflowRunRequest](docs/StartWorkflowRunRequest.md)
- [SteerThreadRequest](docs/SteerThreadRequest.md)
- [SteerThreadResponse](docs/SteerThreadResponse.md)
- [SteeringCommand](docs/SteeringCommand.md)
- [SteeringFailureReason](docs/SteeringFailureReason.md)
- [SteeringStatus](docs/SteeringStatus.md)
- [Step](docs/Step.md)
- [StepKind](docs/StepKind.md)
- [StructuredChange](docs/StructuredChange.md)
- [StructuredChangeType](docs/StructuredChangeType.md)
- [StructuredDiff](docs/StructuredDiff.md)
- [SubmitFeedbackRequest](docs/SubmitFeedbackRequest.md)
- [SubtreeChunkGroup](docs/SubtreeChunkGroup.md)
- [SubtreeChunksResponse](docs/SubtreeChunksResponse.md)
- [SupportedIdP](docs/SupportedIdP.md)
- [SupportedLanguage](docs/SupportedLanguage.md)
- [TableCellChange](docs/TableCellChange.md)
- [TableSearchResult](docs/TableSearchResult.md)
- [TagOrder](docs/TagOrder.md)
- [TagResponse](docs/TagResponse.md)
- [TemporalWorkflowStatusResponse](docs/TemporalWorkflowStatusResponse.md)
- [TenantBrandingResponse](docs/TenantBrandingResponse.md)
- [TenantGroupOrder](docs/TenantGroupOrder.md)
- [TenantPlanResponse](docs/TenantPlanResponse.md)
- [TenantQuotaResponse](docs/TenantQuotaResponse.md)
- [TenantResponse](docs/TenantResponse.md)
- [TenantSettingsResponse](docs/TenantSettingsResponse.md)
- [TenantSettingsUpdate](docs/TenantSettingsUpdate.md)
- [TenantUserEditRequest](docs/TenantUserEditRequest.md)
- [TenantUserJoinMethod](docs/TenantUserJoinMethod.md)
- [TenantUserOrder](docs/TenantUserOrder.md)
- [TenantUserResponse](docs/TenantUserResponse.md)
- [TenantUserRole](docs/TenantUserRole.md)
- [TestConnectionRequest](docs/TestConnectionRequest.md)
- [TestConnectionResponse](docs/TestConnectionResponse.md)
- [TextDiff](docs/TextDiff.md)
- [TextPart](docs/TextPart.md)
- [TextPartOrReasoningPartOrToolPartOrDocEditPart](docs/TextPartOrReasoningPartOrToolPartOrDocEditPart.md)
- [ThreadDocumentResponse](docs/ThreadDocumentResponse.md)
- [ThreadDocumentRole](docs/ThreadDocumentRole.md)
- [ThreadMessageContent](docs/ThreadMessageContent.md)
- [ThreadMessageDetails](docs/ThreadMessageDetails.md)
- [ThreadMessageResponse](docs/ThreadMessageResponse.md)
- [ThreadOrder](docs/ThreadOrder.md)
- [ThreadResponse](docs/ThreadResponse.md)
- [TimeBucket](docs/TimeBucket.md)
- [TimeseriesPoint](docs/TimeseriesPoint.md)
- [ToolDisplayType](docs/ToolDisplayType.md)
- [ToolPart](docs/ToolPart.md)
- [ToolStatus](docs/ToolStatus.md)
- [TopupCheckoutRequest](docs/TopupCheckoutRequest.md)
- [TraceKind](docs/TraceKind.md)
- [TranscriptionResponse](docs/TranscriptionResponse.md)
- [TransferOwnerRequest](docs/TransferOwnerRequest.md)
- [TransferOwnerResponse](docs/TransferOwnerResponse.md)
- [TrashItemDetailResponse](docs/TrashItemDetailResponse.md)
- [TrashItemResponse](docs/TrashItemResponse.md)
- [TurnResponseWrite](docs/TurnResponseWrite.md)
- [UnfinishedMail](docs/UnfinishedMail.md)
- [UnprocessableEntityResponse](docs/UnprocessableEntityResponse.md)
- [UnreadNotificationCountResponse](docs/UnreadNotificationCountResponse.md)
- [UpdateApiConnectionRequest](docs/UpdateApiConnectionRequest.md)
- [UpdateChunkContentRequest](docs/UpdateChunkContentRequest.md)
- [UpdateChunkMetadataRequest](docs/UpdateChunkMetadataRequest.md)
- [UpdateDataSourceRequest](docs/UpdateDataSourceRequest.md)
- [UpdateDocumentRequest](docs/UpdateDocumentRequest.md)
- [UpdateEmailMessageRequest](docs/UpdateEmailMessageRequest.md)
- [UpdateEmailThreadRequest](docs/UpdateEmailThreadRequest.md)
- [UpdateFolderRequest](docs/UpdateFolderRequest.md)
- [UpdateGroupPermissionRequest](docs/UpdateGroupPermissionRequest.md)
- [UpdateGroupRequest](docs/UpdateGroupRequest.md)
- [UpdateInviteRequest](docs/UpdateInviteRequest.md)
- [UpdateMailCredentialRequest](docs/UpdateMailCredentialRequest.md)
- [UpdateNotificationPreferencesRequest](docs/UpdateNotificationPreferencesRequest.md)
- [UpdatePermissionRequest](docs/UpdatePermissionRequest.md)
- [UpdateSectionRequest](docs/UpdateSectionRequest.md)
- [UpdateSkillRequest](docs/UpdateSkillRequest.md)
- [UpdateTableRequest](docs/UpdateTableRequest.md)
- [UpdateTagRequest](docs/UpdateTagRequest.md)
- [UpdateTenantRequest](docs/UpdateTenantRequest.md)
- [UpdateThreadRequest](docs/UpdateThreadRequest.md)
- [UpdateUserRequest](docs/UpdateUserRequest.md)
- [UpdateWorkflowDefinitionRequest](docs/UpdateWorkflowDefinitionRequest.md)
- [UpdateWorkflowRunRequest](docs/UpdateWorkflowRunRequest.md)
- [UploadConstraints](docs/UploadConstraints.md)
- [UploadFormat](docs/UploadFormat.md)
- [UploadPartResponse](docs/UploadPartResponse.md)
- [UploadStatusResponse](docs/UploadStatusResponse.md)
- [UserInfo](docs/UserInfo.md)
- [UserMessageRequest](docs/UserMessageRequest.md)
- [UserMessageResponse](docs/UserMessageResponse.md)
- [UserPermissionOrder](docs/UserPermissionOrder.md)
- [UserResponse](docs/UserResponse.md)
- [ValidateResetCodeRequest](docs/ValidateResetCodeRequest.md)
- [ValidationError](docs/ValidationError.md)
- [VersionChunkIdsResponse](docs/VersionChunkIdsResponse.md)
- [VersionDiffResponse](docs/VersionDiffResponse.md)
- [WorkflowActionResponse](docs/WorkflowActionResponse.md)
- [WorkflowAdoptionStats](docs/WorkflowAdoptionStats.md)
- [WorkflowCallbackResponse](docs/WorkflowCallbackResponse.md)
- [WorkflowCancelResponse](docs/WorkflowCancelResponse.md)
- [WorkflowDefinitionOrder](docs/WorkflowDefinitionOrder.md)
- [WorkflowDefinitionResponse](docs/WorkflowDefinitionResponse.md)
- [WorkflowDetailResponse](docs/WorkflowDetailResponse.md)
- [WorkflowExecutionState](docs/WorkflowExecutionState.md)
- [WorkflowLeaderboardResponse](docs/WorkflowLeaderboardResponse.md)
- [WorkflowOutputStatsResponse](docs/WorkflowOutputStatsResponse.md)
- [WorkflowRepoResponse](docs/WorkflowRepoResponse.md)
- [WorkflowRunAsset](docs/WorkflowRunAsset.md)
- [WorkflowRunCallbackRequest](docs/WorkflowRunCallbackRequest.md)
- [WorkflowRunOrder](docs/WorkflowRunOrder.md)
- [WorkflowRunResponse](docs/WorkflowRunResponse.md)
- [WorkflowRunSnapshot](docs/WorkflowRunSnapshot.md)
- [WorkflowRunSummaryResponse](docs/WorkflowRunSummaryResponse.md)
- [WorkflowSummaryResponse](docs/WorkflowSummaryResponse.md)
- [XlsxCellAnchorInput](docs/XlsxCellAnchorInput.md)
- [XlsxCellAnchorInputOrDocxParagraphAnchorInput](docs/XlsxCellAnchorInputOrDocxParagraphAnchorInput.md)
- [XlsxCellAnchorOutput](docs/XlsxCellAnchorOutput.md)
- [XlsxCellAnchorOutputOrDocxParagraphAnchorOutput](docs/XlsxCellAnchorOutputOrDocxParagraphAnchorOutput.md)
- [YidingConfig](docs/YidingConfig.md)
- [YidingConfigChange](docs/YidingConfigChange.md)
- [YidingCursor](docs/YidingCursor.md)
- [ZipFileResult](docs/ZipFileResult.md)
- [ZipIngestionStatusResponse](docs/ZipIngestionStatusResponse.md)
- [ZipMemberStatusResponse](docs/ZipMemberStatusResponse.md)

### Authorization


Authentication schemes defined for the API:
<a id="cookieAuth"></a>
#### cookieAuth


- **Type**: API key
- **API key parameter name**: `ks_uat`
- **Location**: 
<a id="bearerAuth"></a>
#### bearerAuth


- **Type**: HTTP Bearer Token authentication

## About

This TypeScript SDK client supports the [Fetch API](https://fetch.spec.whatwg.org/)
and is automatically generated by the
[OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `development`
- Package version: `3.52.0`
- Generator version: `7.26.0`
- Build package: `org.openapitools.codegen.languages.TypeScriptFetchClientCodegen`

The generated npm module supports the following:

- Environments
  * Node.js
  * Webpack
  * Browserify
- Language levels
  * ES5 - you must have a Promises/A+ library installed
  * ES6
- Module systems
  * CommonJS
  * ES6 module system


## Development

### Building

To build the TypeScript source code, you need to have Node.js and npm installed.
After cloning the repository, navigate to the project directory and run:

```bash
npm install
npm run build
```

### Publishing

Once you've built the package, you can publish it to npm:

```bash
npm publish
```

## License

[]()
