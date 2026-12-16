# InvoicePDFs.Api.AuditLogApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**GetAuditEvent**](AuditLogApi.md#getauditevent) | **GET** /api/v1/audit-events/{audit_event_id} | Get Audit Event |
| [**ListAuditEvents**](AuditLogApi.md#listauditevents) | **GET** /api/v1/audit-events | List Audit Events |

<a id="getauditevent"></a>
# **GetAuditEvent**
> AuditEventResponse GetAuditEvent (string auditEventId)

Get Audit Event

One audit event by id.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class GetAuditEventExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new AuditLogApi(config);
            var auditEventId = "auditEventId_example";  // string | The audit event's `id`, from the audit event list.

            try
            {
                // Get Audit Event
                AuditEventResponse result = apiInstance.GetAuditEvent(auditEventId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling AuditLogApi.GetAuditEvent: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the GetAuditEventWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Get Audit Event
    ApiResponse<AuditEventResponse> response = apiInstance.GetAuditEventWithHttpInfo(auditEventId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling AuditLogApi.GetAuditEventWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **auditEventId** | **string** | The audit event&#39;s &#x60;id&#x60;, from the audit event list. |  |

### Return type

[**AuditEventResponse**](AuditEventResponse.md)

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

<a id="listauditevents"></a>
# **ListAuditEvents**
> AuditEventsListResponse ListAuditEvents (int? limit = null, string? cursor = null, string? action = null, string? resourceType = null, string? resourceId = null)

List Audit Events

Who changed what on this account, newest first.  Filter by `action`, `resource_type` and `resource_id` to follow a single object's history.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class ListAuditEventsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new AuditLogApi(config);
            var limit = 50;  // int? | How many items to return in this page. Fewer come back on the last page. (optional)  (default to 50)
            var cursor = "cursor_example";  // string? | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional) 
            var action = "action_example";  // string? | Only events with this action, such as `customer.created` or `api_key.revoked`. (optional) 
            var resourceType = "resourceType_example";  // string? | Only events about this kind of object, such as `customer`. (optional) 
            var resourceId = "resourceId_example";  // string? | Only events about the object with this `id`. (optional) 

            try
            {
                // List Audit Events
                AuditEventsListResponse result = apiInstance.ListAuditEvents(limit, cursor, action, resourceType, resourceId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling AuditLogApi.ListAuditEvents: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ListAuditEventsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // List Audit Events
    ApiResponse<AuditEventsListResponse> response = apiInstance.ListAuditEventsWithHttpInfo(limit, cursor, action, resourceType, resourceId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling AuditLogApi.ListAuditEventsWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **limit** | **int?** | How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string?** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional]  |
| **action** | **string?** | Only events with this action, such as &#x60;customer.created&#x60; or &#x60;api_key.revoked&#x60;. | [optional]  |
| **resourceType** | **string?** | Only events about this kind of object, such as &#x60;customer&#x60;. | [optional]  |
| **resourceId** | **string?** | Only events about the object with this &#x60;id&#x60;. | [optional]  |

### Return type

[**AuditEventsListResponse**](AuditEventsListResponse.md)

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

