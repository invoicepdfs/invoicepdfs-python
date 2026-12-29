# TemplateDetail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** | What the design looks like, in one line. | 
**category** | **str** | &#x60;basic&#x60; is plain on white paper; &#x60;colorful&#x60; has tinted paper or filled areas. | 
**colors** | **List[str]** | The colours it shows, the main one first. | 
**tags** | **List[str]** | Its typeface and layout, such as &#x60;serif&#x60;, &#x60;striped rows&#x60; or &#x60;side column&#x60;. | 
**preview_url** | **str** | A picture of a sample invoice in this design (WebP, 1000 pixels wide). Public. | 
**thumbnail_url** | **str** | The same picture, 400 pixels wide. Public. | 
**document_type** | **str** |  | [optional] [default to 'invoice']
**engine** | **str** |  | [optional] [default to 'html-css']
**config** | [**TemplateConfig**](TemplateConfig.md) |  | 

## Example

```python
from invoicepdfs.models.template_detail import TemplateDetail

# TODO update the JSON string below
json = "{}"
# create an instance of TemplateDetail from a JSON string
template_detail_instance = TemplateDetail.from_json(json)
# print the JSON string representation of the object
print(TemplateDetail.to_json())

# convert the object into a dict
template_detail_dict = template_detail_instance.to_dict()
# create an instance of TemplateDetail from a dict
template_detail_from_dict = TemplateDetail.from_dict(template_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


