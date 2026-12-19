# BatchItemInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**external_id** | **str** |  | [optional] 
**document_type** | **str** |  | [optional] [default to 'invoice']
**data** | **Dict[str, object]** | The whole document inline, the same object &#x60;data&#x60; is when rendering one document: &#x60;invoice_number&#x60;, &#x60;issue_date&#x60;, &#x60;currency&#x60;, the &#x60;seller&#x60; and &#x60;buyer&#x60;, and &#x60;line_items&#x60;. Checked when the batch is submitted; an invalid item refuses the whole batch with 422. | 

## Example

```python
from invoicepdfs.models.batch_item_input import BatchItemInput

# TODO update the JSON string below
json = "{}"
# create an instance of BatchItemInput from a JSON string
batch_item_input_instance = BatchItemInput.from_json(json)
# print the JSON string representation of the object
print(BatchItemInput.to_json())

# convert the object into a dict
batch_item_input_dict = batch_item_input_instance.to_dict()
# create an instance of BatchItemInput from a dict
batch_item_input_from_dict = BatchItemInput.from_dict(batch_item_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


