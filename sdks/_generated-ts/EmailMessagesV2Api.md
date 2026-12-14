# EmailMessagesV2Api

All URIs are relative to *http://localhost:8000*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createEmailMessageV2**](EmailMessagesV2Api.md#createemailmessagev2) | **POST** /v1/email-messages-v2 | Create Email Message V2 Handler |
| [**deleteEmailMessageV2**](EmailMessagesV2Api.md#deleteemailmessagev2) | **DELETE** /v1/email-messages-v2/{message_id} | Delete Email Message V2 Handler |
| [**getEmailMessageV2**](EmailMessagesV2Api.md#getemailmessagev2) | **GET** /v1/email-messages-v2/{message_id} | Get Email Message V2 Handler |
| [**ingestEmailMessageV2**](EmailMessagesV2Api.md#ingestemailmessagev2) | **POST** /v1/email-messages-v2/ingest | Store one uploaded .msg/.eml as a mail |
| [**listEmailMessagesV2**](EmailMessagesV2Api.md#listemailmessagesv2) | **GET** /v1/email-messages-v2 | List Email Messages V2 Handler |



## createEmailMessageV2

> CreateEmailMessageV2Response createEmailMessageV2(parentPathPartId, externalMessageId, sentAt, title, sender, externalSourceFolder, receivedAt, recipients, ccRecipients, bccRecipients, content, attachments)

Create Email Message V2 Handler

Store one mail under a folder or thread the caller can write to.  A person\&#39;s mail under an approved folder, or below one, returns 409 &#x60;&#x60;sealed&#x60;&#x60;; a mailbox sync still files its mail there.

### Example

```ts
import {
  Configuration,
  EmailMessagesV2Api,
} from '@knowledge-stack/ksapi';
import type { CreateEmailMessageV2Request } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new EmailMessagesV2Api(config);

  const body = {
    // string
    parentPathPartId: '38400000-8cf0-11bd-b23e-10b96e4ef00d',
    // string | The id the source gives this message — Graph\\\'s immutable id, Gmail\\\'s message id — or the rfc822 Message-ID. Not enforced unique: a source that reports the same mail twice gets two rows.
    externalMessageId: 'externalMessageId_example',
    // Date | When the source says the mail was sent
    sentAt: 2013-10-20T19:20:30+01:00,
    // string
    title: 'title_example',
    // string | The From header as the source wrote it: ``\\\"张三 <zhang@example.cn>\\\"``. Not parsed, not validated.
    sender: 'sender_example',
    // string | The source folder this mail was read from, as the provider\\\'s well-known key, for callers that sync a mailbox folder by folder. (optional)
    externalSourceFolder: 'externalSourceFolder_example',
    // Date | When the mailbox received it, when the source says something different from ``sent_at``. Import order and cursors use it. (optional)
    receivedAt: 2013-10-20T19:20:30+01:00,
    // Array<string> | Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. (optional)
    recipients: ...,
    // Array<string> | Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. (optional)
    ccRecipients: ...,
    // Array<string> | Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. (optional)
    bccRecipients: ...,
    // string | The body; stored as this message\\\'s CHUNK child, not on the row. Omit it for a mail that has none — no chunk is written, and the detail response returns an empty string. (optional)
    content: 'content_example',
    // Array<Blob> | Files sent with the mail. Each becomes a Document under this message and is handed to the ingestion pipeline; the mail does not track what becomes of them, and a file that cannot be stored simply does not appear in ``attachments``. (optional)
    attachments: [new Blob(['example file content'], { type: 'application/octet-stream' })],
  } satisfies CreateEmailMessageV2Request;

  try {
    const data = await api.createEmailMessageV2(body);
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
| **parentPathPartId** | `string` |  | [Defaults to `undefined`] |
| **externalMessageId** | `string` | The id the source gives this message — Graph\\\&#39;s immutable id, Gmail\\\&#39;s message id — or the rfc822 Message-ID. Not enforced unique: a source that reports the same mail twice gets two rows. | [Defaults to `undefined`] |
| **sentAt** | `Date` | When the source says the mail was sent | [Defaults to `undefined`] |
| **title** | `string` |  | [Defaults to `undefined`] |
| **sender** | `string` | The From header as the source wrote it: &#x60;&#x60;\\\&quot;张三 &lt;zhang@example.cn&gt;\\\&quot;&#x60;&#x60;. Not parsed, not validated. | [Defaults to `undefined`] |
| **externalSourceFolder** | `string` | The source folder this mail was read from, as the provider\\\&#39;s well-known key, for callers that sync a mailbox folder by folder. | [Optional] [Defaults to `undefined`] |
| **receivedAt** | `Date` | When the mailbox received it, when the source says something different from &#x60;&#x60;sent_at&#x60;&#x60;. Import order and cursors use it. | [Optional] [Defaults to `undefined`] |
| **recipients** | `Array<string>` | Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. | [Optional] |
| **ccRecipients** | `Array<string>` | Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. | [Optional] |
| **bccRecipients** | `Array<string>` | Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. | [Optional] |
| **content** | `string` | The body; stored as this message\\\&#39;s CHUNK child, not on the row. Omit it for a mail that has none — no chunk is written, and the detail response returns an empty string. | [Optional] [Defaults to `undefined`] |
| **attachments** | `Array<Blob>` | Files sent with the mail. Each becomes a Document under this message and is handed to the ingestion pipeline; the mail does not track what becomes of them, and a file that cannot be stored simply does not appear in &#x60;&#x60;attachments&#x60;&#x60;. | [Optional] |

### Return type

[**CreateEmailMessageV2Response**](CreateEmailMessageV2Response.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteEmailMessageV2

> deleteEmailMessageV2(messageId)

Delete Email Message V2 Handler

Move a mail and its attachments to trash.  A person\&#39;s mail under an approved folder, or below one, returns 409 &#x60;&#x60;sealed&#x60;&#x60;; the mailbox sync\&#39;s own removals do not come through here.

### Example

```ts
import {
  Configuration,
  EmailMessagesV2Api,
} from '@knowledge-stack/ksapi';
import type { DeleteEmailMessageV2Request } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new EmailMessagesV2Api(config);

  const body = {
    // string
    messageId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteEmailMessageV2Request;

  try {
    const data = await api.deleteEmailMessageV2(body);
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
| **messageId** | `string` |  | [Defaults to `undefined`] |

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


## getEmailMessageV2

> EmailMessageV2DetailResponse getEmailMessageV2(messageId)

Get Email Message V2 Handler

### Example

```ts
import {
  Configuration,
  EmailMessagesV2Api,
} from '@knowledge-stack/ksapi';
import type { GetEmailMessageV2Request } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new EmailMessagesV2Api(config);

  const body = {
    // string
    messageId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetEmailMessageV2Request;

  try {
    const data = await api.getEmailMessageV2(body);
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
| **messageId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**EmailMessageV2DetailResponse**](EmailMessageV2DetailResponse.md)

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


## ingestEmailMessageV2

> CreateEmailMessageV2Response ingestEmailMessageV2(file, parentPathPartId)

Store one uploaded .msg/.eml as a mail

Parse one mail file and store it, through the same path as a posted one.  The file is read into memory — one mail is bounded by &#x60;&#x60;MAX_UPLOAD_BYTES&#x60;&#x60; — and a file the parser cannot read is refused here rather than stored as an attachment under some other mail. Under an approved folder, or below one, returns 409 &#x60;&#x60;sealed&#x60;&#x60;.

### Example

```ts
import {
  Configuration,
  EmailMessagesV2Api,
} from '@knowledge-stack/ksapi';
import type { IngestEmailMessageV2Request } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new EmailMessagesV2Api(config);

  const body = {
    // Blob | A .msg or .eml mail file
    file: BINARY_DATA_HERE,
    // string | Parent folder or thread path part id
    parentPathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies IngestEmailMessageV2Request;

  try {
    const data = await api.ingestEmailMessageV2(body);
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
| **file** | `Blob` | A .msg or .eml mail file | [Defaults to `undefined`] |
| **parentPathPartId** | `string` | Parent folder or thread path part id | [Defaults to `undefined`] |

### Return type

[**CreateEmailMessageV2Response**](CreateEmailMessageV2Response.md)

### Authorization

[cookieAuth](../README.md#cookieAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **0** | Error response. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listEmailMessagesV2

> PaginatedResponseEmailMessageV2Response listEmailMessagesV2(parentPathPartId, ancestorPathPartId, sortBy, search, sender, recipients, ccRecipients, bccRecipients, sentAfter, sentBefore, receivedAfter, receivedBefore, includeAttachments, limit, offset, sortDir)

List Email Messages V2 Handler

List mail under one node, or anywhere under one subtree, newest first.

### Example

```ts
import {
  Configuration,
  EmailMessagesV2Api,
} from '@knowledge-stack/ksapi';
import type { ListEmailMessagesV2Request } from '@knowledge-stack/ksapi';

async function example() {
  console.log("🚀 Testing @knowledge-stack/ksapi SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: cookieAuth
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new EmailMessagesV2Api(config);

  const body = {
    // string | Node whose direct messages are listed. Exactly one of this and ``ancestor_path_part_id``. (optional)
    parentPathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | List every message anywhere under this node instead — a mailbox connector, to search one mailbox. (optional)
    ancestorPathPartId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // EmailMessageV2Order (optional)
    sortBy: ...,
    // string | Title substring (optional)
    search: search_example,
    // string | Substring of the From header, which is stored verbatim — match on the display name or on the address. (optional)
    sender: sender_example,
    // Array<string> | Substring matches on the To headers; any may match (optional)
    recipients: ...,
    // Array<string> | Substring matches on the Cc headers; any may match (optional)
    ccRecipients: ...,
    // Array<string> | Substring matches on the Bcc headers; any may match (optional)
    bccRecipients: ...,
    // Date | Sent at or after this instant (the mail\'s own clock) (optional)
    sentAfter: 2013-10-20T19:20:30+01:00,
    // Date | Sent strictly before this instant (optional)
    sentBefore: 2013-10-20T19:20:30+01:00,
    // Date | Received at or after this instant. Mails with no received time drop out, the way a range over a null column does. (optional)
    receivedAfter: 2013-10-20T19:20:30+01:00,
    // Date | Received strictly before this instant (optional)
    receivedBefore: 2013-10-20T19:20:30+01:00,
    // boolean | Return each mail\'s files in ``attachments``. Off by default; the paperclip is whether the returned list is empty. (optional)
    includeAttachments: true,
    // number | Number of items per page (optional)
    limit: 56,
    // number | Number of items to skip (optional)
    offset: 56,
    // SortDirection | Sort direction (ASC or DESC); overrides the field\'s natural default. Every sort field supports both directions. (optional)
    sortDir: ...,
  } satisfies ListEmailMessagesV2Request;

  try {
    const data = await api.listEmailMessagesV2(body);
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
| **parentPathPartId** | `string` | Node whose direct messages are listed. Exactly one of this and &#x60;&#x60;ancestor_path_part_id&#x60;&#x60;. | [Optional] [Defaults to `undefined`] |
| **ancestorPathPartId** | `string` | List every message anywhere under this node instead — a mailbox connector, to search one mailbox. | [Optional] [Defaults to `undefined`] |
| **sortBy** | `EmailMessageV2Order` |  | [Optional] [Defaults to `undefined`] [Enum: SENT_AT, RECEIVED_AT, TITLE] |
| **search** | `string` | Title substring | [Optional] [Defaults to `undefined`] |
| **sender** | `string` | Substring of the From header, which is stored verbatim — match on the display name or on the address. | [Optional] [Defaults to `undefined`] |
| **recipients** | `Array<string>` | Substring matches on the To headers; any may match | [Optional] |
| **ccRecipients** | `Array<string>` | Substring matches on the Cc headers; any may match | [Optional] |
| **bccRecipients** | `Array<string>` | Substring matches on the Bcc headers; any may match | [Optional] |
| **sentAfter** | `Date` | Sent at or after this instant (the mail\&#39;s own clock) | [Optional] [Defaults to `undefined`] |
| **sentBefore** | `Date` | Sent strictly before this instant | [Optional] [Defaults to `undefined`] |
| **receivedAfter** | `Date` | Received at or after this instant. Mails with no received time drop out, the way a range over a null column does. | [Optional] [Defaults to `undefined`] |
| **receivedBefore** | `Date` | Received strictly before this instant | [Optional] [Defaults to `undefined`] |
| **includeAttachments** | `boolean` | Return each mail\&#39;s files in &#x60;&#x60;attachments&#x60;&#x60;. Off by default; the paperclip is whether the returned list is empty. | [Optional] [Defaults to `false`] |
| **limit** | `number` | Number of items per page | [Optional] [Defaults to `20`] |
| **offset** | `number` | Number of items to skip | [Optional] [Defaults to `0`] |
| **sortDir** | `SortDirection` | Sort direction (ASC or DESC); overrides the field\&#39;s natural default. Every sort field supports both directions. | [Optional] [Defaults to `undefined`] [Enum: ASC, DESC] |

### Return type

[**PaginatedResponseEmailMessageV2Response**](PaginatedResponseEmailMessageV2Response.md)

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

