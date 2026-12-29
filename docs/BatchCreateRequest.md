# BatchCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operation** | **str** | What to do with each item: &#x60;render&#x60;, the only value, makes one PDF per item. | [optional] [default to 'render']
**items** | [**List[BatchItemInput]**](BatchItemInput.md) | The documents to render, 1 to 500. Each one that renders becomes one PDF in the batch&#39;s ZIP, named after its &#x60;external_id&#x60;, or its item id when it has none. | 
**template_id** | **str** | The template every item renders with: a built-in id such as &#x60;tpl_graphite&#x60; (the default) or one of your &#x60;ctpl_&#x60; templates. One that does not exist prints with &#x60;tpl_graphite&#x60;, and &#x60;template_id&#x60; in the answer says so. | [optional] [default to 'tpl_graphite']
**template_version** | **int** |  | [optional] 
**output** | [**BatchOutputOptions**](BatchOutputOptions.md) |  | [optional] 

## Example

```python
from invoicepdfs.models.batch_create_request import BatchCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BatchCreateRequest from a JSON string
batch_create_request_instance = BatchCreateRequest.from_json(json)
# print the JSON string representation of the object
print(BatchCreateRequest.to_json())

# convert the object into a dict
batch_create_request_dict = batch_create_request_instance.to_dict()
# create an instance of BatchCreateRequest from a dict
batch_create_request_from_dict = BatchCreateRequest.from_dict(batch_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


