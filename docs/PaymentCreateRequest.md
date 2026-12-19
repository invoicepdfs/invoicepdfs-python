# PaymentCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **str** | The amount received, as a decimal string in major units such as &#x60;53.10&#x60;: greater than zero, with at most two decimal places, the precision every document amount is calculated in. Anything else is refused with 422. Stored with two decimal places (&#x60;53.1&#x60; reads back as &#x60;53.10&#x60;). Its currency is always the invoice&#39;s, so none is sent. Recorded for your reference: the invoice&#39;s status and balance are not changed by it. | 
**paid_at** | **datetime** | When the payment was received, as an ISO 8601 date-time. A UTC offset is honoured: &#x60;18:30:00+02:00&#x60; is stored and returned as &#x60;16:30:00Z&#x60;. A date-time without an offset is taken as UTC. | 
**method** | **str** |  | [optional] 
**reference** | **str** |  | [optional] 
**notes** | **str** |  | [optional] 

## Example

```python
from invoicepdfs.models.payment_create_request import PaymentCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentCreateRequest from a JSON string
payment_create_request_instance = PaymentCreateRequest.from_json(json)
# print the JSON string representation of the object
print(PaymentCreateRequest.to_json())

# convert the object into a dict
payment_create_request_dict = payment_create_request_instance.to_dict()
# create an instance of PaymentCreateRequest from a dict
payment_create_request_from_dict = PaymentCreateRequest.from_dict(payment_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


