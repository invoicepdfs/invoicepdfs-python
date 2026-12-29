# DocumentTemplateRef


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Which design to print with: a built-in template such as &#x60;tpl_graphite&#x60; or &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template. One that does not exist prints with &#x60;tpl_graphite&#x60;, and &#x60;template_id&#x60; in the answer says so. | 
**version** | **int** |  | [optional] 

## Example

```python
from invoicepdfs.models.document_template_ref import DocumentTemplateRef

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentTemplateRef from a JSON string
document_template_ref_instance = DocumentTemplateRef.from_json(json)
# print the JSON string representation of the object
print(DocumentTemplateRef.to_json())

# convert the object into a dict
document_template_ref_dict = document_template_ref_instance.to_dict()
# create an instance of DocumentTemplateRef from a dict
document_template_ref_from_dict = DocumentTemplateRef.from_dict(document_template_ref_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


