# TaxRatePatchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The tax name a document line takes from this rate unless the line gives its own, such as &#x60;UK VAT 20%&#x60;. | [optional] 
**rate** | **str** | The rate as a percent in a decimal string: &#x60;20&#x60; is 20% and &#x60;8.375&#x60; is 8.375%, never &#x60;0.2&#x60;. Must be a finite number, zero or more, or it is refused with 422 here, by the same rule a document&#39;s calculation applies. A line that states its own rate uses that instead. | [optional] 
**inclusive** | **bool** | Whether the rate is already inside the unit price (true) or added on top of it (false). A line that states its own rate decides this itself. | [optional] 
**jurisdiction** | **str** |  | [optional] 
**is_active** | **bool** | false retires the rate: a document line that references it is then refused with 409. Documents already stored are unaffected. | [optional] 
**category** | [**TaxCategory**](TaxCategory.md) |  | [optional] 

## Example

```python
from invoicepdfs.models.tax_rate_patch_request import TaxRatePatchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of TaxRatePatchRequest from a JSON string
tax_rate_patch_request_instance = TaxRatePatchRequest.from_json(json)
# print the JSON string representation of the object
print(TaxRatePatchRequest.to_json())

# convert the object into a dict
tax_rate_patch_request_dict = tax_rate_patch_request_instance.to_dict()
# create an instance of TaxRatePatchRequest from a dict
tax_rate_patch_request_from_dict = TaxRatePatchRequest.from_dict(tax_rate_patch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


