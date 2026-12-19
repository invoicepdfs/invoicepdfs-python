# invoicepdfs.NumberingSequencesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**consume_sequence_number**](NumberingSequencesApi.md#consume_sequence_number) | **POST** /api/v1/numbering-sequences/{sequence_id}/next | Consume Sequence Number
[**create_sequence**](NumberingSequencesApi.md#create_sequence) | **POST** /api/v1/numbering-sequences | Create Sequence
[**delete_sequence**](NumberingSequencesApi.md#delete_sequence) | **DELETE** /api/v1/numbering-sequences/{sequence_id} | Delete Sequence
[**get_sequence**](NumberingSequencesApi.md#get_sequence) | **GET** /api/v1/numbering-sequences/{sequence_id} | Get Sequence
[**list_sequences**](NumberingSequencesApi.md#list_sequences) | **GET** /api/v1/numbering-sequences | List Sequences
[**preview_sequence**](NumberingSequencesApi.md#preview_sequence) | **POST** /api/v1/numbering-sequences/{sequence_id}/preview | Preview Sequence
[**update_sequence**](NumberingSequencesApi.md#update_sequence) | **PATCH** /api/v1/numbering-sequences/{sequence_id} | Update Sequence


# **consume_sequence_number**
> NumberingNextResponse consume_sequence_number(sequence_id)

Consume Sequence Number

Consume and return the next number, incrementing the counter.  The sequence row is locked while the number is taken, so concurrent calls each get a different number. A number a document already holds is skipped, as when a document is numbered automatically, so the number returned is free to use.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.numbering_next_response import NumberingNextResponse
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
    api_instance = invoicepdfs.NumberingSequencesApi(api_client)
    sequence_id = 'sequence_id_example' # str | The numbering sequence's `id`, as returned when it was created or listed.

    try:
        # Consume Sequence Number
        api_response = api_instance.consume_sequence_number(sequence_id)
        print("The response of NumberingSequencesApi->consume_sequence_number:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NumberingSequencesApi->consume_sequence_number: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sequence_id** | **str**| The numbering sequence&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**NumberingNextResponse**](NumberingNextResponse.md)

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

# **create_sequence**
> NumberingSequenceResponse create_sequence(numbering_sequence_create_request)

Create Sequence

Define how a document type's numbers are built.  A prefix, an optional date pattern, and a zero-padded counter — `INV-2026-0001`. `reset` decides whether the counter returns to one each year.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.numbering_sequence_create_request import NumberingSequenceCreateRequest
from invoicepdfs.models.numbering_sequence_response import NumberingSequenceResponse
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
    api_instance = invoicepdfs.NumberingSequencesApi(api_client)
    numbering_sequence_create_request = invoicepdfs.NumberingSequenceCreateRequest() # NumberingSequenceCreateRequest | 

    try:
        # Create Sequence
        api_response = api_instance.create_sequence(numbering_sequence_create_request)
        print("The response of NumberingSequencesApi->create_sequence:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NumberingSequencesApi->create_sequence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **numbering_sequence_create_request** | [**NumberingSequenceCreateRequest**](NumberingSequenceCreateRequest.md)|  | 

### Return type

[**NumberingSequenceResponse**](NumberingSequenceResponse.md)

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

# **delete_sequence**
> SimpleBoolResponse delete_sequence(sequence_id)

Delete Sequence

Remove a numbering scheme.  Documents of that type then need their number supplied explicitly.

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
    api_instance = invoicepdfs.NumberingSequencesApi(api_client)
    sequence_id = 'sequence_id_example' # str | The numbering sequence's `id`, as returned when it was created or listed.

    try:
        # Delete Sequence
        api_response = api_instance.delete_sequence(sequence_id)
        print("The response of NumberingSequencesApi->delete_sequence:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NumberingSequencesApi->delete_sequence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sequence_id** | **str**| The numbering sequence&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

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

# **get_sequence**
> NumberingSequenceResponse get_sequence(sequence_id)

Get Sequence

One numbering sequence, including the number it will issue next.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.numbering_sequence_response import NumberingSequenceResponse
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
    api_instance = invoicepdfs.NumberingSequencesApi(api_client)
    sequence_id = 'sequence_id_example' # str | The numbering sequence's `id`, as returned when it was created or listed.

    try:
        # Get Sequence
        api_response = api_instance.get_sequence(sequence_id)
        print("The response of NumberingSequencesApi->get_sequence:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NumberingSequencesApi->get_sequence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sequence_id** | **str**| The numbering sequence&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**NumberingSequenceResponse**](NumberingSequenceResponse.md)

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

# **list_sequences**
> NumberingSequencesListResponse list_sequences(limit=limit, cursor=cursor)

List Sequences

The numbering schemes that produce document numbers, newest first.  Each names the document type it numbers, so invoices and credit notes can run on separate counters.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.numbering_sequences_list_response import NumberingSequencesListResponse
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
    api_instance = invoicepdfs.NumberingSequencesApi(api_client)
    limit = 50 # int | How many items to return in this page. Fewer come back on the last page. (optional) (default to 50)
    cursor = 'cursor_example' # str | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional)

    try:
        # List Sequences
        api_response = api_instance.list_sequences(limit=limit, cursor=cursor)
        print("The response of NumberingSequencesApi->list_sequences:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NumberingSequencesApi->list_sequences: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50]
 **cursor** | **str**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] 

### Return type

[**NumberingSequencesListResponse**](NumberingSequencesListResponse.md)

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

# **preview_sequence**
> NumberingSequencePreviewResponse preview_sequence(sequence_id)

Preview Sequence

Show the next number **without consuming it**.  Nothing is claimed, so calling this twice returns the same number and the number stays available. Use `consume_sequence_number` to take it.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.numbering_sequence_preview_response import NumberingSequencePreviewResponse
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
    api_instance = invoicepdfs.NumberingSequencesApi(api_client)
    sequence_id = 'sequence_id_example' # str | The numbering sequence's `id`, as returned when it was created or listed.

    try:
        # Preview Sequence
        api_response = api_instance.preview_sequence(sequence_id)
        print("The response of NumberingSequencesApi->preview_sequence:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NumberingSequencesApi->preview_sequence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sequence_id** | **str**| The numbering sequence&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**NumberingSequencePreviewResponse**](NumberingSequencePreviewResponse.md)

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

# **update_sequence**
> NumberingSequenceResponse update_sequence(sequence_id, numbering_sequence_patch_request)

Update Sequence

Change a numbering scheme.  Numbers already issued are not rewritten, so a change takes effect from the next document. Moving the counter backwards can collide with a number already used.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.numbering_sequence_patch_request import NumberingSequencePatchRequest
from invoicepdfs.models.numbering_sequence_response import NumberingSequenceResponse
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
    api_instance = invoicepdfs.NumberingSequencesApi(api_client)
    sequence_id = 'sequence_id_example' # str | The numbering sequence's `id`, as returned when it was created or listed.
    numbering_sequence_patch_request = invoicepdfs.NumberingSequencePatchRequest() # NumberingSequencePatchRequest | 

    try:
        # Update Sequence
        api_response = api_instance.update_sequence(sequence_id, numbering_sequence_patch_request)
        print("The response of NumberingSequencesApi->update_sequence:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NumberingSequencesApi->update_sequence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sequence_id** | **str**| The numbering sequence&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **numbering_sequence_patch_request** | [**NumberingSequencePatchRequest**](NumberingSequencePatchRequest.md)|  | 

### Return type

[**NumberingSequenceResponse**](NumberingSequenceResponse.md)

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

