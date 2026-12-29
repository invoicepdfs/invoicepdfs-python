# DocumentCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_type** | **str** | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title, numbering and lifecycle, not in the shape of the data. | [optional] [default to 'invoice']
**number** | **str** |  | [optional] 
**issue_date** | **date** | The date the document is issued, &#x60;YYYY-MM-DD&#x60;. | 
**due_date** | **date** |  | [optional] 
**currency** | **str** | Three-letter ISO 4217 code, such as &#x60;USD&#x60; or &#x60;EUR&#x60;. Every amount on the document is in this currency. | 
**locale** | **str** |  | [optional] 
**business_profile_id** | **str** | The &#x60;id&#x60; of the business profile to issue as (starts &#x60;biz_&#x60;): the seller printed on the document, or the buyer on a &#x60;purchase_order&#x60;, which you send to a supplier. An id not on your account is refused with 404. | 
**customer_id** | **str** | The &#x60;id&#x60; of the stored customer the document is addressed to (starts &#x60;cus_&#x60;): the buyer printed on the document, with their billing address, or the supplier on a &#x60;purchase_order&#x60;. An id not on your account is refused with 404. | 
**source_document_id** | **str** |  | [optional] 
**reason** | **str** |  | [optional] 
**ship_to** | [**PostalAddress**](PostalAddress.md) |  | [optional] 
**buyer_reference** | **str** |  | [optional] 
**tax_scheme** | **str** |  | [optional] 
**delivery_date** | **date** |  | [optional] 
**line_items** | [**List[StandardLineItemInput]**](StandardLineItemInput.md) | What is being billed, one entry per line: &#x60;name&#x60;, &#x60;quantity&#x60; and &#x60;unit_price&#x60; as decimal strings, with optional per-line taxes and discounts. Send prices only — every total is computed from these. | 
**discounts** | [**List[LineItemDiscountInput]**](LineItemDiscountInput.md) | Discounts on the whole document, each &#x60;percentage&#x60; or a &#x60;fixed&#x60; amount. They reduce the taxable value, spread across the lines in proportion, before tax. A discount on one line goes on that line item instead. | [optional] 
**shipping** | [**InvoiceShippingInput**](InvoiceShippingInput.md) |  | [optional] 
**notes** | [**List[InvoiceNoteInput]**](InvoiceNoteInput.md) | Free-text notes printed on the document, such as a thank-you. | [optional] 
**terms** | [**List[InvoiceTermInput]**](InvoiceTermInput.md) | Terms printed on the document, such as payment terms. | [optional] 
**custom_fields** | [**List[InvoiceCustomFieldInput]**](InvoiceCustomFieldInput.md) | Extra labelled values printed on the document, such as a PO number. | [optional] 
**payment** | [**InvoicePaymentInput**](InvoicePaymentInput.md) |  | [optional] 
**branding** | [**InvoiceBrandingInput**](InvoiceBrandingInput.md) |  | [optional] 
**branding_profile_id** | **str** |  | [optional] 
**template_id** | **str** |  | [optional] 

## Example

```python
from invoicepdfs.models.document_create_request import DocumentCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentCreateRequest from a JSON string
document_create_request_instance = DocumentCreateRequest.from_json(json)
# print the JSON string representation of the object
print(DocumentCreateRequest.to_json())

# convert the object into a dict
document_create_request_dict = document_create_request_instance.to_dict()
# create an instance of DocumentCreateRequest from a dict
document_create_request_from_dict = DocumentCreateRequest.from_dict(document_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


