# WebhookEndpointCreatedOut

A newly created endpoint, including its signing secret.  The only time the secret is returned. Store it now: reading or listing endpoints never includes it, and the only way to obtain another is to rotate, which invalidates this one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**url** | **str** |  | 
**description** | **str** |  | [optional] 
**events** | **List[str]** |  | 
**is_active** | **bool** |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 
**secret** | **str** |  | 
**secret_delivery** | **str** | Where the signing secret is: &#x60;response&#x60; — in &#x60;secret&#x60;, above; &#x60;dashboard&#x60; — withheld from a connector sign-in, and shown by rotating the secret on the dashboard&#39;s Webhooks page; &#x60;api_key&#x60; — withheld, and obtained by rotating it with an API key. | [optional] [default to 'response']
**secret_note** | **str** |  | [optional] 

## Example

```python
from invoicepdfs.models.webhook_endpoint_created_out import WebhookEndpointCreatedOut

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookEndpointCreatedOut from a JSON string
webhook_endpoint_created_out_instance = WebhookEndpointCreatedOut.from_json(json)
# print the JSON string representation of the object
print(WebhookEndpointCreatedOut.to_json())

# convert the object into a dict
webhook_endpoint_created_out_dict = webhook_endpoint_created_out_instance.to_dict()
# create an instance of WebhookEndpointCreatedOut from a dict
webhook_endpoint_created_out_from_dict = WebhookEndpointCreatedOut.from_dict(webhook_endpoint_created_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


