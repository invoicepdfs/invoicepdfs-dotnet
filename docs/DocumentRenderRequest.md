# InvoicePDFs.Model.DocumentRenderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DocumentType** | **string** | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title and labels, not in the shape of &#x60;data&#x60;. | [optional] [default to DocumentTypeEnum.Invoice]
**SchemaVersion** | **string** | Accepted for compatibility and changes nothing: &#x60;1.0&#x60; is the only version. | [optional] [default to SchemaVersionEnum._10]
**Data** | [**DocumentInvoiceDataInput**](DocumentInvoiceDataInput.md) |  | 
**Template** | [**DocumentTemplateRef**](DocumentTemplateRef.md) |  | 
**Output** | [**DocumentOutputOptions**](DocumentOutputOptions.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

