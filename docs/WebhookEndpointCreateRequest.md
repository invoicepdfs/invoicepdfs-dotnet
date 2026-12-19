# InvoicePDFs.Model.WebhookEndpointCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | A public https:// URL. Private and local addresses are refused. | 
**Description** | **string** |  | [optional] 
**Events** | **List&lt;string&gt;** | Event types to deliver here, each matched exactly against an event&#39;s &#x60;type&#x60;, or &#x60;*&#x60; for every event. Names are not checked; the types sent are &#x60;document.created&#x60;, &#x60;document.finalize&#x60;, &#x60;document.sent&#x60;, &#x60;document.paid&#x60;, &#x60;document.unpaid&#x60;, &#x60;document.void&#x60;, &#x60;document.archive&#x60;, &#x60;document.restore&#x60;, &#x60;render.queued&#x60;, &#x60;render.completed&#x60;, &#x60;render.failed&#x60;, &#x60;delivery.sent&#x60;, &#x60;delivery.failed&#x60;, &#x60;batch.completed&#x60;, &#x60;batch.failed&#x60; and &#x60;recurring_invoice.invoice_generated&#x60;. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

