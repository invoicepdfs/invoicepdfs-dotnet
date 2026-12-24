# InvoicePDFs.Api.DocumentsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**ArchiveDocument**](DocumentsApi.md#archivedocument) | **POST** /api/v1/documents/{document_id}/archive | Archive Document |
| [**CalculateDocument**](DocumentsApi.md#calculatedocument) | **POST** /api/v1/documents/calculate | Calculate Document |
| [**CreateDocument**](DocumentsApi.md#createdocument) | **POST** /api/v1/documents | Create Document |
| [**CreateDocumentRender**](DocumentsApi.md#createdocumentrender) | **POST** /api/v1/documents/{document_id}/renders | Create Document Render |
| [**DeleteDocument**](DocumentsApi.md#deletedocument) | **DELETE** /api/v1/documents/{document_id} | Delete Document |
| [**DuplicateDocument**](DocumentsApi.md#duplicatedocument) | **POST** /api/v1/documents/{document_id}/duplicate | Duplicate Document |
| [**FinalizeDocument**](DocumentsApi.md#finalizedocument) | **POST** /api/v1/documents/{document_id}/finalize | Finalize Document |
| [**GetDocument**](DocumentsApi.md#getdocument) | **GET** /api/v1/documents/{document_id} | Get Document |
| [**IssueDocument**](DocumentsApi.md#issuedocument) | **POST** /api/v1/documents/{document_id}/issue | Issue Document |
| [**ListDocumentDeliveries**](DocumentsApi.md#listdocumentdeliveries) | **GET** /api/v1/documents/{document_id}/deliveries | List Document Deliveries |
| [**ListDocuments**](DocumentsApi.md#listdocuments) | **GET** /api/v1/documents | List Documents |
| [**MarkPaid**](DocumentsApi.md#markpaid) | **POST** /api/v1/documents/{document_id}/mark-paid | Mark Paid |
| [**MarkSent**](DocumentsApi.md#marksent) | **POST** /api/v1/documents/{document_id}/mark-sent | Mark Sent |
| [**MarkUnpaid**](DocumentsApi.md#markunpaid) | **POST** /api/v1/documents/{document_id}/mark-unpaid | Mark Unpaid |
| [**RenderDocument**](DocumentsApi.md#renderdocument) | **POST** /api/v1/documents/render | Render Document |
| [**RestoreDocument**](DocumentsApi.md#restoredocument) | **POST** /api/v1/documents/{document_id}/restore | Restore Document |
| [**SendDocument**](DocumentsApi.md#senddocument) | **POST** /api/v1/documents/{document_id}/send | Send Document |
| [**UpdateDocument**](DocumentsApi.md#updatedocument) | **PATCH** /api/v1/documents/{document_id} | Update Document |
| [**ValidateDocument**](DocumentsApi.md#validatedocument) | **POST** /api/v1/documents/validate | Validate Document |
| [**VoidDocument**](DocumentsApi.md#voiddocument) | **POST** /api/v1/documents/{document_id}/void | Void Document |

<a id="archivedocument"></a>
# **ArchiveDocument**
> DocumentResponse ArchiveDocument (string documentId)

Archive Document

Move a document out of the active list.  Archiving hides a document from the default listing without destroying it; `restore_document` brings it back. Drafts are deleted rather than archived.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class ArchiveDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.

            try
            {
                // Archive Document
                DocumentResponse result = apiInstance.ArchiveDocument(documentId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.ArchiveDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ArchiveDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Archive Document
    ApiResponse<DocumentResponse> response = apiInstance.ArchiveDocumentWithHttpInfo(documentId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.ArchiveDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="calculatedocument"></a>
# **CalculateDocument**
> DocumentCalculateResponse CalculateDocument (DocumentCalculateRequest documentCalculateRequest)

Calculate Document

Compute a document's totals without saving or rendering it.  Use it to show or check a figure before committing to a document — a checkout total, or a sanity check of tax and discounts. It costs no render and creates no document. Like every API call, the request and response are kept in your account's API log. Takes the same body as `render_document`, minus the template and output options.  Returns `data.calculation`: `subtotal`, `discount_total`, `document_discount_total`, `tax_total`, `shipping_total` and `total`, each with its currency — the same figures a render prints. Invalid input is a 422 naming the field.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class CalculateDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentCalculateRequest = new DocumentCalculateRequest(); // DocumentCalculateRequest | 

            try
            {
                // Calculate Document
                DocumentCalculateResponse result = apiInstance.CalculateDocument(documentCalculateRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.CalculateDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the CalculateDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Calculate Document
    ApiResponse<DocumentCalculateResponse> response = apiInstance.CalculateDocumentWithHttpInfo(documentCalculateRequest);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.CalculateDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentCalculateRequest** | [**DocumentCalculateRequest**](DocumentCalculateRequest.md) |  |  |

### Return type

[**DocumentCalculateResponse**](DocumentCalculateResponse.md)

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

<a id="createdocument"></a>
# **CreateDocument**
> DocumentResponse CreateDocument (DocumentCreateRequest documentCreateRequest, string? idempotencyKey = null)

Create Document

Create a stored document — an invoice, quote, credit note or other type — as a `draft`.  Use it when the document should live here: be numbered, finalized, sent, marked paid and listed later. It needs a `business_profile_id` (the seller) and a `customer_id` (the buyer), so create those first. To get a PDF for a document you keep yourself, `render_document` needs neither. To copy an existing document, use `duplicate_document`.  Required: `issue_date`, `currency`, `business_profile_id`, `customer_id` and `line_items`. Leave `number` out and the next number from your numbering sequence for the type is assigned (`INV-0001`, then `INV-0002`…), and returned on the document; send one only to use your own, and a `number` already used is a 409. Send prices and quantities only — the totals are computed here and stored, so the figures read back later are the ones issued. An unknown profile or customer is a 404. Nothing is rendered: once it is final, finalize it with `finalize_document` and render with `create_document_render`. Send an `Idempotency-Key` to make a retry safe.  Returns `data`, the stored document with its `id` and computed `totals`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class CreateDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentCreateRequest = new DocumentCreateRequest(); // DocumentCreateRequest | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional) 

            try
            {
                // Create Document
                DocumentResponse result = apiInstance.CreateDocument(documentCreateRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.CreateDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the CreateDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Create Document
    ApiResponse<DocumentResponse> response = apiInstance.CreateDocumentWithHttpInfo(documentCreateRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.CreateDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentCreateRequest** | [**DocumentCreateRequest**](DocumentCreateRequest.md) |  |  |
| **idempotencyKey** | **string?** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional]  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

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

<a id="createdocumentrender"></a>
# **CreateDocumentRender**
> RenderResponse CreateDocumentRender (string documentId, DocumentRenderOptions documentRenderOptions, string? idempotencyKey = null)

Create Document Render

Render a stored document to a PDF, and return a link to download it.  Use it for a document that lives here (created with `create_document`); to render one you hold yourself, without saving it here, use `render_document`. A render is also what `send_document` attaches. Each call produces a new PDF and counts one render against the monthly quota; at the limit it is refused with 429 `quota_exceeded`. `format: facturx_pdf` makes a Factur-X / ZUGFeRD invoice, which must pass the e-invoicing rules first.  Returns `data`, the render: its `id`, `status`, `download_url` — signed, so it needs no API key — and `expires_at`, after which the link stops working (`expires_in`, default one hour). An unknown document id is a 404.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class CreateDocumentRenderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.
            var documentRenderOptions = new DocumentRenderOptions(); // DocumentRenderOptions | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional) 

            try
            {
                // Create Document Render
                RenderResponse result = apiInstance.CreateDocumentRender(documentId, documentRenderOptions, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.CreateDocumentRender: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the CreateDocumentRenderWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Create Document Render
    ApiResponse<RenderResponse> response = apiInstance.CreateDocumentRenderWithHttpInfo(documentId, documentRenderOptions, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.CreateDocumentRenderWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **documentRenderOptions** | [**DocumentRenderOptions**](DocumentRenderOptions.md) |  |  |
| **idempotencyKey** | **string?** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional]  |

### Return type

[**RenderResponse**](RenderResponse.md)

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

<a id="deletedocument"></a>
# **DeleteDocument**
> SimpleBoolResponse DeleteDocument (string documentId)

Delete Document

Permanently remove a `draft`.  `409` if anything still points at it — a render, a delivery or a payment — naming what does. Finalized documents are voided or archived, not deleted.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class DeleteDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.

            try
            {
                // Delete Document
                SimpleBoolResponse result = apiInstance.DeleteDocument(documentId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.DeleteDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DeleteDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Delete Document
    ApiResponse<SimpleBoolResponse> response = apiInstance.DeleteDocumentWithHttpInfo(documentId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.DeleteDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **409** | The document is not a draft. Only drafts can be deleted. |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="duplicatedocument"></a>
# **DuplicateDocument**
> DocumentResponse DuplicateDocument (string documentId)

Duplicate Document

Copy a stored document into a new `draft`, and return the copy.  Use it to bill the same thing again, or to start from an existing document rather than typing it out. The original is not changed. The copy has its own `id`, the same type, parties, line items and currency, recalculated totals, and the next free number derived from the original's (`INV-001-COPY`, then `INV-001-COPY-2`), so it never collides with the document it came from. Edit it with `update_document` before finalizing. Any status can be copied.  Returns `data`, the new draft document. An unknown id is a 404.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class DuplicateDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.

            try
            {
                // Duplicate Document
                DocumentResponse result = apiInstance.DuplicateDocument(documentId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.DuplicateDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DuplicateDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Duplicate Document
    ApiResponse<DocumentResponse> response = apiInstance.DuplicateDocumentWithHttpInfo(documentId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.DuplicateDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="finalizedocument"></a>
# **FinalizeDocument**
> DocumentResponse FinalizeDocument (string documentId)

Finalize Document

Issue a `draft`: fix its number and totals.  From here the document is a record. It can be sent, marked paid, voided or archived, but not edited — `update_document` returns `409` afterwards.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class FinalizeDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.

            try
            {
                // Finalize Document
                DocumentResponse result = apiInstance.FinalizeDocument(documentId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.FinalizeDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the FinalizeDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Finalize Document
    ApiResponse<DocumentResponse> response = apiInstance.FinalizeDocumentWithHttpInfo(documentId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.FinalizeDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="getdocument"></a>
# **GetDocument**
> DocumentResponse GetDocument (string documentId)

Get Document

Fetch one stored document by its id — its data, state and totals, not a PDF.  Use it to read a document's status or figures, or to check it before updating, finalizing or sending. To find an id, use `list_documents`; for the PDF, use `create_document_render`.  Returns `data`: the document's `document_type`, `number`, `status`, dates, `currency`, the `business_profile_id` and `customer_id` it uses, the full `data` it was created with (parties, line items, notes) and `totals`. The totals are the figures as stored — what was issued — and `totals_drift` is set only if today's calculation rules would give a different total. An id that does not exist, or belongs to another account, is a 404 `not_found`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class GetDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.

            try
            {
                // Get Document
                DocumentResponse result = apiInstance.GetDocument(documentId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.GetDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the GetDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Get Document
    ApiResponse<DocumentResponse> response = apiInstance.GetDocumentWithHttpInfo(documentId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.GetDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="issuedocument"></a>
# **IssueDocument**
> DocumentIssueResponse IssueDocument (string documentId, DocumentIssueRequest documentIssueRequest, string? idempotencyKey = null)

Issue Document

Finalize, render and email a document in one call, and mark it sent once the email goes.  The one-step way to issue an invoice; the separate steps are `finalize_document`, `create_document_render`, `send_document` and `mark_sent`. Takes a `draft` or `finalized` document. `email` is required: pass the recipients (`to`, optional `cc`, `bcc`, `subject`, `message`) to email it, or `null` to finalize and render only. Recipients are not looked up from the customer. Emailing reaches a real person and cannot be recalled.  All of it happens or none of it does: if the render fails (a Factur-X that breaks the e-invoicing rules, say) the document stays as it was. A fresh PDF is rendered every time and counts one render against the monthly quota, and the email attaches exactly that PDF, followed by any files attached to the document (more than 20 MB of them is refused with 422). The email is queued and sent in the background, and the document is marked `sent` (firing `document.sent`) only once it has gone, so the answer shows it `finalized` and its last step `pending`. If the email fails for good, the document stays `finalized` and the delivery's `error_message` says why. Document types with no sent state (credit note, quote, receipt, purchase order, delivery note) are emailed but never marked sent; `steps` says what was done, what is pending and what was skipped.  Refused with 409 for a document already sent (use `send_document` to email it again), already emailed, paid, void or archived, one whose number is a copy's placeholder (`-COPY`), or one another request is issuing right now. Send an `Idempotency-Key` to retry safely: the same key replays the first answer rather than emailing twice.  Returns `data`: the `document` as it now stands, the `render` with its signed `download_url`, the queued `delivery` (or null), `emailed`, the `payee` the PDF tells the customer to pay, and `steps`. Read `payee` and the recipients back to whoever asked for this before relying on it.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class IssueDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.
            var documentIssueRequest = new DocumentIssueRequest(); // DocumentIssueRequest | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional) 

            try
            {
                // Issue Document
                DocumentIssueResponse result = apiInstance.IssueDocument(documentId, documentIssueRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.IssueDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the IssueDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Issue Document
    ApiResponse<DocumentIssueResponse> response = apiInstance.IssueDocumentWithHttpInfo(documentId, documentIssueRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.IssueDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **documentIssueRequest** | [**DocumentIssueRequest**](DocumentIssueRequest.md) |  |  |
| **idempotencyKey** | **string?** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional]  |

### Return type

[**DocumentIssueResponse**](DocumentIssueResponse.md)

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

<a id="listdocumentdeliveries"></a>
# **ListDocumentDeliveries**
> DeliveriesListResponse ListDocumentDeliveries (string documentId, int? limit = null, string? cursor = null)

List Document Deliveries

Every email delivery attempted for this document.  One row per attempt, newest first, including the ones that failed — which is where to look when a customer says the invoice never arrived.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class ListDocumentDeliveriesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.
            var limit = 50;  // int? | How many items to return in this page. Fewer come back on the last page. (optional)  (default to 50)
            var cursor = "cursor_example";  // string? | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional) 

            try
            {
                // List Document Deliveries
                DeliveriesListResponse result = apiInstance.ListDocumentDeliveries(documentId, limit, cursor);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.ListDocumentDeliveries: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ListDocumentDeliveriesWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // List Document Deliveries
    ApiResponse<DeliveriesListResponse> response = apiInstance.ListDocumentDeliveriesWithHttpInfo(documentId, limit, cursor);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.ListDocumentDeliveriesWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **limit** | **int?** | How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string?** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional]  |

### Return type

[**DeliveriesListResponse**](DeliveriesListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="listdocuments"></a>
# **ListDocuments**
> DocumentsListResponse ListDocuments (int? limit = null, string? cursor = null, string? documentType = null, string? status = null)

List Documents

List the stored documents on this account, newest first.  Use it to find a document's `id`, or to answer questions like \"which invoices are unpaid\" by filtering on `status` (`draft`, `finalized`, `sent`, `paid`, `void`, `archived`) and `document_type`. Every status is included unless you filter. For one document whose id you know, use `get_document`.  Returns `data`, a page of full document records — the same shape `get_document` returns, totals included — and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class ListDocumentsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var limit = 50;  // int? | How many items to return in this page. Fewer come back on the last page. (optional)  (default to 50)
            var cursor = "cursor_example";  // string? | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional) 
            var documentType = "documentType_example";  // string? | Only documents of this type: `invoice`, `credit_note`, `debit_note`, `quote`, `receipt`, `proforma`, `purchase_order` or `delivery_note`. (optional) 
            var status = "status_example";  // string? | Only documents in this state: `draft`, `finalized`, `sent`, `paid`, `void` or `archived`. (optional) 

            try
            {
                // List Documents
                DocumentsListResponse result = apiInstance.ListDocuments(limit, cursor, documentType, status);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.ListDocuments: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ListDocumentsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // List Documents
    ApiResponse<DocumentsListResponse> response = apiInstance.ListDocumentsWithHttpInfo(limit, cursor, documentType, status);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.ListDocumentsWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **limit** | **int?** | How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string?** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional]  |
| **documentType** | **string?** | Only documents of this type: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. | [optional]  |
| **status** | **string?** | Only documents in this state: &#x60;draft&#x60;, &#x60;finalized&#x60;, &#x60;sent&#x60;, &#x60;paid&#x60;, &#x60;void&#x60; or &#x60;archived&#x60;. | [optional]  |

### Return type

[**DocumentsListResponse**](DocumentsListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="markpaid"></a>
# **MarkPaid**
> DocumentResponse MarkPaid (string documentId)

Mark Paid

Record that the document was paid in full.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class MarkPaidExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.

            try
            {
                // Mark Paid
                DocumentResponse result = apiInstance.MarkPaid(documentId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.MarkPaid: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the MarkPaidWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Mark Paid
    ApiResponse<DocumentResponse> response = apiInstance.MarkPaidWithHttpInfo(documentId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.MarkPaidWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="marksent"></a>
# **MarkSent**
> DocumentResponse MarkSent (string documentId)

Mark Sent

Record that the document reached the customer.  **This does not send anything** — it only moves the status, for when the document was delivered by some means of your own. Use `send_document` to have us email it.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class MarkSentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.

            try
            {
                // Mark Sent
                DocumentResponse result = apiInstance.MarkSent(documentId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.MarkSent: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the MarkSentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Mark Sent
    ApiResponse<DocumentResponse> response = apiInstance.MarkSentWithHttpInfo(documentId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.MarkSentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="markunpaid"></a>
# **MarkUnpaid**
> DocumentResponse MarkUnpaid (string documentId)

Mark Unpaid

Undo `mark_paid`, returning the document to `sent`.  For a payment that was recorded in error or later reversed.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class MarkUnpaidExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.

            try
            {
                // Mark Unpaid
                DocumentResponse result = apiInstance.MarkUnpaid(documentId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.MarkUnpaid: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the MarkUnpaidWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Mark Unpaid
    ApiResponse<DocumentResponse> response = apiInstance.MarkUnpaidWithHttpInfo(documentId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.MarkUnpaidWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="renderdocument"></a>
# **RenderDocument**
> RenderResponse RenderDocument (DocumentRenderRequest documentRenderRequest, string? idempotencyKey = null)

Render Document

Render a document supplied inline to a PDF, without saving the document.  Use it when you hold the document yourself: pass the whole document — seller, buyer, line items — in `data` and the design in `template`, with no customer, business profile or stored document needed. To render a document stored here, use `create_document_render`. `seller` and `buyer` keep their meaning on every type: a `purchase_order` is issued by its `buyer` and sent to its `seller`, the supplier. Each call counts one render against the monthly quota; at the limit it is refused with 429 `quota_exceeded`. Check a body first with `validate_document` or `calculate_document`, which cost nothing.  Returns JSON with the render's `id`, `status`, `download_url` — signed, so it needs no API key — and `expires_at`. Ask for the PDF bytes instead with `output.delivery: \"binary\"` or `Accept: application/pdf`. Invalid input is a 422 naming the field.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class RenderDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentRenderRequest = new DocumentRenderRequest(); // DocumentRenderRequest | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional) 

            try
            {
                // Render Document
                RenderResponse result = apiInstance.RenderDocument(documentRenderRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.RenderDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the RenderDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Render Document
    ApiResponse<RenderResponse> response = apiInstance.RenderDocumentWithHttpInfo(documentRenderRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.RenderDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentRenderRequest** | [**DocumentRenderRequest**](DocumentRenderRequest.md) |  |  |
| **idempotencyKey** | **string?** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional]  |

### Return type

[**RenderResponse**](RenderResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/pdf


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The rendered document. Returns the PDF itself instead when &#x60;output.delivery&#x60; is &#x60;binary&#x60; or the request sends &#x60;Accept: application/pdf&#x60;. |  -  |
| **202** | Returned when &#x60;output.mode&#x60; is &#x60;async&#x60;: the render is queued and a worker will produce it. Follow it with &#x60;GET /renders/{render_id}&#x60;. |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="restoredocument"></a>
# **RestoreDocument**
> DocumentResponse RestoreDocument (string documentId)

Restore Document

Bring an archived document back to the status it was archived from.  A voided document comes back `void` and a paid one `paid`: archiving files a document away, it does not change what happened to it.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class RestoreDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.

            try
            {
                // Restore Document
                DocumentResponse result = apiInstance.RestoreDocument(documentId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.RestoreDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the RestoreDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Restore Document
    ApiResponse<DocumentResponse> response = apiInstance.RestoreDocumentWithHttpInfo(documentId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.RestoreDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="senddocument"></a>
# **SendDocument**
> DeliveryResponse SendDocument (string documentId, DeliverySendRequest deliverySendRequest)

Send Document

Email a finalized document to its recipients, with its PDF attached.  Use it once a document is finalized. To finalize and send in one call, use `issue_document`. A `draft`, `void` or `archived` document is refused with 409. With `attach_pdf` true (the default) the final PDF is attached: the newest render made since the document was finalized, or, when there is none (only a draft preview, or no render at all), a fresh one made now, which counts one render against the monthly quota. A draft preview is never emailed. Send `attach_pdf: false` to email without a PDF. Files attached to the document (`create_document_attachment`) go with the email either way, after the PDF; more than 20 MB of them is refused with 422. Recipients are the `to` addresses you pass, not looked up from the customer. This emails a real person and cannot be recalled.  Returns 202 with `data`, the delivery in `queued`: the mail goes out in the background and is retried on a transient failure. Check the outcome later with `get_delivery`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class SendDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.
            var deliverySendRequest = new DeliverySendRequest(); // DeliverySendRequest | 

            try
            {
                // Send Document
                DeliveryResponse result = apiInstance.SendDocument(documentId, deliverySendRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.SendDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the SendDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Send Document
    ApiResponse<DeliveryResponse> response = apiInstance.SendDocumentWithHttpInfo(documentId, deliverySendRequest);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.SendDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **deliverySendRequest** | [**DeliverySendRequest**](DeliverySendRequest.md) |  |  |

### Return type

[**DeliveryResponse**](DeliveryResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="updatedocument"></a>
# **UpdateDocument**
> DocumentResponse UpdateDocument (string documentId, DocumentPatchRequest documentPatchRequest)

Update Document

Change a stored document while it is still a `draft`.  Use it to fix a draft before finalizing it. A document that has moved past `draft` is a record of what was issued and is refused with 409: to correct an issued invoice, issue a credit note instead. Only the fields you send change — omit one to leave it alone, send `null` to clear it — and a list you send, such as `line_items`, replaces the stored list whole. Totals are recomputed from the result.  Returns `data`, the document as it now stands, with its new `totals`. An unknown id is a 404.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class UpdateDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.
            var documentPatchRequest = new DocumentPatchRequest(); // DocumentPatchRequest | 

            try
            {
                // Update Document
                DocumentResponse result = apiInstance.UpdateDocument(documentId, documentPatchRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.UpdateDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the UpdateDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Update Document
    ApiResponse<DocumentResponse> response = apiInstance.UpdateDocumentWithHttpInfo(documentId, documentPatchRequest);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.UpdateDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **documentPatchRequest** | [**DocumentPatchRequest**](DocumentPatchRequest.md) |  |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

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

<a id="validatedocument"></a>
# **ValidateDocument**
> DocumentValidateResponse ValidateDocument (DocumentValidateRequest documentValidateRequest)

Validate Document

Check that a document body is well-formed, without pricing, saving or rendering it.  Use it to test a payload before `render_document` — it is the cheapest of the three stateless operations and costs no render. It checks structure and arithmetic inputs: required fields, decimal strings, non-negative quantities. It does not check e-invoicing rules; use `validate_compliance` for those. For the totals, use `calculate_document`.  Returns `data: {\"valid\": true}` when the body is well-formed. When it is not, the answer is a 422 error naming the field and what is wrong with it.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class ValidateDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentValidateRequest = new DocumentValidateRequest(); // DocumentValidateRequest | 

            try
            {
                // Validate Document
                DocumentValidateResponse result = apiInstance.ValidateDocument(documentValidateRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.ValidateDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ValidateDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Validate Document
    ApiResponse<DocumentValidateResponse> response = apiInstance.ValidateDocumentWithHttpInfo(documentValidateRequest);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.ValidateDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentValidateRequest** | [**DocumentValidateRequest**](DocumentValidateRequest.md) |  |  |

### Return type

[**DocumentValidateResponse**](DocumentValidateResponse.md)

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

<a id="voiddocument"></a>
# **VoidDocument**
> DocumentResponse VoidDocument (string documentId)

Void Document

Cancel a document that was issued.  Voiding is how a finalized document is withdrawn, since it cannot be deleted. The PDF renders with a `VOID` mark from then on, so a copy already sent is distinguishable from the live one.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class VoidDocumentExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new DocumentsApi(config);
            var documentId = "documentId_example";  // string | The document's `id`, as returned when it was created or listed.

            try
            {
                // Void Document
                DocumentResponse result = apiInstance.VoidDocument(documentId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DocumentsApi.VoidDocument: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the VoidDocumentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Void Document
    ApiResponse<DocumentResponse> response = apiInstance.VoidDocumentWithHttpInfo(documentId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DocumentsApi.VoidDocumentWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **documentId** | **string** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

