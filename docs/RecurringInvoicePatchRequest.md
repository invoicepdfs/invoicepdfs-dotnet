# InvoicePDFs.Model.RecurringInvoicePatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Frequency** | **string** | How often an invoice is issued: &#x60;daily&#x60;, &#x60;weekly&#x60;, &#x60;monthly&#x60;, &#x60;quarterly&#x60; or &#x60;yearly&#x60;. The occurrence already scheduled is not moved; the new rhythm counts from it. | [optional] 
**Interval** | **int** | Issue every N periods of the frequency: 2 with &#x60;monthly&#x60; is every other month. Counts from the occurrence already scheduled, which is not moved. | [optional] 
**EndDate** | **DateOnly** |  | [optional] 
**MaxOccurrences** | **int?** |  | [optional] 
**NumberingSequenceId** | **string** |  | [optional] 
**AutoFinalize** | **bool** | true creates each generated invoice as &#x60;finalized&#x60; rather than &#x60;draft&#x60;. Nothing is emailed either way. | [optional] 
**InvoiceTemplate** | [**InvoiceDraftRequest**](InvoiceDraftRequest.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

