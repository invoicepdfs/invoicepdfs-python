# DocumentIssuePayee

The account the PDF tells the customer to pay: the document's own payment account if it states one, otherwise the business profile's.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_name** | **str** |  | [optional] 
**bank_name** | **str** |  | [optional] 
**iban** | **str** |  | [optional] 
**account_number** | **str** |  | [optional] 
**routing_number** | **str** |  | [optional] 
**swift** | **str** |  | [optional] 
**payment_url** | **str** |  | [optional] 

## Example

```python
from invoicepdfs.models.document_issue_payee import DocumentIssuePayee

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentIssuePayee from a JSON string
document_issue_payee_instance = DocumentIssuePayee.from_json(json)
# print the JSON string representation of the object
print(DocumentIssuePayee.to_json())

# convert the object into a dict
document_issue_payee_dict = document_issue_payee_instance.to_dict()
# create an instance of DocumentIssuePayee from a dict
document_issue_payee_from_dict = DocumentIssuePayee.from_dict(document_issue_payee_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


