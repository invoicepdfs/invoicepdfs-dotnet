# InvoicePDFs.Api.CustomersApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**CreateCustomer**](CustomersApi.md#createcustomer) | **POST** /api/v1/customers | Create Customer |
| [**DeleteCustomer**](CustomersApi.md#deletecustomer) | **DELETE** /api/v1/customers/{customer_id} | Delete Customer |
| [**GetCustomer**](CustomersApi.md#getcustomer) | **GET** /api/v1/customers/{customer_id} | Get Customer |
| [**ListCustomers**](CustomersApi.md#listcustomers) | **GET** /api/v1/customers | List Customers |
| [**UpdateCustomer**](CustomersApi.md#updatecustomer) | **PATCH** /api/v1/customers/{customer_id} | Update Customer |

<a id="createcustomer"></a>
# **CreateCustomer**
> CustomerResponse CreateCustomer (CustomerCreate customerCreate, string? idempotencyKey = null)

Create Customer

Store a new customer you can bill repeatedly, and return it with its `id`.  Use it before creating a stored document or a recurring schedule, which take a `customer_id`. Stateless rendering does not need one — it takes the buyer inline. Every call creates a new customer; nothing is matched on name or email, so check `list_customers` first, and send an `Idempotency-Key` to make a retry safe. To change a customer use `update_customer`.  Only `name` is required. `tax_id` and `electronic_address` are what e-invoicing needs — a buyer VAT number and the Peppol identifier a receiver is addressed by — and neither is needed for a plain PDF.  Returns `data`, the stored customer, whose `id` (starts `cus_`) is the `customer_id` to pass on.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class CreateCustomerExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new CustomersApi(config);
            var customerCreate = new CustomerCreate(); // CustomerCreate | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional) 

            try
            {
                // Create Customer
                CustomerResponse result = apiInstance.CreateCustomer(customerCreate, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling CustomersApi.CreateCustomer: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the CreateCustomerWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Create Customer
    ApiResponse<CustomerResponse> response = apiInstance.CreateCustomerWithHttpInfo(customerCreate, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling CustomersApi.CreateCustomerWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **customerCreate** | [**CustomerCreate**](CustomerCreate.md) |  |  |
| **idempotencyKey** | **string?** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional]  |

### Return type

[**CustomerResponse**](CustomerResponse.md)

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

<a id="deletecustomer"></a>
# **DeleteCustomer**
> SimpleBoolResponse DeleteCustomer (string customerId)

Delete Customer

Remove a customer.  `409` if any document still references them, naming what does. History is kept rather than rewritten.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class DeleteCustomerExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new CustomersApi(config);
            var customerId = "customerId_example";  // string | The customer's `id` (starts `cus_`), as returned when it was created or listed.

            try
            {
                // Delete Customer
                SimpleBoolResponse result = apiInstance.DeleteCustomer(customerId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling CustomersApi.DeleteCustomer: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DeleteCustomerWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Delete Customer
    ApiResponse<SimpleBoolResponse> response = apiInstance.DeleteCustomerWithHttpInfo(customerId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling CustomersApi.DeleteCustomerWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **customerId** | **string** | The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. |  |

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
| **409** | The customer is named on documents or recurring invoices. &#x60;details.referenced_by&#x60; counts each one. |  -  |
| **422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="getcustomer"></a>
# **GetCustomer**
> CustomerResponse GetCustomer (string customerId)

Get Customer

Fetch one stored customer by its id.  Use it to read a customer's current details — for example the email to send a document to. To find an id, use `list_customers`; to change a customer, use `update_customer`.  Returns `data`, the customer as stored: `name`, `contact_name`, `email`, `phone`, `tax_id`, `billing_address`, `shipping_address`, `electronic_address` and `metadata`, with its `id`, `created_at` and `updated_at`. An id that does not exist, or belongs to another account, is a 404 `not_found`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class GetCustomerExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new CustomersApi(config);
            var customerId = "customerId_example";  // string | The customer's `id` (starts `cus_`), as returned when it was created or listed.

            try
            {
                // Get Customer
                CustomerResponse result = apiInstance.GetCustomer(customerId);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling CustomersApi.GetCustomer: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the GetCustomerWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Get Customer
    ApiResponse<CustomerResponse> response = apiInstance.GetCustomerWithHttpInfo(customerId);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling CustomersApi.GetCustomerWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **customerId** | **string** | The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. |  |

### Return type

[**CustomerResponse**](CustomerResponse.md)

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

<a id="listcustomers"></a>
# **ListCustomers**
> CustomersListResponse ListCustomers (int? limit = null, string? cursor = null, string? search = null)

List Customers

List the people and companies you bill, newest first.  Use it to find a customer's `id` before creating a document or schedule for them, or to check whether a customer already exists before creating one — pass `search` with their name or email rather than paging through them all. For a single customer whose id you know, `get_customer` is cheaper.  Returns `data`, a page of full customer records — the same shape `get_customer` returns — and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class ListCustomersExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new CustomersApi(config);
            var limit = 50;  // int? | How many items to return in this page. Fewer come back on the last page. (optional)  (default to 50)
            var cursor = "cursor_example";  // string? | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages. (optional) 
            var search = "search_example";  // string? | Only customers whose name, contact name, email or tax id contains this text, ignoring case — `acme` finds `Acme Corp` and `billing@acme.com`. Use it to check whether a customer exists before creating one. Omit it to list every customer. (optional) 

            try
            {
                // List Customers
                CustomersListResponse result = apiInstance.ListCustomers(limit, cursor, search);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling CustomersApi.ListCustomers: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ListCustomersWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // List Customers
    ApiResponse<CustomersListResponse> response = apiInstance.ListCustomersWithHttpInfo(limit, cursor, search);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling CustomersApi.ListCustomersWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **limit** | **int?** | How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string?** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional]  |
| **search** | **string?** | Only customers whose name, contact name, email or tax id contains this text, ignoring case — &#x60;acme&#x60; finds &#x60;Acme Corp&#x60; and &#x60;billing@acme.com&#x60;. Use it to check whether a customer exists before creating one. Omit it to list every customer. | [optional]  |

### Return type

[**CustomersListResponse**](CustomersListResponse.md)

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

<a id="updatecustomer"></a>
# **UpdateCustomer**
> CustomerResponse UpdateCustomer (string customerId, CustomerPatch customerPatch, string? idempotencyKey = null)

Update Customer

Change the details of a stored customer.  Use it to correct or complete a customer — an address, a VAT number, a Peppol address — rather than creating a second one. Only the fields you send change: omit one to leave it alone, send `null` to clear it. An address or other object you send replaces the stored one whole. Documents already created keep the details they were issued with; this does not rewrite them.  Returns `data`, the customer as it now stands. An unknown id is a 404 `not_found`. Send an `Idempotency-Key` to make a retry safe.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using InvoicePDFs.Api;
using InvoicePDFs.Client;
using InvoicePDFs.Model;

namespace Example
{
    public class UpdateCustomerExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "http://localhost";
            // Configure Bearer token for authorization: HTTPBearer
            config.AccessToken = "YOUR_BEARER_TOKEN";

            var apiInstance = new CustomersApi(config);
            var customerId = "customerId_example";  // string | The customer's `id` (starts `cus_`), as returned when it was created or listed.
            var customerPatch = new CustomerPatch(); // CustomerPatch | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. (optional) 

            try
            {
                // Update Customer
                CustomerResponse result = apiInstance.UpdateCustomer(customerId, customerPatch, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling CustomersApi.UpdateCustomer: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the UpdateCustomerWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Update Customer
    ApiResponse<CustomerResponse> response = apiInstance.UpdateCustomerWithHttpInfo(customerId, customerPatch, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling CustomersApi.UpdateCustomerWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **customerId** | **string** | The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. |  |
| **customerPatch** | [**CustomerPatch**](CustomerPatch.md) |  |  |
| **idempotencyKey** | **string?** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional]  |

### Return type

[**CustomerResponse**](CustomerResponse.md)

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

