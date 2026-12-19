# DocumentIssueResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**DocumentIssueOut**](DocumentIssueOut.md) |  | 

## Example

```python
from invoicepdfs.models.document_issue_response import DocumentIssueResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentIssueResponse from a JSON string
document_issue_response_instance = DocumentIssueResponse.from_json(json)
# print the JSON string representation of the object
print(DocumentIssueResponse.to_json())

# convert the object into a dict
document_issue_response_dict = document_issue_response_instance.to_dict()
# create an instance of DocumentIssueResponse from a dict
document_issue_response_from_dict = DocumentIssueResponse.from_dict(document_issue_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


