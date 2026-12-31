# InvoicePDFs.Model.DocumentComplianceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DocumentType** | **string** | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title and labels, not in the shape of &#x60;data&#x60;. | [optional] [default to DocumentTypeEnum.Invoice]
**SchemaVersion** | **string** | Accepted for compatibility and changes nothing: &#x60;1.0&#x60; is the only version. | [optional] [default to SchemaVersionEnum._10]
**Data** | [**DocumentInvoiceDataInput**](DocumentInvoiceDataInput.md) |  | 
**Profile** | **string** | Which ruleset to hold the document to, one of: &#x60;factur_x_en16931&#x60; (Factur-X / ZUGFeRD (EN 16931 profile)); &#x60;peppol_bis_billing_3&#x60; (Peppol BIS Billing 3.0); &#x60;xrechnung_ubl&#x60; (XRechnung 3.0 (UBL)); &#x60;xrechnung_cii&#x60; (XRechnung 3.0 (CII)). Rulesets differ: a document valid under one can be rejected by another, so there is no default. The XML syntax follows from it. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

