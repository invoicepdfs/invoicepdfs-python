# invoicepdfs.TemplatesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_template**](TemplatesApi.md#create_template) | **POST** /api/v1/templates/custom | Create Template
[**delete_template**](TemplatesApi.md#delete_template) | **DELETE** /api/v1/templates/custom/{template_id} | Delete Template
[**duplicate_template**](TemplatesApi.md#duplicate_template) | **POST** /api/v1/templates/custom/{template_id}/duplicate | Duplicate Template
[**get_builtin_template**](TemplatesApi.md#get_builtin_template) | **GET** /api/v1/templates/builtin/{template_id} | Get Builtin Template
[**get_custom_template**](TemplatesApi.md#get_custom_template) | **GET** /api/v1/templates/custom/{template_id} | Get Custom Template
[**get_template**](TemplatesApi.md#get_template) | **GET** /api/v1/templates/{template_id} | Get Template
[**get_template_preview**](TemplatesApi.md#get_template_preview) | **GET** /api/v1/templates/{template_id}/preview | Get Template Preview
[**list_custom_templates**](TemplatesApi.md#list_custom_templates) | **GET** /api/v1/templates/custom | List Custom Templates
[**list_templates**](TemplatesApi.md#list_templates) | **GET** /api/v1/templates | List Templates
[**preview_template**](TemplatesApi.md#preview_template) | **POST** /api/v1/templates/{template_id}/preview | Preview Template
[**publish_template**](TemplatesApi.md#publish_template) | **POST** /api/v1/templates/custom/{template_id}/publish | Publish Template
[**update_template**](TemplatesApi.md#update_template) | **PATCH** /api/v1/templates/custom/{template_id} | Update Template


# **create_template**
> CustomTemplateResponse create_template(template_create_request)

Create Template

Design a template of your own, starting as a `draft`.  A custom template is a built-in plus your own configuration — it does not replace the layout, it adjusts it. Drafts can be rendered while you iterate; publish it when you want a version pinned.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.custom_template_response import CustomTemplateResponse
from invoicepdfs.models.template_create_request import TemplateCreateRequest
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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    template_create_request = invoicepdfs.TemplateCreateRequest() # TemplateCreateRequest | 

    try:
        # Create Template
        api_response = api_instance.create_template(template_create_request)
        print("The response of TemplatesApi->create_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->create_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_create_request** | [**TemplateCreateRequest**](TemplateCreateRequest.md)|  | 

### Return type

[**CustomTemplateResponse**](CustomTemplateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_template**
> delete_template(template_id)

Delete Template

Remove a custom template.  `409` while a document already issued prints with it, so that document keeps its look. Drafts that use it change to the default template, and so does whatever a recurring schedule or batch that names it creates next.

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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

    try:
        # Delete Template
        api_instance.delete_template(template_id)
    except Exception as e:
        print("Exception when calling TemplatesApi->delete_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. | 

### Return type

void (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **duplicate_template**
> CustomTemplateResponse duplicate_template(template_id)

Duplicate Template

Copy a custom template into a new `draft`, to change without affecting the original.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.custom_template_response import CustomTemplateResponse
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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

    try:
        # Duplicate Template
        api_response = api_instance.duplicate_template(template_id)
        print("The response of TemplatesApi->duplicate_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->duplicate_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. | 

### Return type

[**CustomTemplateResponse**](CustomTemplateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_builtin_template**
> TemplateDetailResponse get_builtin_template(template_id)

Get Builtin Template

One built-in template: what it looks like and every setting it uses.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.template_detail_response import TemplateDetailResponse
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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

    try:
        # Get Builtin Template
        api_response = api_instance.get_builtin_template(template_id)
        print("The response of TemplatesApi->get_builtin_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->get_builtin_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. | 

### Return type

[**TemplateDetailResponse**](TemplateDetailResponse.md)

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

# **get_custom_template**
> CustomTemplateResponse get_custom_template(template_id)

Get Custom Template

One of this account's templates.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.custom_template_response import CustomTemplateResponse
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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

    try:
        # Get Custom Template
        api_response = api_instance.get_custom_template(template_id)
        print("The response of TemplatesApi->get_custom_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->get_custom_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. | 

### Return type

[**CustomTemplateResponse**](CustomTemplateResponse.md)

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

# **get_template**
> TemplateDetailResponse get_template(template_id)

Get Template

One built-in template: what it looks like and every setting it uses.  `data.config` holds the settings. To make a design of your own from it, call `create_template` with this `template_id` as `base_template_id` and only the settings to change in `config`.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.template_detail_response import TemplateDetailResponse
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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

    try:
        # Get Template
        api_response = api_instance.get_template(template_id)
        print("The response of TemplatesApi->get_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->get_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. | 

### Return type

[**TemplateDetailResponse**](TemplateDetailResponse.md)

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

# **get_template_preview**
> bytearray get_template_preview(template_id)

Get Template Preview

See a template, built-in or your own: a picture of a sample invoice printed in it.  This is free: it uses no render. Look at a template of your own after creating or changing it, to check the result. To see a design with your own data, use `preview_template`, which does use a render.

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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

    try:
        # Get Template Preview
        api_response = api_instance.get_template_preview(template_id)
        print("The response of TemplatesApi->get_template_preview:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->get_template_preview: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. | 

### Return type

**bytearray**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: image/webp, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The picture. For a built-in template, &#x60;Content-Location&#x60; is a public link to it. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_custom_templates**
> CustomTemplatesListResponse list_custom_templates(limit=limit, cursor=cursor)

List Custom Templates

Templates this account has designed, newest first. Cursor-paginated.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.custom_templates_list_response import CustomTemplatesListResponse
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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    limit = 50 # int | How many items to return in this page. Fewer come back on the last page. (optional) (default to 50)
    cursor = 'cursor_example' # str | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional)

    try:
        # List Custom Templates
        api_response = api_instance.list_custom_templates(limit=limit, cursor=cursor)
        print("The response of TemplatesApi->list_custom_templates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->list_custom_templates: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50]
 **cursor** | **str**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] 

### Return type

[**CustomTemplatesListResponse**](CustomTemplatesListResponse.md)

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

# **list_templates**
> TemplatesListResponse list_templates(search=search, category=category, color=color, limit=limit)

List Templates

List the built-in designs every account can render with.  Use it to find a valid template id before rendering — the `template_id` of `create_document_render` or `template.id` of `render_document`. There are almost 200, so narrow them with `search`, `category` or `color`, and offer the user a few. `get_template_preview` shows what one looks like. Your own designs are listed separately by `list_custom_templates`.  Returns `data`, each design with its `template_id` (such as `tpl_graphite`), `name`, a one-line `description`, `colors`, `tags` and a public `preview_url` to show the user. `pagination.has_more` says whether `limit` left some out.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.templates_list_response import TemplatesListResponse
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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    search = 'search_example' # str | Words the design must match, all of them, in its name, description, colours or tags, such as `navy serif` or `striped rows`. (optional)
    category = 'category_example' # str | `basic` (plain, on white paper) or `colorful`. (optional)
    color = 'color_example' # str | A colour the design shows. (optional)
    limit = 56 # int | The most to return. All of them by default. (optional)

    try:
        # List Templates
        api_response = api_instance.list_templates(search=search, category=category, color=color, limit=limit)
        print("The response of TemplatesApi->list_templates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->list_templates: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search** | **str**| Words the design must match, all of them, in its name, description, colours or tags, such as &#x60;navy serif&#x60; or &#x60;striped rows&#x60;. | [optional] 
 **category** | **str**| &#x60;basic&#x60; (plain, on white paper) or &#x60;colorful&#x60;. | [optional] 
 **color** | **str**| A colour the design shows. | [optional] 
 **limit** | **int**| The most to return. All of them by default. | [optional] 

### Return type

[**TemplatesListResponse**](TemplatesListResponse.md)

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

# **preview_template**
> RenderResponse preview_template(template_id, document_render_request, version=version, idempotency_key=idempotency_key)

Preview Template

Render a template against sample data to see how it looks.  **This is a real render**: it counts against the monthly quota and is metered like any other, because it does the same work. Use it to check a design, not as a way to render documents.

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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.
    document_render_request = invoicepdfs.DocumentRenderRequest() # DocumentRenderRequest | 
    version = 56 # int | Preview the config this version recorded rather than the template's current config. Only a custom (`ctpl_`) template has versions. (optional)
    idempotency_key = 'idempotency_key_example' # str | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional)

    try:
        # Preview Template
        api_response = api_instance.preview_template(template_id, document_render_request, version=version, idempotency_key=idempotency_key)
        print("The response of TemplatesApi->preview_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->preview_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. | 
 **document_render_request** | [**DocumentRenderRequest**](DocumentRenderRequest.md)|  | 
 **version** | **int**| Preview the config this version recorded rather than the template&#39;s current config. Only a custom (&#x60;ctpl_&#x60;) template has versions. | [optional] 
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
**200** | The rendered preview. Returns the PDF itself instead when &#x60;output.delivery&#x60; is &#x60;binary&#x60; or the request sends &#x60;Accept: application/pdf&#x60;. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **publish_template**
> CustomTemplateResponse publish_template(template_id)

Publish Template

Mark a custom template `published`.  `409` if it is published already. Publishing is what makes a version pinnable, so a document rendered months from now can still be reproduced.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.custom_template_response import CustomTemplateResponse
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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

    try:
        # Publish Template
        api_response = api_instance.publish_template(template_id)
        print("The response of TemplatesApi->publish_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->publish_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. | 

### Return type

[**CustomTemplateResponse**](CustomTemplateResponse.md)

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

# **update_template**
> CustomTemplateResponse update_template(template_id, template_patch_request)

Update Template

Change a custom template. Only the fields you send are changed.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.custom_template_response import CustomTemplateResponse
from invoicepdfs.models.template_patch_request import TemplatePatchRequest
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
    api_instance = invoicepdfs.TemplatesApi(api_client)
    template_id = 'template_id_example' # str | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.
    template_patch_request = invoicepdfs.TemplatePatchRequest() # TemplatePatchRequest | 

    try:
        # Update Template
        api_response = api_instance.update_template(template_id, template_patch_request)
        print("The response of TemplatesApi->update_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TemplatesApi->update_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **template_id** | **str**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. | 
 **template_patch_request** | [**TemplatePatchRequest**](TemplatePatchRequest.md)|  | 

### Return type

[**CustomTemplateResponse**](CustomTemplateResponse.md)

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

