# InvoicePDFs.Model.RecurringInvoicePatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Frequency** | **string** | How often an invoice is issued: &#x60;daily&#x60;, &#x60;weekly&#x60;, &#x60;monthly&#x60;, &#x60;quarterly&#x60; or &#x60;yearly&#x60;. Changing it moves &#x60;next_occurrence_date&#x60; to the next date on the new rhythm, counted from the last invoice issued and never before today. A schedule that has issued nothing keeps its start date. | [optional] 
**Interval** | **int** | Issue every N periods of the frequency: 2 with &#x60;monthly&#x60; is every other month. Changing it moves &#x60;next_occurrence_date&#x60; as a new &#x60;frequency&#x60; does. | [optional] 
**EndDate** | **DateOnly** |  | [optional] 
**MaxOccurrences** | **int?** |  | [optional] 
**NumberingSequenceId** | **string** |  | [optional] 
**AutoFinalize** | **bool** | true creates each generated invoice as &#x60;finalized&#x60; rather than &#x60;draft&#x60;. Nothing is emailed either way. | [optional] 
**InvoiceTemplate** | [**InvoiceDraftRequest**](InvoiceDraftRequest.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

