# WebhookSecretOut

A webhook endpoint's new signing secret, from rotating it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**secret** | **str** |  | 
**secret_delivery** | **str** | Where the signing secret is: &#x60;response&#x60; — in &#x60;secret&#x60;, above; &#x60;dashboard&#x60; — withheld from a connector sign-in, and shown by rotating the secret on the dashboard&#39;s Webhooks page; &#x60;api_key&#x60; — withheld, and obtained by rotating it with an API key. | [optional] [default to 'response']
**secret_note** | **str** |  | [optional] 

## Example

```python
from invoicepdfs.models.webhook_secret_out import WebhookSecretOut

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookSecretOut from a JSON string
webhook_secret_out_instance = WebhookSecretOut.from_json(json)
# print the JSON string representation of the object
print(WebhookSecretOut.to_json())

# convert the object into a dict
webhook_secret_out_dict = webhook_secret_out_instance.to_dict()
# create an instance of WebhookSecretOut from a dict
webhook_secret_out_from_dict = WebhookSecretOut.from_dict(webhook_secret_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


