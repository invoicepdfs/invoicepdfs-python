# BusinessProfileOut


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**legal_name** | **str** | Your registered company name. Printed as the seller&#39;s legal name, and as the name too unless &#x60;display_name&#x60; is set. | 
**display_name** | **str** |  | [optional] 
**contact_name** | **str** |  | [optional] 
**email** | **str** |  | [optional] 
**phone** | **str** |  | [optional] 
**website** | **str** |  | [optional] 
**tax_id** | **str** |  | [optional] 
**address** | [**StoredPostalAddress**](StoredPostalAddress.md) |  | [optional] 
**bank_account** | [**InvoiceBankAccountInput**](InvoiceBankAccountInput.md) |  | [optional] 
**electronic_address** | [**ElectronicAddress**](ElectronicAddress.md) |  | [optional] 
**default_currency** | **str** |  | [optional] 
**default_locale** | **str** |  | [optional] 
**default_timezone** | **str** |  | [optional] 
**logo_file_id** | **str** |  | [optional] 
**id** | **str** |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from invoicepdfs.models.business_profile_out import BusinessProfileOut

# TODO update the JSON string below
json = "{}"
# create an instance of BusinessProfileOut from a JSON string
business_profile_out_instance = BusinessProfileOut.from_json(json)
# print the JSON string representation of the object
print(BusinessProfileOut.to_json())

# convert the object into a dict
business_profile_out_dict = business_profile_out_instance.to_dict()
# create an instance of BusinessProfileOut from a dict
business_profile_out_from_dict = BusinessProfileOut.from_dict(business_profile_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


