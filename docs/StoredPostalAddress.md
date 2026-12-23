# StoredPostalAddress

An address as saved. One stored before codes were enforced may carry a name.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**line1** | **str** |  | 
**line2** | **str** |  | [optional] 
**city** | **str** |  | [optional] 
**state** | **str** |  | [optional] 
**postal_code** | **str** |  | [optional] 
**country** | **str** |  | [optional] 

## Example

```python
from invoicepdfs.models.stored_postal_address import StoredPostalAddress

# TODO update the JSON string below
json = "{}"
# create an instance of StoredPostalAddress from a JSON string
stored_postal_address_instance = StoredPostalAddress.from_json(json)
# print the JSON string representation of the object
print(StoredPostalAddress.to_json())

# convert the object into a dict
stored_postal_address_dict = stored_postal_address_instance.to_dict()
# create an instance of StoredPostalAddress from a dict
stored_postal_address_from_dict = StoredPostalAddress.from_dict(stored_postal_address_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


