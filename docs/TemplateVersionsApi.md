# invoicepdfs.TemplateVersionsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_template_version**](TemplateVersionsApi.md#create_template_version) | **POST** /api/v1/templates/{template_id}/versions | Create Template Version
[**get_template_version**](TemplateVersionsApi.md#get_template_version) | **GET** /api/v1/templates/{template_id}/versions/{version} | Get Template Version
[**list_template_versions**](TemplateVersionsApi.md#list_template_versions) | **GET** /api/v1/templates/{template_id}/versions | List Template Versions
[**restore_template_version**](TemplateVersionsApi.md#restore_template_version) | **POST** /api/v1/templates/{template_id}/versions/{version}/restore | Restore Template Version


# **create_template_version**
> TemplateVersionResponse create_template_version(template_id, template_version_create_request)

Create Template Version

Snapshot a template's current configuration as a new version.  A document can pin a version, so a render months later reproduces the design that was live when it was issued rather than today's.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.template_version_create_request import TemplateVersionCreateRequest
from invoicepdfs.models.template_version_response import TemplateVersionResponse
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
    api_instance = invoicepdfs.TemplateVersionsApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.
    template_version_create_request = invoicepdfs.TemplateVersionCreateRequest() # TemplateVersionCreateRequest | 

    try:
        # Create Template Version
        api_response = api_instance.create_template_version(template_id, template_version_create_request)
        print("The response of TemplateVersionsApi->create_template_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplateVersionsApi->create_template_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. | 
 **template_version_create_request** | [**TemplateVersionCreateRequest**](TemplateVersionCreateRequest.md)|  | 

### Return type

[**TemplateVersionResponse**](TemplateVersionResponse.md)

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

# **get_template_version**
> TemplateVersionResponse get_template_version(template_id, version)

Get Template Version

One version's stored configuration.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.template_version_response import TemplateVersionResponse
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
    api_instance = invoicepdfs.TemplateVersionsApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.
    version = 56 # int | The template version's number, from the template's version list.

    try:
        # Get Template Version
        api_response = api_instance.get_template_version(template_id, version)
        print("The response of TemplateVersionsApi->get_template_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplateVersionsApi->get_template_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. | 
 **version** | **int**| The template version&#39;s number, from the template&#39;s version list. | 

### Return type

[**TemplateVersionResponse**](TemplateVersionResponse.md)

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

# **list_template_versions**
> TemplateVersionsListResponse list_template_versions(template_id)

List Template Versions

Every published version of a custom template, newest first.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.template_versions_list_response import TemplateVersionsListResponse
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
    api_instance = invoicepdfs.TemplateVersionsApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.

    try:
        # List Template Versions
        api_response = api_instance.list_template_versions(template_id)
        print("The response of TemplateVersionsApi->list_template_versions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplateVersionsApi->list_template_versions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. | 

### Return type

[**TemplateVersionsListResponse**](TemplateVersionsListResponse.md)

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

# **restore_template_version**
> TemplateVersionResponse restore_template_version(template_id, version)

Restore Template Version

Put a template back to the config a version recorded.  The template moves; the version does not. Restoring v1 over v3's config does not delete v3 or renumber anything — the next snapshot is v4, and the history stays a record of what happened rather than a record of the last decision. Take a version first if the config being replaced is worth keeping.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.template_version_response import TemplateVersionResponse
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
    api_instance = invoicepdfs.TemplateVersionsApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.
    version = 56 # int | The template version's number, from the template's version list.

    try:
        # Restore Template Version
        api_response = api_instance.restore_template_version(template_id, version)
        print("The response of TemplateVersionsApi->restore_template_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplateVersionsApi->restore_template_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. | 
 **version** | **int**| The template version&#39;s number, from the template&#39;s version list. | 

### Return type

[**TemplateVersionResponse**](TemplateVersionResponse.md)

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

