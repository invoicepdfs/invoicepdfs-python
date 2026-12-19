# invoicepdfs.BusinessProfilesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_business_profile**](BusinessProfilesApi.md#create_business_profile) | **POST** /api/v1/business-profiles | Create Business Profile
[**delete_business_profile**](BusinessProfilesApi.md#delete_business_profile) | **DELETE** /api/v1/business-profiles/{business_profile_id} | Delete Business Profile
[**get_business_profile**](BusinessProfilesApi.md#get_business_profile) | **GET** /api/v1/business-profiles/{business_profile_id} | Get Business Profile
[**list_business_profiles**](BusinessProfilesApi.md#list_business_profiles) | **GET** /api/v1/business-profiles | List Business Profiles
[**update_business_profile**](BusinessProfilesApi.md#update_business_profile) | **PATCH** /api/v1/business-profiles/{business_profile_id} | Update Business Profile


# **create_business_profile**
> BusinessProfileResponse create_business_profile(business_profile_create, idempotency_key=idempotency_key)

Create Business Profile

Create an identity to issue documents as — the seller — and return it with its `id`.  Do this once, before the first stored document: creating a document or a recurring schedule needs a `business_profile_id`. Check `list_business_profiles` first; every call creates a new profile. Stateless rendering does not need one — it takes the seller inline.  Only `legal_name` is required. `legal_name`, `tax_id`, address and bank details are what prints as the issuer and what an e-invoicing ruleset checks. Every field can be changed later with `update_business_profile`. Send an `Idempotency-Key` to make a retry safe.  Returns `data`, the stored profile, whose `id` (starts `biz_`) is the `business_profile_id` to pass on.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.business_profile_create import BusinessProfileCreate
from invoicepdfs.models.business_profile_response import BusinessProfileResponse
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
    api_instance = invoicepdfs.BusinessProfilesApi(api_client)
    business_profile_create = invoicepdfs.BusinessProfileCreate() # BusinessProfileCreate | 
    idempotency_key = 'idempotency_key_example' # str | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional)

    try:
        # Create Business Profile
        api_response = api_instance.create_business_profile(business_profile_create, idempotency_key=idempotency_key)
        print("The response of BusinessProfilesApi->create_business_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BusinessProfilesApi->create_business_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **business_profile_create** | [**BusinessProfileCreate**](BusinessProfileCreate.md)|  | 
 **idempotency_key** | **str**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] 

### Return type

[**BusinessProfileResponse**](BusinessProfileResponse.md)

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

# **delete_business_profile**
> SimpleBoolResponse delete_business_profile(business_profile_id)

Delete Business Profile

Remove a business profile.  `409` if any document was issued under it, naming what still points at it.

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
    api_instance = invoicepdfs.BusinessProfilesApi(api_client)
    business_profile_id = 'business_profile_id_example' # str | The business profile's `id` (starts `biz_`), as returned when it was created or listed.

    try:
        # Delete Business Profile
        api_response = api_instance.delete_business_profile(business_profile_id)
        print("The response of BusinessProfilesApi->delete_business_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BusinessProfilesApi->delete_business_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **business_profile_id** | **str**| The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. | 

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
**409** | The profile is named on documents or recurring invoices. &#x60;details.referenced_by&#x60; counts each one. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_business_profile**
> BusinessProfileResponse get_business_profile(business_profile_id)

Get Business Profile

One business profile.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.business_profile_response import BusinessProfileResponse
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
    api_instance = invoicepdfs.BusinessProfilesApi(api_client)
    business_profile_id = 'business_profile_id_example' # str | The business profile's `id` (starts `biz_`), as returned when it was created or listed.

    try:
        # Get Business Profile
        api_response = api_instance.get_business_profile(business_profile_id)
        print("The response of BusinessProfilesApi->get_business_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BusinessProfilesApi->get_business_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **business_profile_id** | **str**| The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. | 

### Return type

[**BusinessProfileResponse**](BusinessProfileResponse.md)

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

# **list_business_profiles**
> BusinessProfilesListResponse list_business_profiles(limit=limit, cursor=cursor, search=search)

List Business Profiles

List the identities you issue documents as — the seller side — newest first.  Use it to find the `business_profile_id` that creating a document or a recurring schedule needs; create one with `create_business_profile` if the list is empty, and `search` by name to find a particular one. One profile per entity you bill from: two trading names or two tax registrations need two. How documents look is a branding profile, not this.  Returns `data`, a page of full profiles (legal name, tax id, address, bank account, electronic address), and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.business_profiles_list_response import BusinessProfilesListResponse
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
    api_instance = invoicepdfs.BusinessProfilesApi(api_client)
    limit = 50 # int | How many items to return in this page. Fewer come back on the last page. (optional) (default to 50)
    cursor = 'cursor_example' # str | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional)
    search = 'search_example' # str | Only profiles whose name, legal name, email or tax id contains this text, ignoring case. Use it to check whether a profile exists before creating one. Omit it to list every profile. (optional)

    try:
        # List Business Profiles
        api_response = api_instance.list_business_profiles(limit=limit, cursor=cursor, search=search)
        print("The response of BusinessProfilesApi->list_business_profiles:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BusinessProfilesApi->list_business_profiles: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50]
 **cursor** | **str**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] 
 **search** | **str**| Only profiles whose name, legal name, email or tax id contains this text, ignoring case. Use it to check whether a profile exists before creating one. Omit it to list every profile. | [optional] 

### Return type

[**BusinessProfilesListResponse**](BusinessProfilesListResponse.md)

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

# **update_business_profile**
> BusinessProfileResponse update_business_profile(business_profile_id, business_profile_patch, idempotency_key=idempotency_key)

Update Business Profile

Change a business profile.  Only the fields you send are changed. Documents already issued keep the issuer details they carried at the time.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.business_profile_patch import BusinessProfilePatch
from invoicepdfs.models.business_profile_response import BusinessProfileResponse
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
    api_instance = invoicepdfs.BusinessProfilesApi(api_client)
    business_profile_id = 'business_profile_id_example' # str | The business profile's `id` (starts `biz_`), as returned when it was created or listed.
    business_profile_patch = invoicepdfs.BusinessProfilePatch() # BusinessProfilePatch | 
    idempotency_key = 'idempotency_key_example' # str | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional)

    try:
        # Update Business Profile
        api_response = api_instance.update_business_profile(business_profile_id, business_profile_patch, idempotency_key=idempotency_key)
        print("The response of BusinessProfilesApi->update_business_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BusinessProfilesApi->update_business_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **business_profile_id** | **str**| The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. | 
 **business_profile_patch** | [**BusinessProfilePatch**](BusinessProfilePatch.md)|  | 
 **idempotency_key** | **str**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] 

### Return type

[**BusinessProfileResponse**](BusinessProfileResponse.md)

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

