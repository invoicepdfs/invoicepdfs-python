# DocumentIssueOut


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document** | [**DocumentOut**](DocumentOut.md) |  | 
**render** | [**RenderOut**](RenderOut.md) |  | 
**delivery** | [**DeliveryOut**](DeliveryOut.md) |  | [optional] 
**emailed** | **bool** | True only when an email was queued by this call. | 
**payee** | [**DocumentIssuePayee**](DocumentIssuePayee.md) |  | [optional] 
**steps** | [**List[DocumentIssueStep]**](DocumentIssueStep.md) |  | 

## Example

```python
from invoicepdfs.models.document_issue_out import DocumentIssueOut

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentIssueOut from a JSON string
document_issue_out_instance = DocumentIssueOut.from_json(json)
# print the JSON string representation of the object
print(DocumentIssueOut.to_json())

# convert the object into a dict
document_issue_out_dict = document_issue_out_instance.to_dict()
# create an instance of DocumentIssueOut from a dict
document_issue_out_from_dict = DocumentIssueOut.from_dict(document_issue_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


