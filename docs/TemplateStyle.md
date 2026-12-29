# TemplateStyle

Layout settings. A setting left out keeps the template's own.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**heading_font** | **str** |  | [optional] 
**palette** | **str** |  | [optional] 
**page_color** | **str** |  | [optional] 
**panel_color** | **str** |  | [optional] 
**header_color** | **str** |  | [optional] 
**footer_color** | **str** |  | [optional] 
**stripe_colors** | **List[str]** |  | [optional] 
**header** | **str** |  | [optional] 
**footer** | **str** |  | [optional] 
**parties** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**title_side** | **str** |  | [optional] 
**table** | **str** |  | [optional] 
**total** | **str** |  | [optional] 
**corners** | **str** |  | [optional] 
**density** | **str** |  | [optional] 
**date_format** | **str** |  | [optional] 
**group_thousands** | **bool** |  | [optional] 

## Example

```python
from invoicepdfs.models.template_style import TemplateStyle

# TODO update the JSON string below
json = "{}"
# create an instance of TemplateStyle from a JSON string
template_style_instance = TemplateStyle.from_json(json)
# print the JSON string representation of the object
print(TemplateStyle.to_json())

# convert the object into a dict
template_style_dict = template_style_instance.to_dict()
# create an instance of TemplateStyle from a dict
template_style_from_dict = TemplateStyle.from_dict(template_style_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


