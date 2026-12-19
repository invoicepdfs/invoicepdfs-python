# NumberingSequenceCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | A label for the sequence, shown when sequences are listed; it is not part of the numbers. | 
**document_type** | **str** | The document type this sequence numbers. A document created without a &#x60;number&#x60; takes its number from the oldest sequence of its type. | [optional] [default to 'invoice']
**prefix** | **str** | Text at the start of every number, before the date part and counter, such as &#x60;INV-&#x60;. | [optional] [default to 'INV-']
**date_pattern** | **str** | Text between the prefix and the counter, in which &#x60;{YYYY}&#x60;, &#x60;{YY}&#x60; and &#x60;{MM}&#x60; (braces optional) become the UTC year or month the number is issued in; empty for no date part. | [optional] [default to '{YYYY}-']
**padding** | **int** | The counter&#39;s minimum number of digits, padded with leading zeros: 5 prints 13 as &#x60;00013&#x60;. | [optional] [default to 5]
**next_number** | **int** | The counter the next number uses. A &#x60;yearly&#x60; or &#x60;monthly&#x60; sequence restarts at 1 at its first number in each new period, and that includes its very first number, so a start other than 1 holds only with &#x60;reset&#x60; set to &#x60;never&#x60;. | [optional] [default to 1]
**reset** | **str** | When the counter restarts at 1: &#x60;never&#x60;, &#x60;yearly&#x60; at the first number of each UTC calendar year, or &#x60;monthly&#x60; at the first number of each UTC month. | [optional] [default to 'yearly']

## Example

```python
from invoicepdfs.models.numbering_sequence_create_request import NumberingSequenceCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of NumberingSequenceCreateRequest from a JSON string
numbering_sequence_create_request_instance = NumberingSequenceCreateRequest.from_json(json)
# print the JSON string representation of the object
print(NumberingSequenceCreateRequest.to_json())

# convert the object into a dict
numbering_sequence_create_request_dict = numbering_sequence_create_request_instance.to_dict()
# create an instance of NumberingSequenceCreateRequest from a dict
numbering_sequence_create_request_from_dict = NumberingSequenceCreateRequest.from_dict(numbering_sequence_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


