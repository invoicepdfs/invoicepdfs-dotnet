# InvoicePDFs.Model.WebhookEndpointPatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | A public https:// URL to deliver to. Private and local addresses are refused. | [optional] 
**Description** | **string** |  | [optional] 
**Events** | **List&lt;string&gt;** | Event types this endpoint receives, or &#x60;*&#x60; for all of them. Valid names: &#x60;document.created&#x60;, &#x60;document.finalized&#x60;, &#x60;document.sent&#x60;, &#x60;document.paid&#x60;, &#x60;document.unpaid&#x60;, &#x60;document.voided&#x60;, &#x60;document.archived&#x60;, &#x60;document.restored&#x60;, &#x60;render.queued&#x60;, &#x60;render.completed&#x60;, &#x60;render.failed&#x60;, &#x60;batch.completed&#x60;, &#x60;batch.failed&#x60;, &#x60;delivery.sent&#x60;, &#x60;delivery.failed&#x60;, &#x60;recurring_invoice.invoice_generated&#x60;. At least one is required: an empty list, an endpoint that would never receive anything, is refused with 422, as is an unknown name. To stop deliveries for a while, set &#x60;is_active&#x60; to false. Names from before the current list are accepted and stored as their current form (&#x60;invoice.paid&#x60; becomes &#x60;document.paid&#x60;, &#x60;document.void&#x60; becomes &#x60;document.voided&#x60;). Replaces the stored list whole. | [optional] 
**IsActive** | **bool** | false stops new events being delivered here while keeping the endpoint and its history; true resumes. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

