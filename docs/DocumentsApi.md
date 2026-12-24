# invoicepdfs.DocumentsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**archive_document**](DocumentsApi.md#archive_document) | **POST** /api/v1/documents/{document_id}/archive | Archive Document
[**calculate_document**](DocumentsApi.md#calculate_document) | **POST** /api/v1/documents/calculate | Calculate Document
[**create_document**](DocumentsApi.md#create_document) | **POST** /api/v1/documents | Create Document
[**create_document_render**](DocumentsApi.md#create_document_render) | **POST** /api/v1/documents/{document_id}/renders | Create Document Render
[**delete_document**](DocumentsApi.md#delete_document) | **DELETE** /api/v1/documents/{document_id} | Delete Document
[**duplicate_document**](DocumentsApi.md#duplicate_document) | **POST** /api/v1/documents/{document_id}/duplicate | Duplicate Document
[**finalize_document**](DocumentsApi.md#finalize_document) | **POST** /api/v1/documents/{document_id}/finalize | Finalize Document
[**get_document**](DocumentsApi.md#get_document) | **GET** /api/v1/documents/{document_id} | Get Document
[**issue_document**](DocumentsApi.md#issue_document) | **POST** /api/v1/documents/{document_id}/issue | Issue Document
[**list_document_deliveries**](DocumentsApi.md#list_document_deliveries) | **GET** /api/v1/documents/{document_id}/deliveries | List Document Deliveries
[**list_documents**](DocumentsApi.md#list_documents) | **GET** /api/v1/documents | List Documents
[**mark_paid**](DocumentsApi.md#mark_paid) | **POST** /api/v1/documents/{document_id}/mark-paid | Mark Paid
[**mark_sent**](DocumentsApi.md#mark_sent) | **POST** /api/v1/documents/{document_id}/mark-sent | Mark Sent
[**mark_unpaid**](DocumentsApi.md#mark_unpaid) | **POST** /api/v1/documents/{document_id}/mark-unpaid | Mark Unpaid
[**render_document**](DocumentsApi.md#render_document) | **POST** /api/v1/documents/render | Render Document
[**restore_document**](DocumentsApi.md#restore_document) | **POST** /api/v1/documents/{document_id}/restore | Restore Document
[**send_document**](DocumentsApi.md#send_document) | **POST** /api/v1/documents/{document_id}/send | Send Document
[**update_document**](DocumentsApi.md#update_document) | **PATCH** /api/v1/documents/{document_id} | Update Document
[**validate_document**](DocumentsApi.md#validate_document) | **POST** /api/v1/documents/validate | Validate Document
[**void_document**](DocumentsApi.md#void_document) | **POST** /api/v1/documents/{document_id}/void | Void Document


# **archive_document**
> DocumentResponse archive_document(document_id)

Archive Document

Move a document out of the active list.  Archiving hides a document from the default listing without destroying it; `restore_document` brings it back. Drafts are deleted rather than archived.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_response import DocumentResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.

    try:
        # Archive Document
        api_response = api_instance.archive_document(document_id)
        print("The response of DocumentsApi->archive_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->archive_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **calculate_document**
> DocumentCalculateResponse calculate_document(document_calculate_request)

Calculate Document

Compute a document's totals without saving or rendering it.  Use it to show or check a figure before committing to a document — a checkout total, or a sanity check of tax and discounts. It costs no render and creates no document. Like every API call, the request and response are kept in your account's API log. Takes the same body as `render_document`, minus the template and output options.  Returns `data.calculation`: `subtotal`, `discount_total`, `document_discount_total`, `tax_total`, `shipping_total` and `total`, each with its currency — the same figures a render prints. Invalid input is a 422 naming the field.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_calculate_request import DocumentCalculateRequest
from invoicepdfs.models.document_calculate_response import DocumentCalculateResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_calculate_request = invoicepdfs.DocumentCalculateRequest() # DocumentCalculateRequest | 

    try:
        # Calculate Document
        api_response = api_instance.calculate_document(document_calculate_request)
        print("The response of DocumentsApi->calculate_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->calculate_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_calculate_request** | [**DocumentCalculateRequest**](DocumentCalculateRequest.md)|  | 

### Return type

[**DocumentCalculateResponse**](DocumentCalculateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_document**
> DocumentResponse create_document(document_create_request, idempotency_key=idempotency_key)

Create Document

Create a stored document — an invoice, quote, credit note or other type — as a `draft`.  Use it when the document should live here: be numbered, finalized, sent, marked paid and listed later. It needs a `business_profile_id` (the seller) and a `customer_id` (the buyer), so create those first. To get a PDF for a document you keep yourself, `render_document` needs neither. To copy an existing document, use `duplicate_document`.  Required: `issue_date`, `currency`, `business_profile_id`, `customer_id` and `line_items`. Leave `number` out and the next number from your numbering sequence for the type is assigned (`INV-0001`, then `INV-0002`…), and returned on the document; send one only to use your own, and a `number` already used is a 409. Send prices and quantities only — the totals are computed here and stored, so the figures read back later are the ones issued. An unknown profile or customer is a 404. Nothing is rendered: once it is final, finalize it with `finalize_document` and render with `create_document_render`. Send an `Idempotency-Key` to make a retry safe.  Returns `data`, the stored document with its `id` and computed `totals`.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_create_request import DocumentCreateRequest
from invoicepdfs.models.document_response import DocumentResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_create_request = invoicepdfs.DocumentCreateRequest() # DocumentCreateRequest | 
    idempotency_key = 'idempotency_key_example' # str | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional)

    try:
        # Create Document
        api_response = api_instance.create_document(document_create_request, idempotency_key=idempotency_key)
        print("The response of DocumentsApi->create_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->create_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_create_request** | [**DocumentCreateRequest**](DocumentCreateRequest.md)|  | 
 **idempotency_key** | **str**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] 

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_document_render**
> RenderResponse create_document_render(document_id, document_render_options, idempotency_key=idempotency_key)

Create Document Render

Render a stored document to a PDF, and return a link to download it.  Use it for a document that lives here (created with `create_document`); to render one you hold yourself, without saving it here, use `render_document`. A render is also what `send_document` attaches. Each call produces a new PDF and counts one render against the monthly quota; at the limit it is refused with 429 `quota_exceeded`. `format: facturx_pdf` makes a Factur-X / ZUGFeRD invoice, which must pass the e-invoicing rules first.  Returns `data`, the render: its `id`, `status`, `download_url` — signed, so it needs no API key — and `expires_at`, after which the link stops working (`expires_in`, default one hour). An unknown document id is a 404.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_render_options import DocumentRenderOptions
from invoicepdfs.models.render_response import RenderResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.
    document_render_options = invoicepdfs.DocumentRenderOptions() # DocumentRenderOptions | 
    idempotency_key = 'idempotency_key_example' # str | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional)

    try:
        # Create Document Render
        api_response = api_instance.create_document_render(document_id, document_render_options, idempotency_key=idempotency_key)
        print("The response of DocumentsApi->create_document_render:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->create_document_render: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **document_render_options** | [**DocumentRenderOptions**](DocumentRenderOptions.md)|  | 
 **idempotency_key** | **str**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] 

### Return type

[**RenderResponse**](RenderResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_document**
> SimpleBoolResponse delete_document(document_id)

Delete Document

Permanently remove a `draft`.  `409` if anything still points at it — a render, a delivery or a payment — naming what does. Finalized documents are voided or archived, not deleted.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.simple_bool_response import SimpleBoolResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.

    try:
        # Delete Document
        api_response = api_instance.delete_document(document_id)
        print("The response of DocumentsApi->delete_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->delete_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**409** | The document is not a draft. Only drafts can be deleted. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **duplicate_document**
> DocumentResponse duplicate_document(document_id)

Duplicate Document

Copy a stored document into a new `draft`, and return the copy.  Use it to bill the same thing again, or to start from an existing document rather than typing it out. The original is not changed. The copy has its own `id`, the same type, parties, line items and currency, recalculated totals, and the next free number derived from the original's (`INV-001-COPY`, then `INV-001-COPY-2`), so it never collides with the document it came from. Edit it with `update_document` before finalizing. Any status can be copied.  Returns `data`, the new draft document. An unknown id is a 404.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_response import DocumentResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.

    try:
        # Duplicate Document
        api_response = api_instance.duplicate_document(document_id)
        print("The response of DocumentsApi->duplicate_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->duplicate_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **finalize_document**
> DocumentResponse finalize_document(document_id)

Finalize Document

Issue a `draft`: fix its number and totals.  From here the document is a record. It can be sent, marked paid, voided or archived, but not edited — `update_document` returns `409` afterwards.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_response import DocumentResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.

    try:
        # Finalize Document
        api_response = api_instance.finalize_document(document_id)
        print("The response of DocumentsApi->finalize_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->finalize_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_document**
> DocumentResponse get_document(document_id)

Get Document

Fetch one stored document by its id — its data, state and totals, not a PDF.  Use it to read a document's status or figures, or to check it before updating, finalizing or sending. To find an id, use `list_documents`; for the PDF, use `create_document_render`.  Returns `data`: the document's `document_type`, `number`, `status`, dates, `currency`, the `business_profile_id` and `customer_id` it uses, the full `data` it was created with (parties, line items, notes) and `totals`. The totals are the figures as stored — what was issued — and `totals_drift` is set only if today's calculation rules would give a different total. An id that does not exist, or belongs to another account, is a 404 `not_found`.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_response import DocumentResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.

    try:
        # Get Document
        api_response = api_instance.get_document(document_id)
        print("The response of DocumentsApi->get_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->get_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **issue_document**
> DocumentIssueResponse issue_document(document_id, document_issue_request, idempotency_key=idempotency_key)

Issue Document

Finalize, render and email a document in one call, and mark it sent once the email goes.  The one-step way to issue an invoice; the separate steps are `finalize_document`, `create_document_render`, `send_document` and `mark_sent`. Takes a `draft` or `finalized` document. `email` is required: pass the recipients (`to`, optional `cc`, `bcc`, `subject`, `message`) to email it, or `null` to finalize and render only. Recipients are not looked up from the customer. Emailing reaches a real person and cannot be recalled.  All of it happens or none of it does: if the render fails (a Factur-X that breaks the e-invoicing rules, say) the document stays as it was. A fresh PDF is rendered every time and counts one render against the monthly quota, and the email attaches exactly that PDF, followed by any files attached to the document (more than 20 MB of them is refused with 422). The email is queued and sent in the background, and the document is marked `sent` (firing `document.sent`) only once it has gone, so the answer shows it `finalized` and its last step `pending`. If the email fails for good, the document stays `finalized` and the delivery's `error_message` says why. Document types with no sent state (credit note, quote, receipt, purchase order, delivery note) are emailed but never marked sent; `steps` says what was done, what is pending and what was skipped.  Refused with 409 for a document already sent (use `send_document` to email it again), already emailed, paid, void or archived, one whose number is a copy's placeholder (`-COPY`), or one another request is issuing right now. Send an `Idempotency-Key` to retry safely: the same key replays the first answer rather than emailing twice.  Returns `data`: the `document` as it now stands, the `render` with its signed `download_url`, the queued `delivery` (or null), `emailed`, the `payee` the PDF tells the customer to pay, and `steps`. Read `payee` and the recipients back to whoever asked for this before relying on it.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_issue_request import DocumentIssueRequest
from invoicepdfs.models.document_issue_response import DocumentIssueResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.
    document_issue_request = invoicepdfs.DocumentIssueRequest() # DocumentIssueRequest | 
    idempotency_key = 'idempotency_key_example' # str | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional)

    try:
        # Issue Document
        api_response = api_instance.issue_document(document_id, document_issue_request, idempotency_key=idempotency_key)
        print("The response of DocumentsApi->issue_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->issue_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **document_issue_request** | [**DocumentIssueRequest**](DocumentIssueRequest.md)|  | 
 **idempotency_key** | **str**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] 

### Return type

[**DocumentIssueResponse**](DocumentIssueResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_document_deliveries**
> DeliveriesListResponse list_document_deliveries(document_id, limit=limit, cursor=cursor)

List Document Deliveries

Every email delivery attempted for this document.  One row per attempt, newest first, including the ones that failed — which is where to look when a customer says the invoice never arrived.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.deliveries_list_response import DeliveriesListResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.
    limit = 50 # int | How many items to return in this page. Fewer come back on the last page. (optional) (default to 50)
    cursor = 'cursor_example' # str | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional)

    try:
        # List Document Deliveries
        api_response = api_instance.list_document_deliveries(document_id, limit=limit, cursor=cursor)
        print("The response of DocumentsApi->list_document_deliveries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->list_document_deliveries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50]
 **cursor** | **str**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] 

### Return type

[**DeliveriesListResponse**](DeliveriesListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_documents**
> DocumentsListResponse list_documents(limit=limit, cursor=cursor, document_type=document_type, status=status)

List Documents

List the stored documents on this account, newest first.  Use it to find a document's `id`, or to answer questions like \"which invoices are unpaid\" by filtering on `status` (`draft`, `finalized`, `sent`, `paid`, `void`, `archived`) and `document_type`. Every status is included unless you filter. For one document whose id you know, use `get_document`.  Returns `data`, a page of full document records — the same shape `get_document` returns, totals included — and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.documents_list_response import DocumentsListResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    limit = 50 # int | How many items to return in this page. Fewer come back on the last page. (optional) (default to 50)
    cursor = 'cursor_example' # str | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional)
    document_type = 'document_type_example' # str | Only documents of this type: `invoice`, `credit_note`, `debit_note`, `quote`, `receipt`, `proforma`, `purchase_order` or `delivery_note`. (optional)
    status = 'status_example' # str | Only documents in this state: `draft`, `finalized`, `sent`, `paid`, `void` or `archived`. (optional)

    try:
        # List Documents
        api_response = api_instance.list_documents(limit=limit, cursor=cursor, document_type=document_type, status=status)
        print("The response of DocumentsApi->list_documents:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->list_documents: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50]
 **cursor** | **str**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] 
 **document_type** | **str**| Only documents of this type: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. | [optional] 
 **status** | **str**| Only documents in this state: &#x60;draft&#x60;, &#x60;finalized&#x60;, &#x60;sent&#x60;, &#x60;paid&#x60;, &#x60;void&#x60; or &#x60;archived&#x60;. | [optional] 

### Return type

[**DocumentsListResponse**](DocumentsListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **mark_paid**
> DocumentResponse mark_paid(document_id)

Mark Paid

Record that the document was paid in full.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_response import DocumentResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.

    try:
        # Mark Paid
        api_response = api_instance.mark_paid(document_id)
        print("The response of DocumentsApi->mark_paid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->mark_paid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **mark_sent**
> DocumentResponse mark_sent(document_id)

Mark Sent

Record that the document reached the customer.  **This does not send anything** — it only moves the status, for when the document was delivered by some means of your own. Use `send_document` to have us email it.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_response import DocumentResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.

    try:
        # Mark Sent
        api_response = api_instance.mark_sent(document_id)
        print("The response of DocumentsApi->mark_sent:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->mark_sent: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **mark_unpaid**
> DocumentResponse mark_unpaid(document_id)

Mark Unpaid

Undo `mark_paid`, returning the document to `sent`.  For a payment that was recorded in error or later reversed.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_response import DocumentResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.

    try:
        # Mark Unpaid
        api_response = api_instance.mark_unpaid(document_id)
        print("The response of DocumentsApi->mark_unpaid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->mark_unpaid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **render_document**
> RenderResponse render_document(document_render_request, idempotency_key=idempotency_key)

Render Document

Render a document supplied inline to a PDF, without saving the document.  Use it when you hold the document yourself: pass the whole document — seller, buyer, line items — in `data` and the design in `template`, with no customer, business profile or stored document needed. To render a document stored here, use `create_document_render`. `seller` and `buyer` keep their meaning on every type: a `purchase_order` is issued by its `buyer` and sent to its `seller`, the supplier. Each call counts one render against the monthly quota; at the limit it is refused with 429 `quota_exceeded`. Check a body first with `validate_document` or `calculate_document`, which cost nothing.  Returns JSON with the render's `id`, `status`, `download_url` — signed, so it needs no API key — and `expires_at`. Ask for the PDF bytes instead with `output.delivery: \"binary\"` or `Accept: application/pdf`. Invalid input is a 422 naming the field.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_render_request import DocumentRenderRequest
from invoicepdfs.models.render_response import RenderResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_render_request = invoicepdfs.DocumentRenderRequest() # DocumentRenderRequest | 
    idempotency_key = 'idempotency_key_example' # str | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional)

    try:
        # Render Document
        api_response = api_instance.render_document(document_render_request, idempotency_key=idempotency_key)
        print("The response of DocumentsApi->render_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->render_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_render_request** | [**DocumentRenderRequest**](DocumentRenderRequest.md)|  | 
 **idempotency_key** | **str**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] 

### Return type

[**RenderResponse**](RenderResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/pdf

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The rendered document. Returns the PDF itself instead when &#x60;output.delivery&#x60; is &#x60;binary&#x60; or the request sends &#x60;Accept: application/pdf&#x60;. |  -  |
**202** | Returned when &#x60;output.mode&#x60; is &#x60;async&#x60;: the render is queued and a worker will produce it. Follow it with &#x60;GET /renders/{render_id}&#x60;. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **restore_document**
> DocumentResponse restore_document(document_id)

Restore Document

Bring an archived document back to the status it was archived from.  A voided document comes back `void` and a paid one `paid`: archiving files a document away, it does not change what happened to it.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_response import DocumentResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.

    try:
        # Restore Document
        api_response = api_instance.restore_document(document_id)
        print("The response of DocumentsApi->restore_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->restore_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **send_document**
> DeliveryResponse send_document(document_id, delivery_send_request)

Send Document

Email a finalized document to its recipients, with its PDF attached.  Use it once a document is finalized. To finalize and send in one call, use `issue_document`. A `draft`, `void` or `archived` document is refused with 409. With `attach_pdf` true (the default) the final PDF is attached: the newest render made since the document was finalized, or, when there is none (only a draft preview, or no render at all), a fresh one made now, which counts one render against the monthly quota. A draft preview is never emailed. Send `attach_pdf: false` to email without a PDF. Files attached to the document (`create_document_attachment`) go with the email either way, after the PDF; more than 20 MB of them is refused with 422. Recipients are the `to` addresses you pass, not looked up from the customer. This emails a real person and cannot be recalled.  Returns 202 with `data`, the delivery in `queued`: the mail goes out in the background and is retried on a transient failure. Check the outcome later with `get_delivery`.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.delivery_response import DeliveryResponse
from invoicepdfs.models.delivery_send_request import DeliverySendRequest
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.
    delivery_send_request = invoicepdfs.DeliverySendRequest() # DeliverySendRequest | 

    try:
        # Send Document
        api_response = api_instance.send_document(document_id, delivery_send_request)
        print("The response of DocumentsApi->send_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->send_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **delivery_send_request** | [**DeliverySendRequest**](DeliverySendRequest.md)|  | 

### Return type

[**DeliveryResponse**](DeliveryResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_document**
> DocumentResponse update_document(document_id, document_patch_request)

Update Document

Change a stored document while it is still a `draft`.  Use it to fix a draft before finalizing it. A document that has moved past `draft` is a record of what was issued and is refused with 409: to correct an issued invoice, issue a credit note instead. Only the fields you send change — omit one to leave it alone, send `null` to clear it — and a list you send, such as `line_items`, replaces the stored list whole. Totals are recomputed from the result.  Returns `data`, the document as it now stands, with its new `totals`. An unknown id is a 404.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_patch_request import DocumentPatchRequest
from invoicepdfs.models.document_response import DocumentResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.
    document_patch_request = invoicepdfs.DocumentPatchRequest() # DocumentPatchRequest | 

    try:
        # Update Document
        api_response = api_instance.update_document(document_id, document_patch_request)
        print("The response of DocumentsApi->update_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->update_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **document_patch_request** | [**DocumentPatchRequest**](DocumentPatchRequest.md)|  | 

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_document**
> DocumentValidateResponse validate_document(document_validate_request)

Validate Document

Check that a document body is well-formed, without pricing, saving or rendering it.  Use it to test a payload before `render_document` — it is the cheapest of the three stateless operations and costs no render. It checks structure and arithmetic inputs: required fields, decimal strings, non-negative quantities. It does not check e-invoicing rules; use `validate_compliance` for those. For the totals, use `calculate_document`.  Returns `data: {\"valid\": true}` when the body is well-formed. When it is not, the answer is a 422 error naming the field and what is wrong with it.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_validate_request import DocumentValidateRequest
from invoicepdfs.models.document_validate_response import DocumentValidateResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_validate_request = invoicepdfs.DocumentValidateRequest() # DocumentValidateRequest | 

    try:
        # Validate Document
        api_response = api_instance.validate_document(document_validate_request)
        print("The response of DocumentsApi->validate_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->validate_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_validate_request** | [**DocumentValidateRequest**](DocumentValidateRequest.md)|  | 

### Return type

[**DocumentValidateResponse**](DocumentValidateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **void_document**
> DocumentResponse void_document(document_id)

Void Document

Cancel a document that was issued.  Voiding is how a finalized document is withdrawn, since it cannot be deleted. The PDF renders with a `VOID` mark from then on, so a copy already sent is distinguishable from the live one.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_response import DocumentResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.DocumentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.

    try:
        # Void Document
        api_response = api_instance.void_document(document_id)
        print("The response of DocumentsApi->void_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentsApi->void_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

