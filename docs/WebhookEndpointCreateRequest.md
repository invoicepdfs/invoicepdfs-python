# WebhookEndpointCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | A public https:// URL. Private and local addresses are refused. | 
**description** | **str** |  | [optional] 
**events** | **List[str]** | Event types this endpoint receives, or &#x60;*&#x60; for all of them. Valid names: &#x60;document.created&#x60;, &#x60;document.finalized&#x60;, &#x60;document.sent&#x60;, &#x60;document.paid&#x60;, &#x60;document.unpaid&#x60;, &#x60;document.voided&#x60;, &#x60;document.archived&#x60;, &#x60;document.restored&#x60;, &#x60;render.queued&#x60;, &#x60;render.completed&#x60;, &#x60;render.failed&#x60;, &#x60;batch.completed&#x60;, &#x60;batch.failed&#x60;, &#x60;delivery.sent&#x60;, &#x60;delivery.failed&#x60;, &#x60;recurring_invoice.invoice_generated&#x60;. At least one is required: an empty list, an endpoint that would never receive anything, is refused with 422, as is an unknown name. To stop deliveries for a while, set &#x60;is_active&#x60; to false. Names from before the current list are accepted and stored as their current form (&#x60;invoice.paid&#x60; becomes &#x60;document.paid&#x60;, &#x60;document.void&#x60; becomes &#x60;document.voided&#x60;). | 

## Example

```python
from invoicepdfs.models.webhook_endpoint_create_request import WebhookEndpointCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookEndpointCreateRequest from a JSON string
webhook_endpoint_create_request_instance = WebhookEndpointCreateRequest.from_json(json)
# print the JSON string representation of the object
print(WebhookEndpointCreateRequest.to_json())

# convert the object into a dict
webhook_endpoint_create_request_dict = webhook_endpoint_create_request_instance.to_dict()
# create an instance of WebhookEndpointCreateRequest from a dict
webhook_endpoint_create_request_from_dict = WebhookEndpointCreateRequest.from_dict(webhook_endpoint_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


