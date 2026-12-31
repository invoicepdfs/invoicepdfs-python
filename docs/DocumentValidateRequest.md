# DocumentValidateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_type** | **str** | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title and labels, not in the shape of &#x60;data&#x60;. | [optional] [default to 'invoice']
**schema_version** | **str** | Accepted for compatibility and changes nothing: &#x60;1.0&#x60; is the only version. | [optional] [default to '1.0']
**data** | [**DocumentInvoiceDataInput**](DocumentInvoiceDataInput.md) |  | 

## Example

```python
from invoicepdfs.models.document_validate_request import DocumentValidateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentValidateRequest from a JSON string
document_validate_request_instance = DocumentValidateRequest.from_json(json)
# print the JSON string representation of the object
print(DocumentValidateRequest.to_json())

# convert the object into a dict
document_validate_request_dict = document_validate_request_instance.to_dict()
# create an instance of DocumentValidateRequest from a dict
document_validate_request_from_dict = DocumentValidateRequest.from_dict(document_validate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


