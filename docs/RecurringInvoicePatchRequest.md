# RecurringInvoicePatchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**frequency** | **str** | How often an invoice is issued: &#x60;daily&#x60;, &#x60;weekly&#x60;, &#x60;monthly&#x60;, &#x60;quarterly&#x60; or &#x60;yearly&#x60;. The occurrence already scheduled is not moved; the new rhythm counts from it. | [optional] 
**interval** | **int** | Issue every N periods of the frequency: 2 with &#x60;monthly&#x60; is every other month. Counts from the occurrence already scheduled, which is not moved. | [optional] 
**end_date** | **date** |  | [optional] 
**max_occurrences** | **int** |  | [optional] 
**numbering_sequence_id** | **str** |  | [optional] 
**auto_finalize** | **bool** | true creates each generated invoice as &#x60;finalized&#x60; rather than &#x60;draft&#x60;. Nothing is emailed either way. | [optional] 
**invoice_template** | [**InvoiceDraftRequest**](InvoiceDraftRequest.md) |  | [optional] 

## Example

```python
from invoicepdfs.models.recurring_invoice_patch_request import RecurringInvoicePatchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RecurringInvoicePatchRequest from a JSON string
recurring_invoice_patch_request_instance = RecurringInvoicePatchRequest.from_json(json)
# print the JSON string representation of the object
print(RecurringInvoicePatchRequest.to_json())

# convert the object into a dict
recurring_invoice_patch_request_dict = recurring_invoice_patch_request_instance.to_dict()
# create an instance of RecurringInvoicePatchRequest from a dict
recurring_invoice_patch_request_from_dict = RecurringInvoicePatchRequest.from_dict(recurring_invoice_patch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


