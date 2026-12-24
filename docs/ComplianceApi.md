# invoicepdfs.ComplianceApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**download_document_xml**](ComplianceApi.md#download_document_xml) | **GET** /api/v1/documents/{document_id}/xml | Download Document Xml
[**render_document_xml**](ComplianceApi.md#render_document_xml) | **POST** /api/v1/documents/xml | Render Document Xml
[**validate_compliance**](ComplianceApi.md#validate_compliance) | **POST** /api/v1/documents/validate-compliance | Validate Compliance


# **download_document_xml**
> str download_document_xml(document_id, profile)

Download Document Xml

The e-invoicing XML for a document already stored here.  Use it to get the file to send through a Peppol access point or to a German public buyer. The XML is only produced for a document that passes the `profile`'s check, the one `validate_compliance` runs on the document's `data`; warnings do not block.  Returns the XML itself (`application/xml`), named after the document number and profile. A document that fails the check is a 422 `compliance_failed` producing no XML, whose `details` list every fatal violation (`rule`, `path`, `message`, `severity`, `ruleset`). Any other 422 explains a refusal: an unknown `profile`, a document type with no e-invoice form, or a document that states no `tax_scheme`.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.ComplianceApi(api_client)
    document_id = 'document_id_example' # str | The document's `id`, as returned when it was created or listed.
    profile = 'peppol_bis_billing_3' # str | Which ruleset to write this against. No default: a document valid under one can be rejected by another, so the choice is the request.

    try:
        # Download Document Xml
        api_response = api_instance.download_document_xml(document_id, profile)
        print("The response of ComplianceApi->download_document_xml:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ComplianceApi->download_document_xml: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_id** | **str**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | 
 **profile** | **str**| Which ruleset to write this against. No default: a document valid under one can be rejected by another, so the choice is the request. | 

### Return type

**str**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/xml, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The stored document as XML, in the syntax the chosen profile is expressed in — UBL for Peppol BIS, CII for Factur-X. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **render_document_xml**
> str render_document_xml(document_compliance_request)

Render Document Xml

Produce the e-invoicing XML for a document supplied inline, without saving a document.  Use it to get the file to send through a Peppol access point or to a German public buyer. Takes the same body as `validate_compliance` and runs the same check: the XML is only produced for a document that passes it. Warnings do not block. For a document stored here, use `download_document_xml`.  The syntax follows from `profile` — UBL for Peppol BIS and `xrechnung_ubl`, CII for Factur-X and `xrechnung_cii` — so it is not a separate input.  Returns the XML itself (`application/xml`), named after the document number and profile. A document that fails the check is a 422 `compliance_failed` producing no XML, whose `details` list every fatal violation (`rule`, `path`, `message`, `severity`, `ruleset`). Any other 422 explains a refusal: an unknown `profile`, a `document_type` with no e-invoice form (invoices and credit notes have one), a document that states no `tax_scheme`, or invalid arithmetic.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_compliance_request import DocumentComplianceRequest
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.ComplianceApi(api_client)
    document_compliance_request = invoicepdfs.DocumentComplianceRequest() # DocumentComplianceRequest | 

    try:
        # Render Document Xml
        api_response = api_instance.render_document_xml(document_compliance_request)
        print("The response of ComplianceApi->render_document_xml:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ComplianceApi->render_document_xml: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_compliance_request** | [**DocumentComplianceRequest**](DocumentComplianceRequest.md)|  | 

### Return type

**str**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/xml, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The document as XML, in the syntax the chosen profile is expressed in — UBL for Peppol BIS, CII for Factur-X. |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_compliance**
> DocumentComplianceResponse validate_compliance(document_compliance_request)

Validate Compliance

Check a document against an e-invoicing ruleset, without rendering it or saving a document.  Use it before sending an e-invoice — Peppol, XRechnung, Factur-X — and before `render_document` with `format: facturx_pdf`, which refuses a document that fails. It costs no render and creates no document, so check every document. Like every API call, the request and response are kept in your account's API log. Takes the same body as `render_document_xml`, which produces the XML once this passes. For structure only, `validate_document` is cheaper.  Two tiers run. The mandatory-field check names a field of the request to change; Schematron then serializes the document and runs the published rules at the version in `ruleset_version` — the artefacts an access point runs — so a finding quotes the rule id a rejection notice would quote.  Returns `data`: `valid` (nothing fatal found), `fully_checked` (every ruleset ran), `rulesets` (what ran), `in_scope`, and `violations`, each with `rule`, `path`, `message`, `severity` and `ruleset`; warnings do not make a document invalid. An unknown `profile` is a 422 listing the valid ones, as is a body whose arithmetic is invalid.

### Example

* Bearer Authentication (HTTPBearer):

```python
import invoicepdfs
from invoicepdfs.models.document_compliance_request import DocumentComplianceRequest
from invoicepdfs.models.document_compliance_response import DocumentComplianceResponse
from invoicepdfs.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = invoicepdfs.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = invoicepdfs.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with invoicepdfs.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = invoicepdfs.ComplianceApi(api_client)
    document_compliance_request = invoicepdfs.DocumentComplianceRequest() # DocumentComplianceRequest | 

    try:
        # Validate Compliance
        api_response = api_instance.validate_compliance(document_compliance_request)
        print("The response of ComplianceApi->validate_compliance:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ComplianceApi->validate_compliance: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **document_compliance_request** | [**DocumentComplianceRequest**](DocumentComplianceRequest.md)|  | 

### Return type

[**DocumentComplianceResponse**](DocumentComplianceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

