# NumberingSequencePatchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | A label for the sequence, shown when sequences are listed; it is not part of the numbers. | [optional] 
**prefix** | **str** | Text at the start of every number, before the date part and counter, such as &#x60;INV-&#x60;. | [optional] 
**date_pattern** | **str** | Text between the prefix and the counter, in which &#x60;{YYYY}&#x60;, &#x60;{YY}&#x60; and &#x60;{MM}&#x60; (braces optional) become the UTC year or month the number is issued in; empty for no date part. | [optional] 
**padding** | **int** | The counter&#39;s minimum number of digits, padded with leading zeros: 5 prints 13 as &#x60;00013&#x60;. | [optional] 
**next_number** | **int** | The counter value the next number is built from. The first number a sequence issues uses it as given, whatever &#x60;reset&#x60; is, so a sequence can continue another system&#39;s numbering (&#x60;1001&#x60;). Moving it backwards can reissue a number already used. | [optional] 
**reset** | **str** | When the counter returns to 1: &#x60;never&#x60;, &#x60;yearly&#x60; or &#x60;monthly&#x60;. A reset happens on the first number of a new year or month after a number was issued in an earlier one; it never overrides the &#x60;next_number&#x60; a sequence starts from. | [optional] 

## Example

```python
from invoicepdfs.models.numbering_sequence_patch_request import NumberingSequencePatchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of NumberingSequencePatchRequest from a JSON string
numbering_sequence_patch_request_instance = NumberingSequencePatchRequest.from_json(json)
# print the JSON string representation of the object
print(NumberingSequencePatchRequest.to_json())

# convert the object into a dict
numbering_sequence_patch_request_dict = numbering_sequence_patch_request_instance.to_dict()
# create an instance of NumberingSequencePatchRequest from a dict
numbering_sequence_patch_request_from_dict = NumberingSequencePatchRequest.from_dict(numbering_sequence_patch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


