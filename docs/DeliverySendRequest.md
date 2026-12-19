# DeliverySendRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**to** | **List[str]** | Recipient email addresses. Not taken from the customer record, so pass the customer&#39;s email here. &#x60;to&#x60;, &#x60;cc&#x60; and &#x60;bcc&#x60; together hold at most 10 addresses. | 
**cc** | **List[str]** | Addresses to copy. | [optional] 
**bcc** | **List[str]** | Addresses to copy unseen. | [optional] 
**subject** | **str** |  | [optional] 
**message** | **str** |  | [optional] 
**attach_pdf** | **bool** | Attach the document&#39;s final PDF: the newest render since it was finalized, or one made now. false sends the email without it. Files attached to the document go with the email either way. | [optional] [default to True]

## Example

```python
from invoicepdfs.models.delivery_send_request import DeliverySendRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeliverySendRequest from a JSON string
delivery_send_request_instance = DeliverySendRequest.from_json(json)
# print the JSON string representation of the object
print(DeliverySendRequest.to_json())

# convert the object into a dict
delivery_send_request_dict = delivery_send_request_instance.to_dict()
# create an instance of DeliverySendRequest from a dict
delivery_send_request_from_dict = DeliverySendRequest.from_dict(delivery_send_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


