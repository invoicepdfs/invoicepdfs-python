# PaymentPatchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **str** | The amount received, as a decimal string in major units such as &#x60;53.10&#x60;: greater than zero, with at most two decimal places, the precision every document amount is calculated in. Anything else is refused with 422. Stored with two decimal places (&#x60;53.1&#x60; reads back as &#x60;53.10&#x60;). Its currency is always the invoice&#39;s, so none is sent. Recorded for your reference: the invoice&#39;s status and balance are not changed by it. | [optional] 
**paid_at** | **datetime** | When the payment was received, as an ISO 8601 date-time. A UTC offset is honoured: &#x60;18:30:00+02:00&#x60; is stored and returned as &#x60;16:30:00Z&#x60;. A date-time without an offset is taken as UTC. | [optional] 
**method** | **str** |  | [optional] 
**reference** | **str** |  | [optional] 
**notes** | **str** |  | [optional] 

## Example

```python
from invoicepdfs.models.payment_patch_request import PaymentPatchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentPatchRequest from a JSON string
payment_patch_request_instance = PaymentPatchRequest.from_json(json)
# print the JSON string representation of the object
print(PaymentPatchRequest.to_json())

# convert the object into a dict
payment_patch_request_dict = payment_patch_request_instance.to_dict()
# create an instance of PaymentPatchRequest from a dict
payment_patch_request_from_dict = PaymentPatchRequest.from_dict(payment_patch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


