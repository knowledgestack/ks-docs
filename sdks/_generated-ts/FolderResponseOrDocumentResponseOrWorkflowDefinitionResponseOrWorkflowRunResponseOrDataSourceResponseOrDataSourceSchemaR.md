
# FolderResponseOrDocumentResponseOrWorkflowDefinitionResponseOrWorkflowRunResponseOrDataSourceResponseOrDataSourceSchemaR


## Properties

Name | Type
------------ | -------------
`partType` | string
`id` | string
`pathPartId` | string
`name` | string
`parentPathPartId` | string
`materializedPath` | string
`systemManaged` | boolean
`approvalState` | [PathPartApprovalState](PathPartApprovalState.md)
`excludeFromQdrant` | boolean
`tenantId` | string
`owner` | [UserInfo](UserInfo.md)
`createdAt` | Date
`updatedAt` | Date
`tags` | [Array&lt;TagResponse&gt;](TagResponse.md)
`pinnedAt` | Date
`permissions` | [ItemPermissions](ItemPermissions.md)
`documentType` | [DocumentType](DocumentType.md)
`documentOrigin` | [DocumentOrigin](DocumentOrigin.md)
`activeVersionId` | string
`activeVersion` | [DocumentVersionResponse](DocumentVersionResponse.md)
`checkout` | [DocumentCheckoutResponse](DocumentCheckoutResponse.md)
`publishedFrom` | [PublicationLink](PublicationLink.md)
`publishedTo` | [PublicationLink](PublicationLink.md)
`approval` | [DocumentApproval](DocumentApproval.md)
`description` | string
`maxRunDurationSeconds` | number
`instructionPathPartId` | string
`isActive` | boolean
`approvalRequired` | boolean
`isTemplate` | boolean
`selectedSkillIds` | Array&lt;string&gt;
`commonFilePathPartIds` | Array&lt;string&gt;
`defaultPublishPathPartId` | string
`autoPublish` | boolean
`createdFromId` | string
`copyCount` | number
`lastRun` | [LastRunSummary](LastRunSummary.md)
`pendingApprovalCount` | number
`scheduleCadence` | [ScheduleCadence](ScheduleCadence.md)
`scheduleStartAt` | Date
`scheduleTimezone` | string
`workflowDefinitionId` | string
`triggeredBy` | [UserInfo](UserInfo.md)
`executionState` | [WorkflowExecutionState](WorkflowExecutionState.md)
`startedAt` | Date
`completedAt` | Date
`runSnapshot` | [WorkflowRunSnapshot](WorkflowRunSnapshot.md)
`error` | string
`failureCode` | [RunFailureCode](RunFailureCode.md)
`autoStart` | boolean
`autoStartUserMessage` | string
`publishPathPartId` | string
`autoPublishWarning` | [PublishFailureCode](PublishFailureCode.md)
`inputs` | [RunFolder](RunFolder.md)
`outputs` | [RunFolder](RunFolder.md)
`outputsDigest` | string
`discussions` | [RunFolderRef](RunFolderRef.md)
`excludedCommonFiles` | [Array&lt;ExcludedCommonFile&gt;](ExcludedCommonFile.md)
`runThreadId` | string
`engine` | [DataSourceEngine](DataSourceEngine.md)
`sourceType` | [SourceType](SourceType.md)
`connectionSummary` | [ConnectionSummary](ConnectionSummary.md)
`sourceConfig` | [SourceConfigSummary](SourceConfigSummary.md)
`emailConfig` | [EmailConfigSummary](EmailConfigSummary.md)
`mailboxAddress` | string
`mailCredential` | [MailCredentialOption](MailCredentialOption.md)
`emailProgress` | [EmailSyncProgress](EmailSyncProgress.md)
`syncStatus` | [ConnectorSyncStatus](ConnectorSyncStatus.md)
`syncCron` | string
`lastSyncError` | string
`dataSourceId` | string
`schemaName` | string
`isDefault` | boolean
`tables` | [Array&lt;DataSourceTableResponse&gt;](DataSourceTableResponse.md)
`dataSourceSchemaId` | string
`tableName` | string
`columnConfig` | Array&lt;{ [key: string]: any; }&gt;
`baseUrl` | string
`networkClass` | [NetworkClass](NetworkClass.md)
`verifyTls` | boolean
`apiDocs` | string
`disclaimerAcceptedAt` | Date
`disclaimerAcceptedBy` | string
`skillMd` | string
`filePaths` | Array&lt;string&gt;
`files` | [Array&lt;SkillFile&gt;](SkillFile.md)
`fileDocuments` | [Array&lt;SkillFileDocument&gt;](SkillFileDocument.md)
`hasUnpublishedChanges` | boolean
`sourceConversationId` | string
`title` | string
`messageCount` | number
`participants` | Array&lt;string&gt;
`hasAttachments` | boolean
`attachmentNames` | Array&lt;string&gt;
`attachmentCount` | number
`lastMessageAt` | Date
`lastMessage` | [EmailThreadLastMessage](EmailThreadLastMessage.md)
`externalMessageId` | string
`externalSourceFolder` | string
`preview` | string
`sentAt` | Date
`sender` | string
`recipients` | Array&lt;string&gt;
`ccRecipients` | Array&lt;string&gt;
`bccRecipients` | Array&lt;string&gt;
`receivedAt` | Date
`ingestionState` | [MailIngestionState](MailIngestionState.md)
`attachments` | [Array&lt;EmailAttachmentV2Response&gt;](EmailAttachmentV2Response.md)

## Example

```typescript
import type { FolderResponseOrDocumentResponseOrWorkflowDefinitionResponseOrWorkflowRunResponseOrDataSourceResponseOrDataSourceSchemaR } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "partType": null,
  "id": null,
  "pathPartId": null,
  "name": null,
  "parentPathPartId": null,
  "materializedPath": null,
  "systemManaged": null,
  "approvalState": null,
  "excludeFromQdrant": null,
  "tenantId": null,
  "owner": null,
  "createdAt": null,
  "updatedAt": null,
  "tags": null,
  "pinnedAt": null,
  "permissions": null,
  "documentType": null,
  "documentOrigin": null,
  "activeVersionId": null,
  "activeVersion": null,
  "checkout": null,
  "publishedFrom": null,
  "publishedTo": null,
  "approval": null,
  "description": null,
  "maxRunDurationSeconds": null,
  "instructionPathPartId": null,
  "isActive": null,
  "approvalRequired": null,
  "isTemplate": null,
  "selectedSkillIds": null,
  "commonFilePathPartIds": null,
  "defaultPublishPathPartId": null,
  "autoPublish": null,
  "createdFromId": null,
  "copyCount": null,
  "lastRun": null,
  "pendingApprovalCount": null,
  "scheduleCadence": null,
  "scheduleStartAt": null,
  "scheduleTimezone": null,
  "workflowDefinitionId": null,
  "triggeredBy": null,
  "executionState": null,
  "startedAt": null,
  "completedAt": null,
  "runSnapshot": null,
  "error": null,
  "failureCode": null,
  "autoStart": null,
  "autoStartUserMessage": null,
  "publishPathPartId": null,
  "autoPublishWarning": null,
  "inputs": null,
  "outputs": null,
  "outputsDigest": null,
  "discussions": null,
  "excludedCommonFiles": null,
  "runThreadId": null,
  "engine": null,
  "sourceType": null,
  "connectionSummary": null,
  "sourceConfig": null,
  "emailConfig": null,
  "mailboxAddress": null,
  "mailCredential": null,
  "emailProgress": null,
  "syncStatus": null,
  "syncCron": null,
  "lastSyncError": null,
  "dataSourceId": null,
  "schemaName": null,
  "isDefault": null,
  "tables": null,
  "dataSourceSchemaId": null,
  "tableName": null,
  "columnConfig": null,
  "baseUrl": null,
  "networkClass": null,
  "verifyTls": null,
  "apiDocs": null,
  "disclaimerAcceptedAt": null,
  "disclaimerAcceptedBy": null,
  "skillMd": null,
  "filePaths": null,
  "files": null,
  "fileDocuments": null,
  "hasUnpublishedChanges": null,
  "sourceConversationId": null,
  "title": null,
  "messageCount": null,
  "participants": null,
  "hasAttachments": null,
  "attachmentNames": null,
  "attachmentCount": null,
  "lastMessageAt": null,
  "lastMessage": null,
  "externalMessageId": null,
  "externalSourceFolder": null,
  "preview": null,
  "sentAt": null,
  "sender": null,
  "recipients": null,
  "ccRecipients": null,
  "bccRecipients": null,
  "receivedAt": null,
  "ingestionState": null,
  "attachments": null,
} satisfies FolderResponseOrDocumentResponseOrWorkflowDefinitionResponseOrWorkflowRunResponseOrDataSourceResponseOrDataSourceSchemaR

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FolderResponseOrDocumentResponseOrWorkflowDefinitionResponseOrWorkflowRunResponseOrDataSourceResponseOrDataSourceSchemaR
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


