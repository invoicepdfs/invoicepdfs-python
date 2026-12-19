# invoicepdfs.TaxRatesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_tax_rate**](TaxRatesApi.md#create_tax_rate) | **POST** /api/v1/tax-rates | Create Tax Rate
[**delete_tax_rate**](TaxRatesApi.md#delete_tax_rate) | **DELETE** /api/v1/tax-rates/{tax_rate_id} | Delete Tax Rate
[**get_tax_rate**](TaxRatesApi.md#get_tax_rate) | **GET** /api/v1/tax-rates/{tax_rate_id} | Get Tax Rate
[**list_tax_rates**](TaxRatesApi.md#list_tax_rates) | **GET** /api/v1/tax-rates | List Tax Rates
[**update_tax_rate**](TaxRatesApi.md#update_tax_rate) | **PATCH** /api/v1/tax-rates/{tax_rate_id} | Update Tax Rate


# **create_tax_rate**
> TaxRateResponse create_tax_rate(tax_rate_create_request)

Create Tax Rate

Store a reusable tax rate.  `inclusive` decides whether the rate is already inside the unit price or added to it — the difference is the total, so it is worth being sure. The tax `category` travels with the rate into e-invoicing XML.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.tax_rate_create_request import TaxRateCreateRequest
from invoicepdfs.models.tax_rate_response import TaxRateResponse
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
    api_instance = invoicepdfs.TaxRatesApi(api_client)
    tax_rate_create_request = invoicepdfs.TaxRateCreateRequest() # TaxRateCreateRequest | 

    try:
        # Create Tax Rate
        api_response = api_instance.create_tax_rate(tax_rate_create_request)
        print("The response of TaxRatesApi->create_tax_rate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxRatesApi->create_tax_rate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tax_rate_create_request** | [**TaxRateCreateRequest**](TaxRateCreateRequest.md)|  | 

### Return type

[**TaxRateResponse**](TaxRateResponse.md)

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

# **delete_tax_rate**
> SimpleBoolResponse delete_tax_rate(tax_rate_id)

Delete Tax Rate

Remove a stored tax rate. Documents already issued are unaffected.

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
    api_instance = invoicepdfs.TaxRatesApi(api_client)
    tax_rate_id = 'tax_rate_id_example' # str | The tax rate's `id`, as returned when it was created or listed.

    try:
        # Delete Tax Rate
        api_response = api_instance.delete_tax_rate(tax_rate_id)
        print("The response of TaxRatesApi->delete_tax_rate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxRatesApi->delete_tax_rate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tax_rate_id** | **str**| The tax rate&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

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

# **get_tax_rate**
> TaxRateResponse get_tax_rate(tax_rate_id)

Get Tax Rate

One stored tax rate.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.tax_rate_response import TaxRateResponse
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
    api_instance = invoicepdfs.TaxRatesApi(api_client)
    tax_rate_id = 'tax_rate_id_example' # str | The tax rate's `id`, as returned when it was created or listed.

    try:
        # Get Tax Rate
        api_response = api_instance.get_tax_rate(tax_rate_id)
        print("The response of TaxRatesApi->get_tax_rate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxRatesApi->get_tax_rate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tax_rate_id** | **str**| The tax rate&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**TaxRateResponse**](TaxRateResponse.md)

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

# **list_tax_rates**
> TaxRatesListResponse list_tax_rates(limit=limit, cursor=cursor, search=search)

List Tax Rates

Named tax rates you can apply by reference, newest first.  A convenience, not a requirement: a line item can state its rate inline instead. Storing one means a rate change is made in a single place.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.tax_rates_list_response import TaxRatesListResponse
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
    api_instance = invoicepdfs.TaxRatesApi(api_client)
    limit = 50 # int | How many items to return in this page. Fewer come back on the last page. (optional) (default to 50)
    cursor = 'cursor_example' # str | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional)
    search = 'search_example' # str | Only tax rates whose name or jurisdiction contains this text, ignoring case — `vat` finds `UK VAT 20%`. Omit it to list every rate. (optional)

    try:
        # List Tax Rates
        api_response = api_instance.list_tax_rates(limit=limit, cursor=cursor, search=search)
        print("The response of TaxRatesApi->list_tax_rates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxRatesApi->list_tax_rates: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50]
 **cursor** | **str**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] 
 **search** | **str**| Only tax rates whose name or jurisdiction contains this text, ignoring case — &#x60;vat&#x60; finds &#x60;UK VAT 20%&#x60;. Omit it to list every rate. | [optional] 

### Return type

[**TaxRatesListResponse**](TaxRatesListResponse.md)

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

# **update_tax_rate**
> TaxRateResponse update_tax_rate(tax_rate_id, tax_rate_patch_request)

Update Tax Rate

Change a stored tax rate.  Documents already issued keep the rate they were calculated with. This affects future documents only.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.tax_rate_patch_request import TaxRatePatchRequest
from invoicepdfs.models.tax_rate_response import TaxRateResponse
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
    api_instance = invoicepdfs.TaxRatesApi(api_client)
    tax_rate_id = 'tax_rate_id_example' # str | The tax rate's `id`, as returned when it was created or listed.
    tax_rate_patch_request = invoicepdfs.TaxRatePatchRequest() # TaxRatePatchRequest | 

    try:
        # Update Tax Rate
        api_response = api_instance.update_tax_rate(tax_rate_id, tax_rate_patch_request)
        print("The response of TaxRatesApi->update_tax_rate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxRatesApi->update_tax_rate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tax_rate_id** | **str**| The tax rate&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **tax_rate_patch_request** | [**TaxRatePatchRequest**](TaxRatePatchRequest.md)|  | 

### Return type

[**TaxRateResponse**](TaxRateResponse.md)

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

