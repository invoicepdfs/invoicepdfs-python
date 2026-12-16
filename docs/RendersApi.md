# invoicepdfs.RendersApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**download_render**](RendersApi.md#download_render) | **GET** /api/v1/renders/{render_id}/download | Download Render
[**get_render**](RendersApi.md#get_render) | **GET** /api/v1/renders/{render_id} | Get Render


# **download_render**
> bytearray download_render(render_id, token=token)

Download Render

Fetch the PDF, by signature or by API key.  Two ways in, and the signature is checked *first* — before the row is looked up — so a forged token cannot be used to tell a real render id from an invented one. It also means the token path costs no auth work at all, which matters because this is the one endpoint a browser hits directly.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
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
    api_instance = invoicepdfs.RendersApi(api_client)
    render_id = 'render_id_example' # str | The render's `id`, as returned when the render was requested.
    token = 'token_example' # str | The signature from this render's `download_url`. Present it and no API key is needed — that is what makes the URL a link. Omit it and the request authenticates normally. (optional)

    try:
        # Download Render
        api_response = api_instance.download_render(render_id, token=token)
        print("The response of RendersApi->download_render:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RendersApi->download_render: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **render_id** | **str**| The render&#39;s &#x60;id&#x60;, as returned when the render was requested. | 
 **token** | **str**| The signature from this render&#39;s &#x60;download_url&#x60;. Present it and no API key is needed — that is what makes the URL a link. Omit it and the request authenticates normally. | [optional] 

### Return type

**bytearray**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/pdf, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | PDF file |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_render**
> RenderResponse get_render(render_id)

Get Render

Fetch one render by its id: its status, totals, and how to download it.  Use it to follow a render that was started asynchronously, or to get a fresh look at one made earlier. The `id` is the one returned when the render was requested. Poll every second or two until `status` is `completed` or `failed`.  Returns `data`, the render: `status`, `document_type`, `template_id`, `format`, the `calculation` it printed, and — once `completed` — a signed `download_url` that needs no API key, valid until `expires_at`. Both are `null` before then, and a `failed` render carries a `failure` saying why. An unknown id is a 404.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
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
    api_instance = invoicepdfs.RendersApi(api_client)
    render_id = 'render_id_example' # str | The render's `id`, as returned when the render was requested.

    try:
        # Get Render
        api_response = api_instance.get_render(render_id)
        print("The response of RendersApi->get_render:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RendersApi->get_render: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **render_id** | **str**| The render&#39;s &#x60;id&#x60;, as returned when the render was requested. | 

### Return type

[**RenderResponse**](RenderResponse.md)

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

