# invoicepdfs.DocumentAttachmentsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_document_attachment**](DocumentAttachmentsApi.md#create_document_attachment) | **POST** /api/v1/documents/{document_id}/attachments | Create Document Attachment
[**delete_document_attachment**](DocumentAttachmentsApi.md#delete_document_attachment) | **DELETE** /api/v1/documents/{document_id}/attachments/{attachment_id} | Delete Document Attachment
[**list_document_attachments**](DocumentAttachmentsApi.md#list_document_attachments) | **GET** /api/v1/documents/{document_id}/attachments | List Document Attachments


# **create_document_attachment**
> InvoiceAttachmentResponse create_document_attachment(document_id, invoice_attachment_create_request)

Create Document Attachment

Attach an already-uploaded file to a document.  Takes the `file_id` from `upload_file` rather than the bytes, so one upload can be attached to several documents. The file goes out with every email the document is sent in (`send_document`, `issue_document`), after its PDF; it is not merged into the PDF. Up to 20 MB of attachments per document can be emailed.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.invoice_attachment_create_request import InvoiceAttachmentCreateRequest
from invoicepdfs.models.invoice_attachment_response import InvoiceAttachmentResponse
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
    api_instance = invoicepdfs.DocumentAttachmentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.
    invoice_attachment_create_request = invoicepdfs.InvoiceAttachmentCreateRequest() # InvoiceAttachmentCreateRequest | 

    try:
        # Create Document Attachment
        api_response = api_instance.create_document_attachment(document_id, invoice_attachment_create_request)
        print("The response of DocumentAttachmentsApi->create_document_attachment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentAttachmentsApi->create_document_attachment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **invoice_attachment_create_request** | [**InvoiceAttachmentCreateRequest**](InvoiceAttachmentCreateRequest.md)|  | 

### Return type

[**InvoiceAttachmentResponse**](InvoiceAttachmentResponse.md)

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

# **delete_document_attachment**
> SimpleBoolResponse delete_document_attachment(document_id, attachment_id)

Delete Document Attachment

Detach a file from this document. The file itself is kept.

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
    api_instance = invoicepdfs.DocumentAttachmentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.
    attachment_id = 'attachment_id_example' # str | The attachment's `id`, from the document's attachment list.

    try:
        # Delete Document Attachment
        api_response = api_instance.delete_document_attachment(document_id, attachment_id)
        print("The response of DocumentAttachmentsApi->delete_document_attachment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentAttachmentsApi->delete_document_attachment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **attachment_id** | **str**| The attachment&#39;s &#x60;id&#x60;, from the document&#39;s attachment list. | 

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
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_document_attachments**
> InvoiceAttachmentsListResponse list_document_attachments(document_id)

List Document Attachments

Files attached to this document.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.invoice_attachments_list_response import InvoiceAttachmentsListResponse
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
    api_instance = invoicepdfs.DocumentAttachmentsApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.

    try:
        # List Document Attachments
        api_response = api_instance.list_document_attachments(document_id)
        print("The response of DocumentAttachmentsApi->list_document_attachments:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DocumentAttachmentsApi->list_document_attachments: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**InvoiceAttachmentsListResponse**](InvoiceAttachmentsListResponse.md)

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

