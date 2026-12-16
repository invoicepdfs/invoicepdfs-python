# invoicepdfs.AuditLogApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_audit_event**](AuditLogApi.md#get_audit_event) | **GET** /api/v1/audit-events/{audit_event_id} | Get Audit Event
[**list_audit_events**](AuditLogApi.md#list_audit_events) | **GET** /api/v1/audit-events | List Audit Events


# **get_audit_event**
> AuditEventResponse get_audit_event(audit_event_id)

Get Audit Event

One audit event by id.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.audit_event_response import AuditEventResponse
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
    api_instance = invoicepdfs.AuditLogApi(api_client)
    audit_event_id = 'audit_event_id_example' # str | The audit event's `id`, from the audit event list.

    try:
        # Get Audit Event
        api_response = api_instance.get_audit_event(audit_event_id)
        print("The response of AuditLogApi->get_audit_event:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuditLogApi->get_audit_event: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **audit_event_id** | **str**| The audit event&#39;s &#x60;id&#x60;, from the audit event list. | 

### Return type

[**AuditEventResponse**](AuditEventResponse.md)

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

# **list_audit_events**
> AuditEventsListResponse list_audit_events(limit=limit, cursor=cursor, action=action, resource_type=resource_type, resource_id=resource_id)

List Audit Events

Who changed what on this account, newest first.  Filter by `action`, `resource_type` and `resource_id` to follow a single object's history.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.audit_events_list_response import AuditEventsListResponse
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
    api_instance = invoicepdfs.AuditLogApi(api_client)
    limit = 50 # int | How many items to return in this page. Fewer come back on the last page. (optional) (default to 50)
    cursor = 'cursor_example' # str | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional)
    action = 'action_example' # str | Only events with this action, such as `customer.created` or `api_key.revoked`. (optional)
    resource_type = 'resource_type_example' # str | Only events about this kind of object, such as `customer`. (optional)
    resource_id = 'resource_id_example' # str | Only events about the object with this `id`. (optional)

    try:
        # List Audit Events
        api_response = api_instance.list_audit_events(limit=limit, cursor=cursor, action=action, resource_type=resource_type, resource_id=resource_id)
        print("The response of AuditLogApi->list_audit_events:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuditLogApi->list_audit_events: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50]
 **cursor** | **str**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] 
 **action** | **str**| Only events with this action, such as &#x60;customer.created&#x60; or &#x60;api_key.revoked&#x60;. | [optional] 
 **resource_type** | **str**| Only events about this kind of object, such as &#x60;customer&#x60;. | [optional] 
 **resource_id** | **str**| Only events about the object with this &#x60;id&#x60;. | [optional] 

### Return type

[**AuditEventsListResponse**](AuditEventsListResponse.md)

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

