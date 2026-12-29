# InvoicePDFs.Model.DocumentCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DocumentType** | **string** | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title, numbering and lifecycle, not in the shape of the data. | [optional] [default to DocumentTypeEnum.Invoice]
**Number** | **string** |  | [optional] 
**IssueDate** | **DateOnly** | The date the document is issued, &#x60;YYYY-MM-DD&#x60;. | 
**DueDate** | **DateOnly** |  | [optional] 
**Currency** | **string** | Three-letter ISO 4217 code, such as &#x60;USD&#x60; or &#x60;EUR&#x60;. Every amount on the document is in this currency. | 
**Locale** | **string** |  | [optional] 
**BusinessProfileId** | **string** | The &#x60;id&#x60; of the business profile to issue as (starts &#x60;biz_&#x60;): the seller printed on the document, or the buyer on a &#x60;purchase_order&#x60;, which you send to a supplier. An id not on your account is refused with 404. | 
**CustomerId** | **string** | The &#x60;id&#x60; of the stored customer the document is addressed to (starts &#x60;cus_&#x60;): the buyer printed on the document, with their billing address, or the supplier on a &#x60;purchase_order&#x60;. An id not on your account is refused with 404. | 
**SourceDocumentId** | **string** |  | [optional] 
**Reason** | **string** |  | [optional] 
**ShipTo** | [**PostalAddress**](PostalAddress.md) |  | [optional] 
**BuyerReference** | **string** |  | [optional] 
**TaxScheme** | **string** |  | [optional] 
**DeliveryDate** | **DateOnly** |  | [optional] 
**LineItems** | [**List&lt;StandardLineItemInput&gt;**](StandardLineItemInput.md) | What is being billed, one entry per line: &#x60;name&#x60;, &#x60;quantity&#x60; and &#x60;unit_price&#x60; as decimal strings, with optional per-line taxes and discounts. Send prices only — every total is computed from these. | 
**Discounts** | [**List&lt;LineItemDiscountInput&gt;**](LineItemDiscountInput.md) | Discounts on the whole document, each &#x60;percentage&#x60; or a &#x60;fixed&#x60; amount. They reduce the taxable value, spread across the lines in proportion, before tax. A discount on one line goes on that line item instead. | [optional] 
**Shipping** | [**InvoiceShippingInput**](InvoiceShippingInput.md) |  | [optional] 
**Notes** | [**List&lt;InvoiceNoteInput&gt;**](InvoiceNoteInput.md) | Free-text notes printed on the document, such as a thank-you. | [optional] 
**Terms** | [**List&lt;InvoiceTermInput&gt;**](InvoiceTermInput.md) | Terms printed on the document, such as payment terms. | [optional] 
**CustomFields** | [**List&lt;InvoiceCustomFieldInput&gt;**](InvoiceCustomFieldInput.md) | Extra labelled values printed on the document, such as a PO number. | [optional] 
**Payment** | [**InvoicePaymentInput**](InvoicePaymentInput.md) |  | [optional] 
**Branding** | [**InvoiceBrandingInput**](InvoiceBrandingInput.md) |  | [optional] 
**BrandingProfileId** | **string** |  | [optional] 
**TemplateId** | **string** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

