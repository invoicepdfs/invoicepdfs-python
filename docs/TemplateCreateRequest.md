# TemplateCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | A name for the template, shown when templates are listed; it is not printed on documents. | 
**description** | **str** |  | [optional] 
**base_template_id** | **str** | The built-in design this template adjusts: &#x60;tpl_modern&#x60; (the default), &#x60;tpl_classic&#x60;, &#x60;tpl_minimal&#x60;, &#x60;tpl_bold&#x60;, &#x60;tpl_compact&#x60; or &#x60;tpl_refined&#x60;. Any other id is refused, and it cannot be changed later. | [optional] [default to 'tpl_modern']
**config** | [**TemplateConfig**](TemplateConfig.md) |  | [optional] 

## Example

```python
from invoicepdfs.models.template_create_request import TemplateCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of TemplateCreateRequest from a JSON string
template_create_request_instance = TemplateCreateRequest.from_json(json)
# print the JSON string representation of the object
print(TemplateCreateRequest.to_json())

# convert the object into a dict
template_create_request_dict = template_create_request_instance.to_dict()
# create an instance of TemplateCreateRequest from a dict
template_create_request_from_dict = TemplateCreateRequest.from_dict(template_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


