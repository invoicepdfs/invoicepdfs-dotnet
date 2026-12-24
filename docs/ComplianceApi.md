# InvoicePDFs.Api.ComplianceApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**DownloadDocumentXml**](ComplianceApi.md#downloaddocumentxml) | **GET** /api/v1/documents/{document_id}/xml | Download Document Xml |
| [**RenderDocumentXml**](ComplianceApi.md#renderdocumentxml) | **POST** /api/v1/documents/xml | Render Document Xml |
| [**ValidateCompliance**](ComplianceApi.md#validatecompliance) | **POST** /api/v1/documents/validate-compliance | Validate Compliance |

<a id="downloaddocumentxml"></a>
# **DownloadDocumentXml**
> string DownloadDocumentXml (string documentId, string profile)

Download Document Xml

The e-invoicing XML for a document already stored here.  Use it to get the file to send through a Peppol access point or to a German public buyer. The XML is only produced for a document that passes the `profile`'s check, the one `validate_compliance` runs on the document's `data`; warnings do not block.  Returns the XML itself (`application/xml`), named after the document number and profile. A document that fails the check is a 422 `compliance_failed` producing no XML, whose `details` list every fatal violation (`rule`, `path`, `message`, `severity`, `ruleset`). Any other 422 explains a refusal: an unknown `profile`, a document type with no e-invoice form, or a document that states no `tax_scheme`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class DownloadDocumentXmlExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new ComplianceApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.
            var profile = peppol_bis_billing_3;  // string | Which ruleset to write this against. No default: a document valid under one can be rejected by another, so the choice is the request.

            try
            {
                // Download Document Xml
                string result = apiInstance.DownloadDocumentXml(documentId, profile);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ComplianceApi.DownloadDocumentXml: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DownloadDocumentXmlWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Download Document Xml
    ApiResponse<string> response = apiInstance.DownloadDocumentXmlWithHttpInfo(documentId, profile);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling ComplianceApi.DownloadDocumentXmlWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **profile** | **string** | Which ruleset to write this against. No default: a document valid under one can be rejected by another, so the choice is the request. |  |

### Return type

**string**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/xml, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The stored document as XML, in the syntax the chosen profile is expressed in — UBL for Peppol BIS, CII for Factur-X. |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="renderdocumentxml"></a>
# **RenderDocumentXml**
> string RenderDocumentXml (DocumentComplianceRequest documentComplianceRequest)

Render Document Xml

Produce the e-invoicing XML for a document supplied inline, without saving a document.  Use it to get the file to send through a Peppol access point or to a German public buyer. Takes the same body as `validate_compliance` and runs the same check: the XML is only produced for a document that passes it. Warnings do not block. For a document stored here, use `download_document_xml`.  The syntax follows from `profile` — UBL for Peppol BIS and `xrechnung_ubl`, CII for Factur-X and `xrechnung_cii` — so it is not a separate input.  Returns the XML itself (`application/xml`), named after the document number and profile. A document that fails the check is a 422 `compliance_failed` producing no XML, whose `details` list every fatal violation (`rule`, `path`, `message`, `severity`, `ruleset`). Any other 422 explains a refusal: an unknown `profile`, a `document_type` with no e-invoice form (invoices and credit notes have one), a document that states no `tax_scheme`, or invalid arithmetic.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class RenderDocumentXmlExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new ComplianceApi(config);
            var documentComplianceRequest = new DocumentComplianceRequest(); // DocumentComplianceRequest | 

            try
            {
                // Render Document Xml
                string result = apiInstance.RenderDocumentXml(documentComplianceRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ComplianceApi.RenderDocumentXml: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the RenderDocumentXmlWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Render Document Xml
    ApiResponse<string> response = apiInstance.RenderDocumentXmlWithHttpInfo(documentComplianceRequest);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling ComplianceApi.RenderDocumentXmlWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentComplianceRequest** | [**DocumentComplianceRequest**](DocumentComplianceRequest.md) |  |  |

### Return type

**string**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/xml, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The document as XML, in the syntax the chosen profile is expressed in — UBL for Peppol BIS, CII for Factur-X. |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="validatecompliance"></a>
# **ValidateCompliance**
> DocumentComplianceResponse ValidateCompliance (DocumentComplianceRequest documentComplianceRequest)

Validate Compliance

Check a document against an e-invoicing ruleset, without rendering it or saving a document.  Use it before sending an e-invoice — Peppol, XRechnung, Factur-X — and before `render_document` with `format: facturx_pdf`, which refuses a document that fails. It costs no render and creates no document, so check every document. Like every API call, the request and response are kept in your account's API log. Takes the same body as `render_document_xml`, which produces the XML once this passes. For structure only, `validate_document` is cheaper.  Two tiers run. The mandatory-field check names a field of the request to change; Schematron then serializes the document and runs the published rules at the version in `ruleset_version` — the artefacts an access point runs — so a finding quotes the rule id a rejection notice would quote.  Returns `data`: `valid` (nothing fatal found), `fully_checked` (every ruleset ran), `rulesets` (what ran), `in_scope`, and `violations`, each with `rule`, `path`, `message`, `severity` and `ruleset`; warnings do not make a document invalid. An unknown `profile` is a 422 listing the valid ones, as is a body whose arithmetic is invalid.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class ValidateComplianceExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new ComplianceApi(config);
            var documentComplianceRequest = new DocumentComplianceRequest(); // DocumentComplianceRequest | 

            try
            {
                // Validate Compliance
                DocumentComplianceResponse result = apiInstance.ValidateCompliance(documentComplianceRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ComplianceApi.ValidateCompliance: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ValidateComplianceWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Validate Compliance
    ApiResponse<DocumentComplianceResponse> response = apiInstance.ValidateComplianceWithHttpInfo(documentComplianceRequest);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling ComplianceApi.ValidateComplianceWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentComplianceRequest** | [**DocumentComplianceRequest**](DocumentComplianceRequest.md) |  |  |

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
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

