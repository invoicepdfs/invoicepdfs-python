# DocumentIssueStep


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**step** | **str** |  | 
**outcome** | **str** |  | 
**reason** | **str** |  | [optional] 

## Example

```python
from invoicepdfs.models.document_issue_step import DocumentIssueStep

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentIssueStep from a JSON string
document_issue_step_instance = DocumentIssueStep.from_json(json)
# print the JSON string representation of the object
print(DocumentIssueStep.to_json())

# convert the object into a dict
document_issue_step_dict = document_issue_step_instance.to_dict()
# create an instance of DocumentIssueStep from a dict
document_issue_step_from_dict = DocumentIssueStep.from_dict(document_issue_step_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


