# ksapi.EmailMessagesV2Api

All URIs are relative to *http://localhost:8000*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_email_message_v2**](EmailMessagesV2Api.md#create_email_message_v2) | **POST** /v1/email-messages-v2 | Create Email Message V2 Handler
[**delete_email_message_v2**](EmailMessagesV2Api.md#delete_email_message_v2) | **DELETE** /v1/email-messages-v2/{message_id} | Delete Email Message V2 Handler
[**get_email_message_v2**](EmailMessagesV2Api.md#get_email_message_v2) | **GET** /v1/email-messages-v2/{message_id} | Get Email Message V2 Handler
[**ingest_email_message_v2**](EmailMessagesV2Api.md#ingest_email_message_v2) | **POST** /v1/email-messages-v2/ingest | Store one uploaded .msg/.eml as a mail
[**list_email_messages_v2**](EmailMessagesV2Api.md#list_email_messages_v2) | **GET** /v1/email-messages-v2 | List Email Messages V2 Handler


# **create_email_message_v2**
> CreateEmailMessageV2Response create_email_message_v2(parent_path_part_id, external_message_id, sent_at, title, sender, external_source_folder=external_source_folder, received_at=received_at, recipients=recipients, cc_recipients=cc_recipients, bcc_recipients=bcc_recipients, content=content, attachments=attachments)

**Synchronous variant:** `create_email_message_v2_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Create Email Message V2 Handler

Store one mail under a folder or thread the caller can write to.

A person's mail under an approved folder, or below one, returns 409
``sealed``; a mailbox sync still files its mail there.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.create_email_message_v2_response import CreateEmailMessageV2Response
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
    api_instance = ksapi.EmailMessagesV2Api(api_client)
    parent_path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 
    external_message_id = 'external_message_id_example' # str | The id the source gives this message — Graph's immutable id, Gmail's message id — or the rfc822 Message-ID. Not enforced unique: a source that reports the same mail twice gets two rows.
    sent_at = '2013-10-20T19:20:30+01:00' # datetime | When the source says the mail was sent
    title = 'title_example' # str | 
    sender = 'sender_example' # str | The From header as the source wrote it: ``\\\"张三 <zhang@example.cn>\\\"``. Not parsed, not validated.
    external_source_folder = 'external_source_folder_example' # str | The source folder this mail was read from, as the provider's well-known key, for callers that sync a mailbox folder by folder. (optional)
    received_at = '2013-10-20T19:20:30+01:00' # datetime | When the mailbox received it, when the source says something different from ``sent_at``. Import order and cursors use it. (optional)
    recipients = ['recipients_example'] # List[str] | Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. (optional)
    cc_recipients = ['cc_recipients_example'] # List[str] | Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. (optional)
    bcc_recipients = ['bcc_recipients_example'] # List[str] | Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. (optional)
    content = 'content_example' # str | The body; stored as this message's CHUNK child, not on the row. Omit it for a mail that has none — no chunk is written, and the detail response returns an empty string. (optional)
    attachments = None # List[bytes] | Files sent with the mail. Each becomes a Document under this message and is handed to the ingestion pipeline; the mail does not track what becomes of them, and a file that cannot be stored simply does not appear in ``attachments``. (optional)

    try:
        # Create Email Message V2 Handler
        api_response = await api_instance.create_email_message_v2(parent_path_part_id, external_message_id, sent_at, title, sender, external_source_folder=external_source_folder, received_at=received_at, recipients=recipients, cc_recipients=cc_recipients, bcc_recipients=bcc_recipients, content=content, attachments=attachments)
        print("The response of EmailMessagesV2Api->create_email_message_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMessagesV2Api->create_email_message_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **parent_path_part_id** | **UUID**|  | 
 **external_message_id** | **str**| The id the source gives this message — Graph&#39;s immutable id, Gmail&#39;s message id — or the rfc822 Message-ID. Not enforced unique: a source that reports the same mail twice gets two rows. | 
 **sent_at** | **datetime**| When the source says the mail was sent | 
 **title** | **str**|  | 
 **sender** | **str**| The From header as the source wrote it: &#x60;&#x60;\\\&quot;张三 &lt;zhang@example.cn&gt;\\\&quot;&#x60;&#x60;. Not parsed, not validated. | 
 **external_source_folder** | **str**| The source folder this mail was read from, as the provider&#39;s well-known key, for callers that sync a mailbox folder by folder. | [optional] 
 **received_at** | **datetime**| When the mailbox received it, when the source says something different from &#x60;&#x60;sent_at&#x60;&#x60;. Import order and cursors use it. | [optional] 
 **recipients** | [**List[str]**](str.md)| Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. | [optional] 
 **cc_recipients** | [**List[str]**](str.md)| Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. | [optional] 
 **bcc_recipients** | [**List[str]**](str.md)| Header values, stored verbatim. One entry may hold several comma-separated addresses, which is what a mail header looks like and what a generated SDK sends for an array form field. | [optional] 
 **content** | **str**| The body; stored as this message&#39;s CHUNK child, not on the row. Omit it for a mail that has none — no chunk is written, and the detail response returns an empty string. | [optional] 
 **attachments** | **List[bytes]**| Files sent with the mail. Each becomes a Document under this message and is handed to the ingestion pipeline; the mail does not track what becomes of them, and a file that cannot be stored simply does not appear in &#x60;&#x60;attachments&#x60;&#x60;. | [optional] 

### Return type

[**CreateEmailMessageV2Response**](CreateEmailMessageV2Response.md)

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

# **delete_email_message_v2**
> delete_email_message_v2(message_id)

**Synchronous variant:** `delete_email_message_v2_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Delete Email Message V2 Handler

Move a mail and its attachments to trash.

A person's mail under an approved folder, or below one, returns 409
``sealed``; the mailbox sync's own removals do not come through here.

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
    api_instance = ksapi.EmailMessagesV2Api(api_client)
    message_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Delete Email Message V2 Handler
        await api_instance.delete_email_message_v2(message_id)
    except Exception as e:
        print("Exception when calling EmailMessagesV2Api->delete_email_message_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **message_id** | **UUID**|  | 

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

# **get_email_message_v2**
> EmailMessageV2DetailResponse get_email_message_v2(message_id)

**Synchronous variant:** `get_email_message_v2_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Get Email Message V2 Handler

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.email_message_v2_detail_response import EmailMessageV2DetailResponse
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
    api_instance = ksapi.EmailMessagesV2Api(api_client)
    message_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Get Email Message V2 Handler
        api_response = await api_instance.get_email_message_v2(message_id)
        print("The response of EmailMessagesV2Api->get_email_message_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMessagesV2Api->get_email_message_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **message_id** | **UUID**|  | 

### Return type

[**EmailMessageV2DetailResponse**](EmailMessageV2DetailResponse.md)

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

# **ingest_email_message_v2**
> CreateEmailMessageV2Response ingest_email_message_v2(file, parent_path_part_id)

**Synchronous variant:** `ingest_email_message_v2_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

Store one uploaded .msg/.eml as a mail

Parse one mail file and store it, through the same path as a posted one.

The file is read into memory — one mail is bounded by ``MAX_UPLOAD_BYTES`` —
and a file the parser cannot read is refused here rather than stored as an
attachment under some other mail. Under an approved folder, or below one,
returns 409 ``sealed``.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.create_email_message_v2_response import CreateEmailMessageV2Response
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
    api_instance = ksapi.EmailMessagesV2Api(api_client)
    file = None # bytes | A .msg or .eml mail file
    parent_path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Parent folder or thread path part id

    try:
        # Store one uploaded .msg/.eml as a mail
        api_response = await api_instance.ingest_email_message_v2(file, parent_path_part_id)
        print("The response of EmailMessagesV2Api->ingest_email_message_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMessagesV2Api->ingest_email_message_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file** | **bytes**| A .msg or .eml mail file | 
 **parent_path_part_id** | **UUID**| Parent folder or thread path part id | 

### Return type

[**CreateEmailMessageV2Response**](CreateEmailMessageV2Response.md)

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

# **list_email_messages_v2**
> PaginatedResponseEmailMessageV2Response list_email_messages_v2(parent_path_part_id=parent_path_part_id, ancestor_path_part_id=ancestor_path_part_id, sort_by=sort_by, search=search, sender=sender, recipients=recipients, cc_recipients=cc_recipients, bcc_recipients=bcc_recipients, sent_after=sent_after, sent_before=sent_before, received_after=received_after, received_before=received_before, include_attachments=include_attachments, limit=limit, offset=offset, sort_dir=sort_dir)

**Synchronous variant:** `list_email_messages_v2_sync(...)` — same parameters and return type, but blocks until completion instead of requiring `await`.

List Email Messages V2 Handler

List mail under one node, or anywhere under one subtree, newest first.

### Example

* Api Key Authentication (cookieAuth):
* Bearer Authentication (bearerAuth):

```python
import ksapi
from ksapi.models.email_message_v2_order import EmailMessageV2Order
from ksapi.models.paginated_response_email_message_v2_response import PaginatedResponseEmailMessageV2Response
from ksapi.models.sort_direction import SortDirection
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
    api_instance = ksapi.EmailMessagesV2Api(api_client)
    parent_path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Node whose direct messages are listed. Exactly one of this and ``ancestor_path_part_id``. (optional)
    ancestor_path_part_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | List every message anywhere under this node instead — a mailbox connector, to search one mailbox. (optional)
    sort_by = ksapi.EmailMessageV2Order() # EmailMessageV2Order |  (optional)
    search = 'search_example' # str | Title substring (optional)
    sender = 'sender_example' # str | Substring of the From header, which is stored verbatim — match on the display name or on the address. (optional)
    recipients = ['recipients_example'] # List[str] | Substring matches on the To headers; any may match (optional)
    cc_recipients = ['cc_recipients_example'] # List[str] | Substring matches on the Cc headers; any may match (optional)
    bcc_recipients = ['bcc_recipients_example'] # List[str] | Substring matches on the Bcc headers; any may match (optional)
    sent_after = '2013-10-20T19:20:30+01:00' # datetime | Sent at or after this instant (the mail's own clock) (optional)
    sent_before = '2013-10-20T19:20:30+01:00' # datetime | Sent strictly before this instant (optional)
    received_after = '2013-10-20T19:20:30+01:00' # datetime | Received at or after this instant. Mails with no received time drop out, the way a range over a null column does. (optional)
    received_before = '2013-10-20T19:20:30+01:00' # datetime | Received strictly before this instant (optional)
    include_attachments = False # bool | Return each mail's files in ``attachments``. Off by default; the paperclip is whether the returned list is empty. (optional) (default to False)
    limit = 20 # int | Number of items per page (optional) (default to 20)
    offset = 0 # int | Number of items to skip (optional) (default to 0)
    sort_dir = ksapi.SortDirection() # SortDirection | Sort direction (ASC or DESC); overrides the field's natural default. Every sort field supports both directions. (optional)

    try:
        # List Email Messages V2 Handler
        api_response = await api_instance.list_email_messages_v2(parent_path_part_id=parent_path_part_id, ancestor_path_part_id=ancestor_path_part_id, sort_by=sort_by, search=search, sender=sender, recipients=recipients, cc_recipients=cc_recipients, bcc_recipients=bcc_recipients, sent_after=sent_after, sent_before=sent_before, received_after=received_after, received_before=received_before, include_attachments=include_attachments, limit=limit, offset=offset, sort_dir=sort_dir)
        print("The response of EmailMessagesV2Api->list_email_messages_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EmailMessagesV2Api->list_email_messages_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **parent_path_part_id** | **UUID**| Node whose direct messages are listed. Exactly one of this and &#x60;&#x60;ancestor_path_part_id&#x60;&#x60;. | [optional] 
 **ancestor_path_part_id** | **UUID**| List every message anywhere under this node instead — a mailbox connector, to search one mailbox. | [optional] 
 **sort_by** | [**EmailMessageV2Order**](.md)|  | [optional] 
 **search** | **str**| Title substring | [optional] 
 **sender** | **str**| Substring of the From header, which is stored verbatim — match on the display name or on the address. | [optional] 
 **recipients** | [**List[str]**](str.md)| Substring matches on the To headers; any may match | [optional] 
 **cc_recipients** | [**List[str]**](str.md)| Substring matches on the Cc headers; any may match | [optional] 
 **bcc_recipients** | [**List[str]**](str.md)| Substring matches on the Bcc headers; any may match | [optional] 
 **sent_after** | **datetime**| Sent at or after this instant (the mail&#39;s own clock) | [optional] 
 **sent_before** | **datetime**| Sent strictly before this instant | [optional] 
 **received_after** | **datetime**| Received at or after this instant. Mails with no received time drop out, the way a range over a null column does. | [optional] 
 **received_before** | **datetime**| Received strictly before this instant | [optional] 
 **include_attachments** | **bool**| Return each mail&#39;s files in &#x60;&#x60;attachments&#x60;&#x60;. Off by default; the paperclip is whether the returned list is empty. | [optional] [default to False]
 **limit** | **int**| Number of items per page | [optional] [default to 20]
 **offset** | **int**| Number of items to skip | [optional] [default to 0]
 **sort_dir** | [**SortDirection**](.md)| Sort direction (ASC or DESC); overrides the field&#39;s natural default. Every sort field supports both directions. | [optional] 

### Return type

[**PaginatedResponseEmailMessageV2Response**](PaginatedResponseEmailMessageV2Response.md)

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

