# invoicepdfs.WorkspacesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_workspace_member**](WorkspacesApi.md#add_workspace_member) | **POST** /api/v1/workspaces/{workspace_id}/members | Add Workspace Member
[**create_workspace**](WorkspacesApi.md#create_workspace) | **POST** /api/v1/workspaces | Create Workspace
[**delete_workspace**](WorkspacesApi.md#delete_workspace) | **DELETE** /api/v1/workspaces/{workspace_id} | Delete Workspace
[**get_workspace**](WorkspacesApi.md#get_workspace) | **GET** /api/v1/workspaces/{workspace_id} | Get Workspace
[**list_workspace_members**](WorkspacesApi.md#list_workspace_members) | **GET** /api/v1/workspaces/{workspace_id}/members | List Workspace Members
[**list_workspaces**](WorkspacesApi.md#list_workspaces) | **GET** /api/v1/workspaces | List Workspaces
[**remove_workspace_member**](WorkspacesApi.md#remove_workspace_member) | **DELETE** /api/v1/workspaces/{workspace_id}/members/{member_id} | Remove Workspace Member
[**update_workspace**](WorkspacesApi.md#update_workspace) | **PATCH** /api/v1/workspaces/{workspace_id} | Update Workspace
[**update_workspace_member**](WorkspacesApi.md#update_workspace_member) | **PATCH** /api/v1/workspaces/{workspace_id}/members/{member_id} | Update Workspace Member


# **add_workspace_member**
> WorkspaceMembersListResponse add_workspace_member(workspace_id, workspace_member_create_request, idempotency_key=idempotency_key)

Add Workspace Member

Add someone to a workspace by email address.  Refused with 409 if that email is already a member. The address does not have to belong to an existing account.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.workspace_member_create_request import WorkspaceMemberCreateRequest
from invoicepdfs.models.workspace_members_list_response import WorkspaceMembersListResponse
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
    api_instance = invoicepdfs.WorkspacesApi(api_client)
    workspace_id = 'workspace_id_example' # str | The workspace's `id`, as returned when it was created or listed.
    workspace_member_create_request = invoicepdfs.WorkspaceMemberCreateRequest() # WorkspaceMemberCreateRequest | 
    idempotency_key = 'idempotency_key_example' # str | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional)

    try:
        # Add Workspace Member
        api_response = api_instance.add_workspace_member(workspace_id, workspace_member_create_request, idempotency_key=idempotency_key)
        print("The response of WorkspacesApi->add_workspace_member:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspacesApi->add_workspace_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **workspace_member_create_request** | [**WorkspaceMemberCreateRequest**](WorkspaceMemberCreateRequest.md)|  | 
 **idempotency_key** | **str**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] 

### Return type

[**WorkspaceMembersListResponse**](WorkspaceMembersListResponse.md)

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

# **create_workspace**
> WorkspaceResponse create_workspace(workspace_create_request, idempotency_key=idempotency_key)

Create Workspace

Create a workspace, owned by this account.  The creating account is added as its first member with the `owner` role.  Send an `Idempotency-Key` header to make retrying safe: a repeat with the same key and body returns the original workspace instead of a second one.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.workspace_create_request import WorkspaceCreateRequest
from invoicepdfs.models.workspace_response import WorkspaceResponse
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
    api_instance = invoicepdfs.WorkspacesApi(api_client)
    workspace_create_request = invoicepdfs.WorkspaceCreateRequest() # WorkspaceCreateRequest | 
    idempotency_key = 'idempotency_key_example' # str | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional)

    try:
        # Create Workspace
        api_response = api_instance.create_workspace(workspace_create_request, idempotency_key=idempotency_key)
        print("The response of WorkspacesApi->create_workspace:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspacesApi->create_workspace: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_create_request** | [**WorkspaceCreateRequest**](WorkspaceCreateRequest.md)|  | 
 **idempotency_key** | **str**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] 

### Return type

[**WorkspaceResponse**](WorkspaceResponse.md)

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

# **delete_workspace**
> SimpleBoolResponse delete_workspace(workspace_id)

Delete Workspace

Delete a workspace and its membership list.  Every member record goes with it. This cannot be undone, and documents are unaffected — they belong to the account, not the workspace.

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
    api_instance = invoicepdfs.WorkspacesApi(api_client)
    workspace_id = 'workspace_id_example' # str | The workspace's `id`, as returned when it was created or listed.

    try:
        # Delete Workspace
        api_response = api_instance.delete_workspace(workspace_id)
        print("The response of WorkspacesApi->delete_workspace:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspacesApi->delete_workspace: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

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

# **get_workspace**
> WorkspaceResponse get_workspace(workspace_id)

Get Workspace

One workspace by id.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.workspace_response import WorkspaceResponse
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
    api_instance = invoicepdfs.WorkspacesApi(api_client)
    workspace_id = 'workspace_id_example' # str | The workspace's `id`, as returned when it was created or listed.

    try:
        # Get Workspace
        api_response = api_instance.get_workspace(workspace_id)
        print("The response of WorkspacesApi->get_workspace:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspacesApi->get_workspace: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**WorkspaceResponse**](WorkspaceResponse.md)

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

# **list_workspace_members**
> WorkspaceMembersListResponse list_workspace_members(workspace_id)

List Workspace Members

Everyone on a workspace, with their role.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.workspace_members_list_response import WorkspaceMembersListResponse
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
    api_instance = invoicepdfs.WorkspacesApi(api_client)
    workspace_id = 'workspace_id_example' # str | The workspace's `id`, as returned when it was created or listed.

    try:
        # List Workspace Members
        api_response = api_instance.list_workspace_members(workspace_id)
        print("The response of WorkspacesApi->list_workspace_members:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspacesApi->list_workspace_members: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 

### Return type

[**WorkspaceMembersListResponse**](WorkspaceMembersListResponse.md)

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

# **list_workspaces**
> WorkspacesListResponse list_workspaces(limit=limit, cursor=cursor)

List Workspaces

Workspaces this account owns, newest first.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.workspaces_list_response import WorkspacesListResponse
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
    api_instance = invoicepdfs.WorkspacesApi(api_client)
    limit = 50 # int | How many items to return in this page. Fewer come back on the last page. (optional) (default to 50)
    cursor = 'cursor_example' # str | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional)

    try:
        # List Workspaces
        api_response = api_instance.list_workspaces(limit=limit, cursor=cursor)
        print("The response of WorkspacesApi->list_workspaces:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspacesApi->list_workspaces: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50]
 **cursor** | **str**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] 

### Return type

[**WorkspacesListResponse**](WorkspacesListResponse.md)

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

# **remove_workspace_member**
> SimpleBoolResponse remove_workspace_member(workspace_id, member_id)

Remove Workspace Member

Remove someone from a workspace.  Removes the membership only; nothing they created is affected.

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
    api_instance = invoicepdfs.WorkspacesApi(api_client)
    workspace_id = 'workspace_id_example' # str | The workspace's `id`, as returned when it was created or listed.
    member_id = 'member_id_example' # str | The workspace member's `id`, from the workspace's member list.

    try:
        # Remove Workspace Member
        api_response = api_instance.remove_workspace_member(workspace_id, member_id)
        print("The response of WorkspacesApi->remove_workspace_member:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspacesApi->remove_workspace_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **member_id** | **str**| The workspace member&#39;s &#x60;id&#x60;, from the workspace&#39;s member list. | 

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

# **update_workspace**
> WorkspaceResponse update_workspace(workspace_id, workspace_patch_request, idempotency_key=idempotency_key)

Update Workspace

Rename a workspace.  Only the fields you send are changed.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.workspace_patch_request import WorkspacePatchRequest
from invoicepdfs.models.workspace_response import WorkspaceResponse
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
    api_instance = invoicepdfs.WorkspacesApi(api_client)
    workspace_id = 'workspace_id_example' # str | The workspace's `id`, as returned when it was created or listed.
    workspace_patch_request = invoicepdfs.WorkspacePatchRequest() # WorkspacePatchRequest | 
    idempotency_key = 'idempotency_key_example' # str | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional)

    try:
        # Update Workspace
        api_response = api_instance.update_workspace(workspace_id, workspace_patch_request, idempotency_key=idempotency_key)
        print("The response of WorkspacesApi->update_workspace:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspacesApi->update_workspace: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **workspace_patch_request** | [**WorkspacePatchRequest**](WorkspacePatchRequest.md)|  | 
 **idempotency_key** | **str**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] 

### Return type

[**WorkspaceResponse**](WorkspaceResponse.md)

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

# **update_workspace_member**
> WorkspaceMemberOut update_workspace_member(workspace_id, member_id, workspace_member_patch_request)

Update Workspace Member

Change a member's role.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.workspace_member_out import WorkspaceMemberOut
from invoicepdfs.models.workspace_member_patch_request import WorkspaceMemberPatchRequest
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
    api_instance = invoicepdfs.WorkspacesApi(api_client)
    workspace_id = 'workspace_id_example' # str | The workspace's `id`, as returned when it was created or listed.
    member_id = 'member_id_example' # str | The workspace member's `id`, from the workspace's member list.
    workspace_member_patch_request = invoicepdfs.WorkspaceMemberPatchRequest() # WorkspaceMemberPatchRequest | 

    try:
        # Update Workspace Member
        api_response = api_instance.update_workspace_member(workspace_id, member_id, workspace_member_patch_request)
        print("The response of WorkspacesApi->update_workspace_member:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkspacesApi->update_workspace_member: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspace_id** | **str**| The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **member_id** | **str**| The workspace member&#39;s &#x60;id&#x60;, from the workspace&#39;s member list. | 
 **workspace_member_patch_request** | [**WorkspaceMemberPatchRequest**](WorkspaceMemberPatchRequest.md)|  | 

### Return type

[**WorkspaceMemberOut**](WorkspaceMemberOut.md)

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

