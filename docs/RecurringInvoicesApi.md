# InvoicePDFs.Api.RecurringInvoicesApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**CancelRecurringInvoice**](RecurringInvoicesApi.md#cancelrecurringinvoice) | **DELETE** /api/v1/recurring-invoices/{recurring_id} | Cancel Recurring Invoice |
| [**CreateRecurringInvoice**](RecurringInvoicesApi.md#createrecurringinvoice) | **POST** /api/v1/recurring-invoices | Create Recurring Invoice |
| [**GetRecurringInvoice**](RecurringInvoicesApi.md#getrecurringinvoice) | **GET** /api/v1/recurring-invoices/{recurring_id} | Get Recurring Invoice |
| [**ListGeneratedInvoices**](RecurringInvoicesApi.md#listgeneratedinvoices) | **GET** /api/v1/recurring-invoices/{recurring_id}/invoices | List Generated Invoices |
| [**ListRecurringInvoices**](RecurringInvoicesApi.md#listrecurringinvoices) | **GET** /api/v1/recurring-invoices | List Recurring Invoices |
| [**PauseRecurringInvoice**](RecurringInvoicesApi.md#pauserecurringinvoice) | **POST** /api/v1/recurring-invoices/{recurring_id}/pause | Pause Recurring Invoice |
| [**ResumeRecurringInvoice**](RecurringInvoicesApi.md#resumerecurringinvoice) | **POST** /api/v1/recurring-invoices/{recurring_id}/resume | Resume Recurring Invoice |
| [**UpdateRecurringInvoice**](RecurringInvoicesApi.md#updaterecurringinvoice) | **PATCH** /api/v1/recurring-invoices/{recurring_id} | Update Recurring Invoice |

<a id="cancelrecurringinvoice"></a>
# **CancelRecurringInvoice**
> RecurringInvoiceResponse CancelRecurringInvoice (string recurringId)

Cancel Recurring Invoice

End a schedule permanently.  Terminal: it cannot be resumed or edited afterwards, and cancelling twice is refused with 409. To stop issuing temporarily, use `pause_recurring_invoice` instead.  Invoices already issued are left alone.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class CancelRecurringInvoiceExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new RecurringInvoicesApi(config);
            var recurringId = "recurringId_example";  // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

            try
            {
                // Cancel Recurring Invoice
                RecurringInvoiceResponse result = apiInstance.CancelRecurringInvoice(recurringId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling RecurringInvoicesApi.CancelRecurringInvoice: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the CancelRecurringInvoiceWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Cancel Recurring Invoice
    ApiResponse<RecurringInvoiceResponse> response = apiInstance.CancelRecurringInvoiceWithHttpInfo(recurringId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling RecurringInvoicesApi.CancelRecurringInvoiceWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **recurringId** | **string** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

<a id="createrecurringinvoice"></a>
# **CreateRecurringInvoice**
> RecurringInvoiceResponse CreateRecurringInvoice (RecurringInvoiceCreateRequest recurringInvoiceCreateRequest)

Create Recurring Invoice

Set up a schedule that issues an invoice on its own every period.  Use it for repeat billing — a monthly retainer, a yearly licence. It needs a `business_profile_id` and `customer_id`, and an `invoice_template` that every issued invoice copies. The schedule starts `active`: the first invoice is issued on `start_date` and then every `interval` periods of `frequency`, until `end_date` or `max_occurrences`. With `auto_finalize` each one is finalized as it is issued; otherwise it waits as a `draft`. Pause, resume or cancel it with `pause_recurring_invoice`, `resume_recurring_invoice` or `cancel_recurring_invoice`.  Returns `data`, the schedule with its `id` (starts `rinv_`) and `next_occurrence_date`. The invoices it issues are ordinary documents; read them with `list_generated_invoices`. An unknown profile or customer is a 404.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class CreateRecurringInvoiceExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new RecurringInvoicesApi(config);
            var recurringInvoiceCreateRequest = new RecurringInvoiceCreateRequest(); // RecurringInvoiceCreateRequest | 

            try
            {
                // Create Recurring Invoice
                RecurringInvoiceResponse result = apiInstance.CreateRecurringInvoice(recurringInvoiceCreateRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling RecurringInvoicesApi.CreateRecurringInvoice: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the CreateRecurringInvoiceWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Create Recurring Invoice
    ApiResponse<RecurringInvoiceResponse> response = apiInstance.CreateRecurringInvoiceWithHttpInfo(recurringInvoiceCreateRequest);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling RecurringInvoicesApi.CreateRecurringInvoiceWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **recurringInvoiceCreateRequest** | [**RecurringInvoiceCreateRequest**](RecurringInvoiceCreateRequest.md) |  |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

<a id="getrecurringinvoice"></a>
# **GetRecurringInvoice**
> RecurringInvoiceResponse GetRecurringInvoice (string recurringId)

Get Recurring Invoice

One recurring schedule by id.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class GetRecurringInvoiceExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new RecurringInvoicesApi(config);
            var recurringId = "recurringId_example";  // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

            try
            {
                // Get Recurring Invoice
                RecurringInvoiceResponse result = apiInstance.GetRecurringInvoice(recurringId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling RecurringInvoicesApi.GetRecurringInvoice: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the GetRecurringInvoiceWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Get Recurring Invoice
    ApiResponse<RecurringInvoiceResponse> response = apiInstance.GetRecurringInvoiceWithHttpInfo(recurringId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling RecurringInvoicesApi.GetRecurringInvoiceWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **recurringId** | **string** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

<a id="listgeneratedinvoices"></a>
# **ListGeneratedInvoices**
> DocumentsListResponse ListGeneratedInvoices (string recurringId, int? limit = null, string? cursor = null)

List Generated Invoices

List the invoices one schedule has actually issued, newest first.  Use it to see what a schedule has billed so far. These are the documents it produced; `list_recurring_invoices` lists the schedules themselves. Each item is a full document record, the same shape `get_document` returns — number, status, dates and totals — so there is no need to fetch them one by one.  Returns `data`, a page of documents, and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page. An unknown schedule id is a 404.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class ListGeneratedInvoicesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new RecurringInvoicesApi(config);
            var recurringId = "recurringId_example";  // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
            var limit = 50;  // int? | How many items to return in this page. Fewer come back on the last page. (optional)  (default to 50)
            var cursor = "cursor_example";  // string? | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional) 

            try
            {
                // List Generated Invoices
                DocumentsListResponse result = apiInstance.ListGeneratedInvoices(recurringId, limit, cursor);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling RecurringInvoicesApi.ListGeneratedInvoices: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ListGeneratedInvoicesWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // List Generated Invoices
    ApiResponse<DocumentsListResponse> response = apiInstance.ListGeneratedInvoicesWithHttpInfo(recurringId, limit, cursor);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling RecurringInvoicesApi.ListGeneratedInvoicesWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **recurringId** | **string** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |
| **limit** | **int?** | How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string?** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional]  |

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

<a id="listrecurringinvoices"></a>
# **ListRecurringInvoices**
> RecurringInvoicesListResponse ListRecurringInvoices (int? limit = null, string? cursor = null, string? status = null)

List Recurring Invoices

List the recurring schedules on this account, newest first.  Use it to find a schedule's `id`, or to see which are `active`, `paused`, `cancelled` or `completed` (filter with `status`). These are the schedules, not the invoices they produce; for those, use `list_generated_invoices`.  Returns `data`, a page of schedules — each with its `frequency`, `next_occurrence_date`, `occurrences_created` and status — and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class ListRecurringInvoicesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new RecurringInvoicesApi(config);
            var limit = 50;  // int? | How many items to return in this page. Fewer come back on the last page. (optional)  (default to 50)
            var cursor = "cursor_example";  // string? | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional) 
            var status = "status_example";  // string? | Only schedules in this state: `active`, `paused`, `cancelled` or `completed`. (optional) 

            try
            {
                // List Recurring Invoices
                RecurringInvoicesListResponse result = apiInstance.ListRecurringInvoices(limit, cursor, status);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling RecurringInvoicesApi.ListRecurringInvoices: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ListRecurringInvoicesWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // List Recurring Invoices
    ApiResponse<RecurringInvoicesListResponse> response = apiInstance.ListRecurringInvoicesWithHttpInfo(limit, cursor, status);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling RecurringInvoicesApi.ListRecurringInvoicesWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **limit** | **int?** | How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string?** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional]  |
| **status** | **string?** | Only schedules in this state: &#x60;active&#x60;, &#x60;paused&#x60;, &#x60;cancelled&#x60; or &#x60;completed&#x60;. | [optional]  |

### Return type

[**RecurringInvoicesListResponse**](RecurringInvoicesListResponse.md)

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

<a id="pauserecurringinvoice"></a>
# **PauseRecurringInvoice**
> RecurringInvoiceResponse PauseRecurringInvoice (string recurringId)

Pause Recurring Invoice

Stop a schedule issuing invoices, for now.  Only an `active` schedule can be paused; anything else is refused with 409. Nothing already issued changes. Restart it with `resume_recurring_invoice`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class PauseRecurringInvoiceExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new RecurringInvoicesApi(config);
            var recurringId = "recurringId_example";  // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

            try
            {
                // Pause Recurring Invoice
                RecurringInvoiceResponse result = apiInstance.PauseRecurringInvoice(recurringId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling RecurringInvoicesApi.PauseRecurringInvoice: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the PauseRecurringInvoiceWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Pause Recurring Invoice
    ApiResponse<RecurringInvoiceResponse> response = apiInstance.PauseRecurringInvoiceWithHttpInfo(recurringId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling RecurringInvoicesApi.PauseRecurringInvoiceWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **recurringId** | **string** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

<a id="resumerecurringinvoice"></a>
# **ResumeRecurringInvoice**
> RecurringInvoiceResponse ResumeRecurringInvoice (string recurringId)

Resume Recurring Invoice

Start a paused schedule issuing again.  Only a `paused` schedule can be resumed; anything else is refused with 409. A cancelled schedule cannot be brought back — create a new one. Resuming clears `status_reason`; if the schedule was paused because its invoice could not be made, fix that first (with `update_recurring_invoice`), or the next attempt pauses it again.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class ResumeRecurringInvoiceExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new RecurringInvoicesApi(config);
            var recurringId = "recurringId_example";  // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

            try
            {
                // Resume Recurring Invoice
                RecurringInvoiceResponse result = apiInstance.ResumeRecurringInvoice(recurringId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling RecurringInvoicesApi.ResumeRecurringInvoice: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ResumeRecurringInvoiceWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Resume Recurring Invoice
    ApiResponse<RecurringInvoiceResponse> response = apiInstance.ResumeRecurringInvoiceWithHttpInfo(recurringId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling RecurringInvoicesApi.ResumeRecurringInvoiceWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **recurringId** | **string** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

<a id="updaterecurringinvoice"></a>
# **UpdateRecurringInvoice**
> RecurringInvoiceResponse UpdateRecurringInvoice (string recurringId, RecurringInvoicePatchRequest recurringInvoicePatchRequest)

Update Recurring Invoice

Change a recurring schedule.  Only the fields you send are changed. Refused with 409 once the schedule is cancelled, which is terminal. Invoices already issued are not revisited.  A new `frequency` or `interval` moves `next_occurrence_date`: it is counted from the last invoice issued, on the new rhythm, and never falls before today. An `end_date` before the scheduled occurrence, or a `max_occurrences` already reached, completes the schedule. A `numbering_sequence_id` must name one of your invoice sequences, or it is a 404 (unknown) or 422 (another document type).

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class UpdateRecurringInvoiceExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new RecurringInvoicesApi(config);
            var recurringId = "recurringId_example";  // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
            var recurringInvoicePatchRequest = new RecurringInvoicePatchRequest(); // RecurringInvoicePatchRequest | 

            try
            {
                // Update Recurring Invoice
                RecurringInvoiceResponse result = apiInstance.UpdateRecurringInvoice(recurringId, recurringInvoicePatchRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling RecurringInvoicesApi.UpdateRecurringInvoice: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the UpdateRecurringInvoiceWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Update Recurring Invoice
    ApiResponse<RecurringInvoiceResponse> response = apiInstance.UpdateRecurringInvoiceWithHttpInfo(recurringId, recurringInvoicePatchRequest);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling RecurringInvoicesApi.UpdateRecurringInvoiceWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **recurringId** | **string** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |
| **recurringInvoicePatchRequest** | [**RecurringInvoicePatchRequest**](RecurringInvoicePatchRequest.md) |  |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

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

