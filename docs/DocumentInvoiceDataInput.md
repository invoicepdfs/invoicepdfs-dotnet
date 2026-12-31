# InvoicePDFs.Model.DocumentInvoiceDataInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvoiceNumber** | **string** |  | 
**IssueDate** | **DateOnly** |  | 
**DueDate** | **DateOnly** |  | [optional] 
**Currency** | **string** |  | 
**Seller** | [**DocumentPartyInput**](DocumentPartyInput.md) |  | 
**Buyer** | [**DocumentPartyInput**](DocumentPartyInput.md) |  | 
**ShipTo** | [**DocumentPartyInput**](DocumentPartyInput.md) |  | [optional] 
**TaxScheme** | **string** |  | [optional] 
**DeliveryDate** | **DateOnly** |  | [optional] 
**BuyerReference** | **string** |  | [optional] 
**PrecedingInvoiceNumber** | **string** |  | [optional] 
**LineItems** | [**List&lt;DocumentLineItemInput&gt;**](DocumentLineItemInput.md) |  | 
**Discounts** | [**List&lt;DocumentDiscountInput&gt;**](DocumentDiscountInput.md) |  | [optional] 
**Shipping** | [**DocumentShippingInput**](DocumentShippingInput.md) |  | [optional] 
**CustomFields** | [**List&lt;DocumentCustomFieldInput&gt;**](DocumentCustomFieldInput.md) |  | [optional] 
**Notes** | [**List&lt;InvoiceNoteInput&gt;**](InvoiceNoteInput.md) | Printed under Notes. | [optional] 
**Terms** | [**List&lt;InvoiceTermInput&gt;**](InvoiceTermInput.md) | Printed under Terms. | [optional] 
**Payment** | [**DocumentPaymentInput**](DocumentPaymentInput.md) |  | [optional] 
**Branding** | [**DocumentBrandingInput**](DocumentBrandingInput.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

