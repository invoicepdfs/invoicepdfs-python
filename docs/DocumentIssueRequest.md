# DocumentIssueRequest

Finalize, render and (if `email` is given) email a document, in one call.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | [**DeliveryEmail**](DeliveryEmail.md) |  | 
**render** | [**DocumentRenderOptions**](DocumentRenderOptions.md) |  | [optional] 

## Example

```python
from invoicepdfs.models.document_issue_request import DocumentIssueRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentIssueRequest from a JSON string
document_issue_request_instance = DocumentIssueRequest.from_json(json)
# print the JSON string representation of the object
print(DocumentIssueRequest.to_json())

# convert the object into a dict
document_issue_request_dict = document_issue_request_instance.to_dict()
# create an instance of DocumentIssueRequest from a dict
document_issue_request_from_dict = DocumentIssueRequest.from_dict(document_issue_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


