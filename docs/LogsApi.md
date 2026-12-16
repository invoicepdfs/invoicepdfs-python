# invoicepdfs.LogsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_logs**](LogsApi.md#list_logs) | **GET** /api/v1/logs | List Logs


# **list_logs**
> ApiRequestLogsListResponse list_logs(status=status, limit=limit)

List Logs

Recent API requests made with your keys, newest first.  Method, path, status, duration and the request and response bodies, so you can see what an integration actually sent rather than what it meant to.  Filter to `success` or `error` with `status`. How long these are kept depends on the plan — `get_usage_limits` reports the retention.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.api_request_logs_list_response import ApiRequestLogsListResponse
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
    api_instance = invoicepdfs.LogsApi(api_client)
    status = '' # str | `success` for requests answered below 400, `error` for 400 and above. Omit it for both. (optional) (default to '')
    limit = 100 # int | How many items to return in this page. Fewer come back on the last page. (optional) (default to 100)

    try:
        # List Logs
        api_response = api_instance.list_logs(status=status, limit=limit)
        print("The response of LogsApi->list_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LogsApi->list_logs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **str**| &#x60;success&#x60; for requests answered below 400, &#x60;error&#x60; for 400 and above. Omit it for both. | [optional] [default to &#39;&#39;]
 **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 100]

### Return type

[**ApiRequestLogsListResponse**](ApiRequestLogsListResponse.md)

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

