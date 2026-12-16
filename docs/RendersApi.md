# InvoicePDFs.Api.RendersApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**DownloadRender**](RendersApi.md#downloadrender) | **GET** /api/v1/renders/{render_id}/download | Download Render |
| [**GetRender**](RendersApi.md#getrender) | **GET** /api/v1/renders/{render_id} | Get Render |

<a id="downloadrender"></a>
# **DownloadRender**
> System.IO.Stream DownloadRender (string renderId, string? token = null)

Download Render

Fetch the PDF, by signature or by API key.  Two ways in, and the signature is checked *first* — before the row is looked up — so a forged token cannot be used to tell a real render id from an invented one. It also means the token path costs no auth work at all, which matters because this is the one endpoint a browser hits directly.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class DownloadRenderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new RendersApi(config);
            var renderId = "renderId_example";  // string | The render's `id`, as returned when the render was requested.
            var token = "token_example";  // string? | The signature from this render's `download_url`. Present it and no API key is needed — that is what makes the URL a link. Omit it and the request authenticates normally. (optional) 

            try
            {
                // Download Render
                System.IO.Stream result = apiInstance.DownloadRender(renderId, token);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling RendersApi.DownloadRender: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DownloadRenderWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Download Render
    ApiResponse<System.IO.Stream> response = apiInstance.DownloadRenderWithHttpInfo(renderId, token);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling RendersApi.DownloadRenderWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **renderId** | **string** | The render&#39;s &#x60;id&#x60;, as returned when the render was requested. |  |
| **token** | **string?** | The signature from this render&#39;s &#x60;download_url&#x60;. Present it and no API key is needed — that is what makes the URL a link. Omit it and the request authenticates normally. | [optional]  |

### Return type

**System.IO.Stream**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/pdf, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | PDF file |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="getrender"></a>
# **GetRender**
> RenderResponse GetRender (string renderId)

Get Render

Fetch one render by its id: its status, totals, and how to download it.  Use it to follow a render that was started asynchronously, or to get a fresh look at one made earlier. The `id` is the one returned when the render was requested. Poll every second or two until `status` is `completed` or `failed`.  Returns `data`, the render: `status`, `document_type`, `template_id`, `format`, the `calculation` it printed, and — once `completed` — a signed `download_url` that needs no API key, valid until `expires_at`. Both are `null` before then, and a `failed` render carries a `failure` saying why. An unknown id is a 404.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class GetRenderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new RendersApi(config);
            var renderId = "renderId_example";  // string | The render's `id`, as returned when the render was requested.

            try
            {
                // Get Render
                RenderResponse result = apiInstance.GetRender(renderId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling RendersApi.GetRender: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the GetRenderWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Get Render
    ApiResponse<RenderResponse> response = apiInstance.GetRenderWithHttpInfo(renderId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling RendersApi.GetRenderWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **renderId** | **string** | The render&#39;s &#x60;id&#x60;, as returned when the render was requested. |  |

### Return type

[**RenderResponse**](RenderResponse.md)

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

