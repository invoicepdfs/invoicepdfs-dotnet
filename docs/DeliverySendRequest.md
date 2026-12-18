# InvoicePDFs.Model.DeliverySendRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**To** | **List&lt;string&gt;** | Recipient email addresses. Not taken from the customer record, so pass the customer&#39;s email here. &#x60;to&#x60;, &#x60;cc&#x60; and &#x60;bcc&#x60; together hold at most 10 addresses. | 
**Cc** | **List&lt;string&gt;** | Addresses to copy. | [optional] 
**Bcc** | **List&lt;string&gt;** | Addresses to copy unseen. | [optional] 
**Subject** | **string** |  | [optional] 
**Message** | **string** |  | [optional] 
**AttachPdf** | **bool** | Attach the document&#39;s most recent render as a PDF. True needs a render to exist already; false sends the email without one. | [optional] [default to true]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

