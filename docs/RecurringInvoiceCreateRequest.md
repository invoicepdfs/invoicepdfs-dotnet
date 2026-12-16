# InvoicePDFs.Model.RecurringInvoiceCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BusinessProfileId** | **string** | The &#x60;id&#x60; of the business profile each invoice is issued as (starts &#x60;biz_&#x60;). | 
**CustomerId** | **string** | The &#x60;id&#x60; of the stored customer each invoice bills (starts &#x60;cus_&#x60;). | 
**Frequency** | **string** | daily, weekly, monthly, quarterly, or yearly | 
**Interval** | **int** | Every N periods | [optional] [default to 1]
**StartDate** | **DateOnly** | Date of the first invoice | 
**EndDate** | **DateOnly** |  | [optional] 
**MaxOccurrences** | **int?** |  | [optional] 
**NumberingSequenceId** | **string** |  | [optional] 
**AutoFinalize** | **bool** | Automatically finalize generated invoices | [optional] [default to false]
**InvoiceTemplate** | [**InvoiceDraftRequest**](InvoiceDraftRequest.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

