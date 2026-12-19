# DeliveryEmail

Who an email goes to and what it says. `send_document` and `issue_document` both take it, so both are held to the same limits.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**to** | **List[str]** | Recipient email addresses. Not taken from the customer record, so pass the customer&#39;s email here. &#x60;to&#x60;, &#x60;cc&#x60; and &#x60;bcc&#x60; together hold at most 10 addresses. | 
**cc** | **List[str]** | Addresses to copy. | [optional] 
**bcc** | **List[str]** | Addresses to copy unseen. | [optional] 
**subject** | **str** |  | [optional] 
**message** | **str** |  | [optional] 

## Example

```python
from invoicepdfs.models.delivery_email import DeliveryEmail

# TODO update the JSON string below
json = "{}"
# create an instance of DeliveryEmail from a JSON string
delivery_email_instance = DeliveryEmail.from_json(json)
# print the JSON string representation of the object
print(DeliveryEmail.to_json())

# convert the object into a dict
delivery_email_dict = delivery_email_instance.to_dict()
# create an instance of DeliveryEmail from a dict
delivery_email_from_dict = DeliveryEmail.from_dict(delivery_email_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


