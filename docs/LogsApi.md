# InvoicePDFs.Api.LogsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**ListLogs**](LogsApi.md#listlogs) | **GET** /api/v1/logs | List Logs |

<a id="listlogs"></a>
# **ListLogs**
> ApiRequestLogsListResponse ListLogs (string? status = null, int? limit = null)

List Logs

Recent API requests made with your keys, newest first.  Method, path, status, duration and the request and response bodies, so you can see what an integration actually sent rather than what it meant to.  Filter to `success` or `error` with `status`. How long these are kept depends on the plan — `get_usage_limits` reports the retention.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class ListLogsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new LogsApi(config);
            var status = "\"\"";  // string? | `success` for requests answered below 400, `error` for 400 and above. Omit it for both. (optional)  (default to "")
            var limit = 100;  // int? | How many items to return in this page. Fewer come back on the last page. (optional)  (default to 100)

            try
            {
                // List Logs
                ApiRequestLogsListResponse result = apiInstance.ListLogs(status, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling LogsApi.ListLogs: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ListLogsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // List Logs
    ApiResponse<ApiRequestLogsListResponse> response = apiInstance.ListLogsWithHttpInfo(status, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling LogsApi.ListLogsWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **status** | **string?** | &#x60;success&#x60; for requests answered below 400, &#x60;error&#x60; for 400 and above. Omit it for both. | [optional] [default to &quot;&quot;] |
| **limit** | **int?** | How many items to return in this page. Fewer come back on the last page. | [optional] [default to 100] |

### Return type

[**ApiRequestLogsListResponse**](ApiRequestLogsListResponse.md)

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

