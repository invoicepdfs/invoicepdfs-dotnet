# InvoicePDFs.Model.DeliveryEmail
Who an email goes to and what it says. `send_document` and `issue_document` both take it, so both are held to the same limits.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**To** | **List&lt;string&gt;** | Recipient email addresses. Not taken from the customer record, so pass the customer&#39;s email here. &#x60;to&#x60;, &#x60;cc&#x60; and &#x60;bcc&#x60; together hold at most 10 addresses. | 
**Cc** | **List&lt;string&gt;** | Addresses to copy. | [optional] 
**Bcc** | **List&lt;string&gt;** | Addresses to copy unseen. | [optional] 
**Subject** | **string** |  | [optional] 
**Message** | **string** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

